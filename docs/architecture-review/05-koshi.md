# Koshi app and server as a reference architecture

Reviewed 2026-11-27 by a subagent. It made shallow clones and read the code without building anything.
Repos: `alpenlabs/koshi-app` and `alpenlabs/koshi-server`. The commits the plan cites (`48a4e01`, `c6b01bf`) **are still the current HEAD of main**. All newer work is on branches that have not been merged.

## 1. Checking the claims in plan §3.10

| Claim | Verdict |
|---|---|
| `swift/koshi/Design` holds the fonts, colours and styling in one place, and the widgets carry the shared look and behaviour | **True.** `Fonts.swift` (the `AppFont` type scale), `Colors.xcassets`, Gradients, Shadows, PublicSans fonts. Components live in `swift/koshi/Widgets/` and `Widgets/Layout/` |
| `koshi-core/src/ports.rs` shows ports owned by the app, with typed errors | **True.** `PortErrorKind` is set where the failure happens and exposes `retryable()`. **Caveat below** |
| `koshi-storage` has alternative backends behind one contract, plus versioning | **True.** `mem.rs` and `redb_store.rs` sit behind a common `KvStore` contract. `rowspec.rs` stores each row as `[u16 version][CBOR]` and upgrades old rows when they are read. The compiler forces a conversion for every old schema |
| The Rain client separates transport from resource operations and handles retries deliberately | **True.** `transport/` is separate from `api/`. It retries only on 429 and 5xx, and only for operations that are safe to repeat. Create requests need an `IdempotencyKey` to be retried, signature calls are never retried, and requests that failed in transport are never replayed |
| The server only serves a health check | **True on main** |
| There is no Figma sync | **True** |

**Caveat the plan missed:** `koshi-core`, `koshi-storage` and `koshi-exec` are the *old* design. The crate the Swift app actually uses, `crates/koshi`, does not depend on them. On main it runs an in-memory "preview backing" (`crates/koshi/src/preview.rs`) that stores nothing and talks to no chain.

The replacement is `crates/sm-core` (state machines) plus `crates/rt` (runtime), built on `fasm-storage-redb`. Twelve stacked branches (`azz/cutover-00` to `-11`, the latest from 2026-11-26) are switching the app over to it. The lessons still hold, but the plan should cite `rowspec.rs` and `sm-core`/`rt`, not `koshi-core`.

**Unmerged server branches** (2026-11-26 unless noted):
- `koshi-159-store`: a FoundationDB store, versioned records, bounded transaction retries, expiry sweeps, `/ready`, and configuration in TOML.
- `160`–`163`: authentication with proof-of-work challenges, Safe-signature login, long-lived tokens, and mapping accounts to Safe identities.
- `166`: receiving Rain webhooks.
- `koshi-220-rate-proxy` (2026-11-05).

## 2. How Koshi is built

### `koshi-app`

- **Structure:** a Rust SDK exposed to SwiftUI through UniFFI 0.32 (`crates/koshi/uniffi.toml`, `swift/koshi-sdk`). Kotlin support is planned "eventually"; there is no Android code yet.
- **Core design:**
  - Business logic is a set of pure state machines that emit actions, with ports at the edges.
  - Each machine has its own storage and processes one input at a time.
  - The runtime commits a machine's writes and outputs in one atomic step, and owns jobs and timers (`crates/rt/src/lib.rs`).
  - Each machine must make repeated operations safe to apply twice (`sm-core/src/lib.rs:103`).
  - Each machine crate has a README that serves as its contract.
- **Search index:** a write is applied only if its revision is newer, so late or duplicate jobs are harmless.
- **Errors:** typed in Rust. On the Swift side, each error type gets a `UserFacingError` adapter with a localised message and support details (`swift/koshi/Shared/Errors/*`, `Localizable.xcstrings`).
- **Networking:** backoff in `crates/net-common/src/backoff.rs`; exchange rates are agreed across several sources (`crates/rates`).
- **Tests:**
  - unit tests;
  - deterministic runtime harnesses (`rt/src/testing/world.rs`);
  - full-stack tests against an in-process anvil chain;
  - `koshi-testkit` with a mock bundler;
  - a local dev stack in `stack/docker-compose.yml`.
- **CI:**
  - lint, unit tests and docs;
  - supply-chain checks;
  - zizmor (security analysis for GitHub Actions workflows);
  - an AI security review using claude-code-action;
  - every action pinned to a commit SHA;
  - Dependabot waits 14 days before proposing a new version.
- **Release:** each push to main builds and uploads to TestFlight with fastlane `match`. A concurrency group stops two builds claiming the same build number. Tags create releases.
- **Docs:** `CLAUDE.md`, `AGENTS.md`, `docs/key-management.md`. **No architecture decision records.**
- **Observability:** `tracing` logs only. No metrics, no trace export, no crash reporting.

### `koshi-server`

- **Stack:** axum on Tokio, a single stateless process.
- **Hardening:**
  - a request ID on every request;
  - forwarding headers stripped unless the request comes from a trusted proxy;
  - timeouts (408) and a body-size limit (413);
  - panics caught and returned as 500;
  - in-flight requests allowed to finish within a grace period on shutdown;
  - startup fails fast on bad configuration without printing the values.
- **Container:** pinned base image digest, distroless, runs as a non-root user. CI checks `/health` and clean shutdown.
- **Not present:** published images, a deploy target, infrastructure as code, or a database on main.
- **API client:** DTOs generated from a pinned OpenAPI snapshot, with a CI check for drift.

## 3. What to reuse, in order of value

1. **Repo and CI hygiene.** Copy almost as-is:
   - SHA-pinned actions, zizmor, and the 14-day Dependabot cooldown;
   - supply-chain audit;
   - PR and issue templates, `CLAUDE.md`/`AGENTS.md`, and contract READMEs per module;
   - the TestFlight upload workflow that runs builds one at a time.
2. **Rules for making retries safe**, to apply to operation receipts and the outbox:
   - "retryable" means the outcome is unknown, not that the request failed;
   - never replay a request that failed in transport;
   - create requests carry an idempotency key that the client keeps;
   - read models accept only writes with a newer revision;
   - any error kind that is stored is append-only, and adding one bumps the row version.
3. **Receiving webhooks.** Verify the signature on the raw bytes before parsing, and store deduplication records separately. This applies directly to App Store Server Notifications and Google Play Real-time Developer Notifications for entitlements.
4. **Server operations basics:** separate liveness and readiness checks, request IDs, the trusted-proxy rule, graceful shutdown, failing fast on bad configuration, and a distroless image.
5. **Versioned local rows** (the `rowspec.rs` pattern), implemented in Dart over SQLite/Drift.
6. **User-facing errors:** the `UserFacingError` pattern plus a localisation catalogue.

**Should O Nepali reuse the `koshi-server` skeleton?** Only partly.
- **Worth taking:** the axum hardening layer is a few hundred well-tested lines. If the backend team knows Rust, it is a reasonable starting point.
- **Missing for O Nepali:**
  - relational migrations;
  - parent accounts with Apple and Google sign-in (Koshi's authentication is wallet signatures plus proof-of-work);
  - entitlements;
  - deployment and infrastructure as code.
- **Heading the wrong way for O Nepali:** the store work is moving to FoundationDB, which fits entitlements, seats, deletion and reporting poorly and is heavy to operate.

**Recommendation:** copy the conventions and the middleware ideas, use Postgres with versioned migrations, and do not inherit the store branches.

**Should O Nepali have a shared Rust core?** No, which agrees with the plan.
- Koshi needs one because it has wallet cryptography and complex state machines shared under two native UIs.
- Flutter already gives O Nepali a single shared codebase. A Rust core would add an FFI layer and native toolchains for little benefit.
- Koshi shows the cost: no Android app yet, a preview backing on main, and a 12-branch cutover still in progress.
- Rust does fit the server and the content tooling.

## 4. What both the plan and the review missed

- Plan §3.10 cites code that Koshi is in the middle of replacing.
- **Stored error kinds must be append-only.** The rejection reasons on O Nepali's operation receipts need the same rule.
- **A declined prompt may be retried, but never re-triggered automatically.** In a kids' app this applies to parental gates and purchase sheets.
- **Pitfalls not to copy:**
  - no ADRs;
  - no metrics or crash reporting;
  - no deploy or infrastructure as code on the server;
  - long-lived stacked branches that are never merged;
  - CI that builds container images but never publishes them;
  - an unpinned image (`foundry:latest`) in the dev compose file.
- **Koshi has a local dev stack and mock services (`koshi-testkit`).** The O Nepali plan should name an equivalent local fake backend, so app and server work can proceed in parallel.

**Not checked:** whether the open branches will merge as they are, what the AI security review checks, and branch contents beyond file listings, READMEs and the store and runner head commits.

## Reviewer notes

- **This confirms the review's recommendations:** Postgres rather than a key-value store; no shared Rust core; Rust is acceptable on the server if the team knows it.
- **Adds to the review:** copy Koshi's CI hygiene and webhook handling into S0/S4; add a local fake backend and dev stack to S2/S4; make error kinds append-only.
- **Correction for plan §3.10:** cite the current design (`sm-core`/`rt`, `rowspec.rs`), and note that the Koshi server has no reusable auth, database or deployment for O Nepali.
