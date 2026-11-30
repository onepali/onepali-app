# Brief: update ONEPALI_V2_PLAN.md from the review

You wrote `ONEPALI_V2_PLAN.md`. It has been reviewed against the code, the onepali.fun website, comparable apps and children's-app compliance rules. The owner also answered questions that change several of the plan's assumptions. Revise the plan to reflect all of this.

## Read first, in this order

1. `docs/architecture-review/REVIEW.md`: verdict, findings, proposed sequence, open decisions. **This is the source of truth for what to change.**
2. `docs/architecture-review/00-review-notes.md`: the owner's confirmed goals and markets. These override anything the plan says.
3. As needed for evidence: `01-code-findings.md` (code, with file:line), `02-comparable-apps.md`, `03-vision-check.md`, `04-compliance.md`, `05-koshi.md` (Koshi app and server, checked against your §3.10), `06-story-media-pipeline.md` (the YouTube production repo, which your plan did not inspect).

## Facts the owner has confirmed (do not hedge these)

- **What drives the redesign:** content growth (about 10 items now, 100–1,000 soon), reliability, and a long-term foundation.
- **Firebase:** "Firebase is not for production". Leaving it is a committed migration, driven by scale and server authority.
- **Scale and team:** build for a large user base. A small team is joining soon.
- **App Store:** the app will be listed in the Apple Kids Category.
- **Markets:**
  - diaspora countries, including Europe (UK and EU) and Japan;
  - **Nepal and India**, where Nepali children's content is scarce.
- **CDN:** content and media are delivered through a CDN; the app is heavy on content.
- **Compliance:** the owner will comply. Use established industry patterns. Do not design compliance from scratch.
- **The app and YouTube feed each other over time.** `../story-media-pipeline` produces the YouTube story videos. The two channels have **different engagement goals**:
  - YouTube is for reach and passive viewing.
  - The app is for active, interactive learning and does not optimise for screen time.

  They share source assets but have separate editions.

## Required changes

1. **Audience and devices (§1.1, §1.5, §1.6).** Replace the diaspora-only, tablet-first assumption with assumptions per market:
   - low-end Android phones are primary in Nepal and India;
   - tablets remain primary where common.

   Add download size, compressed media and parent-chosen offline downloads as requirements. Record the open product question: does one app serve both audiences, or one app with presets per market?
2. **Languages.** Interface language and learning language are separate settings from day one. Interface: English and Nepali, plus Japanese (and Hindi later). Learning content: Nepali, with narrated audio for every prompt.
3. **A new section 0, "Do now".** Add REVIEW.md findings A1–A10 as work that comes before any redesign milestone:
   - lock down the security rules;
   - stop the scripts' writes that use only the API key;
   - move child data that rules cannot protect;
   - add account deletion;
   - add a privacy policy link in the app;
   - add YouTube controls;
   - remove unused permissions;
   - minimise stored child data;
   - reset state on sign-out;
   - delete dead code.
4. **Make the content pipeline the critical path.** Move authoring out of M13. Define:
   - a small fixed set of activity types, each with a schema and a list of required assets;
   - validated authoring and preview for the collections the app actually uses;
   - immutable releases on object storage and a CDN, with adaptive-bitrate (HLS) video for self-hosted media.

   The public catalog goes **straight to the CDN**, not through the API.
5. **Firebase exit (§3.8, §4.10, M11).** Turn the "replaceability proof" into a migration with a target stack, an order of steps and a decision on where data is stored. Drop the "second datastore prototype in M1". The REVIEW recommends a managed relational database; record that as a proposed ADR, not a final decision.
6. **Server v1 = authority over new capabilities.** No entitlement exists in the app today. Specify:
   - entitlements driven by App Store and Google Play server notifications;
   - trial, monthly and annual plans;
   - child seats (3 included, $5 each extra), checked when a profile is created;
   - regional pricing;
   - account deletion;
   - profile CRUD with ownership checks.
7. **Client seams first.** Add a single injected `LearnerScope` and repositories for the UI Firestore streams before or alongside server v1. Fix the concrete progress gaps listed in REVIEW B7.
8. **New section: "Children's privacy and store compliance".** From REVIEW B8 and `04-compliance.md`, covering:
   - M0 release gates;
   - CI checks for SDKs, permissions and links out of the app from child screens;
   - a privacy review before collecting any new data.

   Note that every user is under the consent age, so a parent always consents. Mark legal questions "needs counsel"; do not state legal conclusions.
9. **Guest mode.** Flag the conflict with the privacy policy, which requires an adult account first. Leave the decision open.
10. **Framework.** Confirm Flutter. Remove the comparison spikes and keep the device slices as acceptance tests, adding a low-end Android phone. Defer the Figma, Code Connect, Widgetbook and Codemagic tooling.
11. **Remove scope that does not trace to the vision:**
    - web as a platform;
    - institutions and device provisioning;
    - the App Check replacement track;
    - design-token export.
12. **Correct the code claims** listed in REVIEW section C:
    - the old player is unreachable;
    - `AuthRepository` and `assignPlanToUser` have no callers;
    - the lesson type switch exists but is not exhaustive;
    - `features/lessons` has no tests.
13. **Milestones.** Replace M0–M13 with REVIEW's S0–S6 sequence, keeping each step's exit criteria.
14. **One content library for the app and YouTube** (REVIEW B13, `06-story-media-pipeline.md`). Extend §5.1, §5.7 and the content schema:
    - **Two sources publish into one versioned asset store:** activity content, and story-pipeline masters.
    - **Asset metadata:** stable IDs, provenance and rights, including the AI generator, its terms of use and human review.
    - **Works and editions:**
      - a *work* holds the script, characters, narration, art and subtitles;
      - each channel has its own *editions*: a YouTube episode, an app story with chapters, pause points, word-level read-along timing and tappable vocabulary, an audio version, and activities built from the story.
    - **Video in the app:** self-hosted HLS video made from the same masters, replacing the YouTube embed.
    - **One brand and token source** shared by the app and video production.
    - **Content throughput:** state that production speed is a constraint on reaching the content targets.
    - **Do not** merge the two channels' metrics, or bring YouTube-style engagement patterns into the app.
15. **Koshi (§3.10)** (REVIEW B14, `05-koshi.md`):
    - **Fix the citation.** `koshi-core` and `koshi-storage` are being replaced. Cite `rowspec.rs` and `sm-core`/`rt` instead.
    - **Adopt Koshi's patterns:**
      - CI hygiene: SHA-pinned actions, zizmor, a Dependabot cooldown, supply-chain audit, and a serialised release upload;
      - retry rules: never replay a request after a transport failure; use idempotency keys on create;
      - read models accept only writes with a newer revision;
      - stored error kinds are append-only;
      - webhooks: verify the signature on the raw bytes, and store deduplication records (for App Store and Google Play notifications);
      - server basics: separate liveness and readiness checks, request IDs, a trusted-proxy rule, graceful shutdown;
      - a local dev stack with a fake backend.
    - **Record as non-goals:** FoundationDB, wallet-signature authentication, and a shared Rust core.
    - **Backend language stays an open decision:** Rust, which would reuse the axum hardening layer, or the incoming team's preferred language.
    - **List Koshi's gaps as things to avoid:** no ADRs, no metrics or crash reporting, no deployment or infrastructure as code, long-lived stacked branches.

## Keep (do not weaken)

- §4.9.1, the baseline of current completion and metrics behaviour.
- §4.15, the migration and legacy-import rules.
- Operation IDs that make retries safe, completion that only ever increases, and one owner for time accounting.
- Content revisions fixed for the duration of a session.
- No generic database proxy; domain-specific endpoints only.
- The roots framing, free exploration, and no social features.

## Document structure and style

- Restructure the document into three parts:
  1. a **3–4 page decision summary**: goals, markets, sequence, out of scope, open decisions;
  2. **ADR stubs**;
  3. a **reference appendix** containing the retained detail.
- Delete the §5.15 and §5.17 changelogs. Cut repeated disclaimers ("not a claim", "does not establish"). State each limitation once.
- Write for the engineers joining the team: lead with decisions and next actions.

## Rules

- Verify any code claim you add or keep against the source (file:line). Do not copy a claim from the review if the code no longer matches it.
- Do not invent facts about market data, prices, store availability in Nepal or India, or the law. Mark these "to verify" or "needs counsel".
- Put REVIEW's open decisions in an "Open decisions" table. Do not decide them yourself.
- Edit only `ONEPALI_V2_PLAN.md`. Do not change app code, scripts or the review files.
- Add a short "Evidence reviewed" section near the top. List what was checked before writing the plan, with commits or dates: this app's source, `../story-media-pipeline`, Koshi app and server, onepali.fun, comparable apps, and compliance sources. Say what was not checked, such as live Firestore data, deployed rules and Figma.
- When you finish, add a short list at the end showing which REVIEW finding IDs (A1–A10, B1–B14, C) each change addresses, plus any finding you did not apply and why.
