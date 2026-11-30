# AGENTS.md

Guidance for coding agents working in this repository.

## Product and scope

O Nepali helps **Nepali diaspora children connect with their roots, family,
language, and culture**. Lessons, interactive stories, songs, cultural exploration,
printables, and parent resources all serve that purpose. Do not reduce the product
to a lesson sequence or remove progress tracking to reflect the broader vision.

Design the primary child experience for **iPad and Android tablets**. Both
platforms are core; web is secondary. Preserve existing supported phone journeys.
An expected initial Apple majority is not a permanent platform assumption.

Read the relevant sections of
[ONEPALI_V2_PLAN.md](ONEPALI_V2_PLAN.md) before architectural,
data-model, progress, or backend changes. It is a **proposed migration plan**, not a
description of infrastructure already implemented or authorization to perform the
entire redesign. Verify current behavior in callers, models, persistence, and tests.
Keep changes within the user's requested scope.

Before changing an activity or state machine, read its local README if present.
Start with [the template guide](lib/src/features/lessons/templates/README.md) and
the affected template's README. Update relevant documentation when its contract
changes; resolve discrepancies against code and the intended behavior rather than
assuming either source is infallible.

## Repository map

| Location | Current responsibility |
| --- | --- |
| `lib/main.dart`, `lib/src/config/` | Startup, initialization, provider composition |
| `lib/src/features/lessons/` | Newer typed lesson models, BLoCs, player, templates, repository |
| `lib/src/screen/course/lesson/` | Legacy lesson player, still reachable through existing flows |
| `lib/src/screen/story/`, `lib/src/provider/story/`, `lib/src/repo/story/` | Story presentation, interactions, playback, completion, data access |
| `lib/src/screen/song/`, `lib/src/provider/song/` | Song browsing, playback, completion |
| `lib/src/provider/`, `lib/src/repo/` | Existing feature state and persistence; boundaries are not yet uniform |
| `lib/src/core/model/`, `lib/src/core/services/`, `lib/src/core/utils/` | Shared models, media/session/storage services, helpers |
| `lib/src/core/widget/`, `lib/src/core/constants/` | Existing shared UI and visual definitions |
| `lib/src/core/router/`, `lib/src/core/utils/navigator_observer.dart` | Routes and orientation behavior |
| `assets/`, `pubspec.yaml` | Bundled media, localization, fonts, dependency/asset declarations |
| `android/`, `ios/`, `web/` | Platform integration and build configuration |
| `scripts/` | Local utilities and editorial publishing scripts; inspect before running |
| `test/`, `.github/workflows/ci.yml` | Existing tests and verification commands |

Provider, BLoC, and RxDart coexist. Firebase access also exists in screens and
helpers, not just repositories. Trace the full path before replacing an adapter or
deleting a player. Proposed directories in the architecture plan may not exist yet.

## Toolchain and commands

Use [.github/workflows/ci.yml](.github/workflows/ci.yml) for the Flutter version and
CI commands, [pubspec.yaml](pubspec.yaml) for SDK/dependency constraints, and
[analysis_options.yaml](analysis_options.yaml) for lint policy. At creation of this
file CI pins Flutter `3.44.0`; read the configuration rather than relying on that
number remaining current. The root README contains older setup/version examples.

```sh
flutter pub get
dart format --output=none --set-exit-if-changed .
flutter analyze --fatal-warnings
flutter test
```

Run affected tests first. For example, changes to completion, parent metrics, or
reward eligibility should cover these existing suites:

```sh
flutter test --no-pub test/provider/pzone/pz_home/pz_metrics_provider_test.dart test/core/model/pzone/pz_home/pz_home_metrics_model_test.dart test/provider/reward/reward_provider_test.dart
```

Use `--no-pub` only with dependencies already resolved. Format edited Dart files
with `dart format <paths>`; avoid unrelated formatting churn. When changing
Freezed/JSON source models, regenerate rather than editing generated files:

```sh
dart run build_runner build
```

Inspect generated diffs and newly created files. CI regenerates and checks tracked
diffs; do not overlook new generated files just because `git diff` omits them.
Keep the application's `pubspec.lock` consistent with intentional dependency changes.

CI also builds these targets; run relevant builds for platform, plugin, asset,
bootstrap, or dependency changes:

```sh
flutter build apk --debug
flutter build ios --debug --simulator
flutter build web
```

iOS builds require macOS/Xcode; Android builds require the Android toolchain.
Report missing prerequisites and checks not run. Do not claim build or device
validation from unit tests. Documentation-only changes need link/example and
consistency checks, not an automatic full app build.

## Design and dependency boundaries

- Keep each feature responsible for its behavior. Share media, delivery, identity,
  and progress mechanisms without forcing stories or songs into the lesson player.
- Keep bootstrap focused on configuration and dependency construction. Inject narrow
  dependencies into controllers; do not add hidden service construction in widgets.
- For new or migrated domain logic, use Dart values independent of Flutter,
  Firebase, HTTP, navigation, and plugin objects. Map storage/wire types at adapters.
  Do not expose `Timestamp`, `UserCredential`, snapshots, or `BuildContext` as new
  domain contracts.
- Firebase must remain replaceable. The planned data-serving API uses server-side
  persistence adapters; public content/media can move to CDN delivery. Database,
  storage, identity, messaging, and attestation are separate replacement tracks.
  Moving JSON behind HTTP alone does not prove replaceability or scalability.
- Improve boundaries incrementally. Existing coupling is not a pattern to extend,
  but a small fix does not require a repository-wide migration or another state
  management framework. Avoid broad barrel imports that hide new cross-feature coupling.
- Use typed, immutable values and validating constructors/decoders where invariants
  matter. Do not silently turn missing IDs, invalid media, or failed requests into
  empty strings, successful empty lists, or fabricated timestamps.
- Preserve error categories and useful causes. Distinguish absence, invalid data,
  access denial, cancellation, and transient failure. Keep localized presentation
  messages separate from diagnostic errors; bound retries.
- Preserve existing wire/storage codecs until a versioned migration is implemented.
  IDs, ordering, units, field semantics, and completion policies are compatibility
  contracts. A content title, URL, or list position is not a new stable identity.

## Behavior and data preservation

For progress changes, read architecture-plan section 4.9.1 and trace
`MetricsTrackingHelper`, the relevant content provider, `PzMetricsProvider`, the
metrics model, and consuming parent/reward widgets. The current baseline is:

- Lessons, stories, and songs all contribute completion records to parent metrics.
- Completed activities count distinct content records; repeat completions increment
  an item's separate count. Most-practiced content uses those repeat counts.
- Instrumented lesson and story answers contribute to the shared answer-success
  counters. Song completion does not add an answer.
- Completion of any of the three types contributes to active-day/streak state.
  Time is tracked separately; current coverage must be verified per player.
- Reward eligibility currently uses five distinct **lessons** per claimed reward;
  story/song completions and lesson repeats do not advance that quota.

Keep intended behavior unless the task explicitly changes it. Distinguish a real
repeat attempt from retrying the same completion. An in-memory once flag is not
durable idempotency. Do not silently clear earned completion when starting a replay.

Persist before reporting durable success. For multi-step writes, define atomicity,
retry identity, and recovery rather than relying on widget lifetime or `dispose()`.
Keep account/child scope explicit on private reads, writes, subscriptions, and queues.
Cancel or invalidate stale work on scope changes; never upload one account's pending
work using another account's credentials.

Treat legacy counters as historical aggregates, not reconstructible individual
events. Preserve IDs, resume units, counts, answer totals, and claimed rewards through
reviewed mappings and repeatable imports. Any writer cutover needs compatibility,
reconciliation, and rollback; do not add independent client dual-writes.

## Flutter UI, assets, and lifecycle

- Reuse existing visual definitions and components. Use approved Figma references
  when available; do not invent a replacement palette or claim fidelity without a
  comparison. Figma/preview tooling is not a runtime dependency.
- Test Nepali shaping, long text, enlarged text, keyboards, supported orientations,
  and tablet window sizes. Do not solve layout problems by globally disabling text
  scaling. Finger input is the baseline; custom activities need accessible alternatives.
- Give audio players, subscriptions, timers, controllers, and async work explicit
  owners. Handle exit, backgrounding, child switching, and late callbacks. Check
  mounted/scope validity after awaits before using UI state, even where lints are relaxed.
- Inject clock/randomness into behavior that needs deterministic testing. Avoid
  blocking the UI isolate with substantial decoding or computation.
- Separate logical content/media identity from Firebase URLs or CDN locations.
  Declare all required assets and retain existing phone/tablet variants. A cache
  hit or activated manifest does not establish a fully downloaded offline pack.
- Keep external playback such as YouTube distinct from controlled downloadable
  assets. Do not promise immutable provider video bytes or offline playback the
  integration does not support.
- Use existing logging facilities with useful context. Keep routine playback and
  interaction logs quiet; never log credentials, private child data, recordings,
  or token-bearing media URLs. New telemetry needs an explicit product purpose.

## Testing and review

- Test non-trivial behavior changes and regressions with meaningful expected
  outcomes. Avoid placeholder assertions, constructor-only tests, and tests that
  simply duplicate implementation details or upstream-library guarantees.
- Reuse fixtures/fakes and deterministic clocks. Wait for observable state rather
  than arbitrary sleeps. Test production codecs and controllers where practical.
- Cover relevant failure paths: interruption, duplicate callbacks, retries, stale
  responses, account/child switching, invalid content, and preserved legacy behavior.
- Use local fixtures or explicit emulators for automated tests. Fake Firestore tests
  do not establish deployed Security Rules, transaction behavior, or production access.
- For backend migration, check both adapter semantics and configuration/startup;
  matching an interface is insufficient. Keep test data free of real child records.
- Inspect visual/golden changes before accepting them. Do not regenerate expected
  output solely to make a failing test pass. Real media/platform changes need device
  validation in addition to isolated widget tests.
- Run checks appropriate to the change and existing CI requirements. Broaden testing
  when shared behavior changes or failures warrant it; report exact checks and limits.

## Editing, Git, and external effects

Inspect `git status` before editing. Preserve unrelated user changes, generated
artifacts, and output directories; do not reset or clean the working tree to make
checks pass. Prefer explicit, reviewable patches. Project formatters and generators
may make mechanical edits; inspect their scope afterward.

Use Conventional Commit titles, with a meaningful scope where useful, for example
`fix(stories): preserve completion after resume`. Keep changes focused and reviewable.
Describe the concrete behavior, validation, and migration implications in PRs. Follow
a repository PR template if one is added; do not assume Alpen's template exists here.
Do not suppress warnings or relax checks to conceal a regression. Give deferred work
an actionable issue reference or documented follow-up; never invent a ticket ID.

Do not introduce dependency upgrades, history rewrites, releases, or production
mutations as incidental cleanup. Inspect publishing scripts before running them:
the editorial `.gs` scripts can write or recreate Firebase data. Use production
services, publish content, or migrate private data only within explicit task
authorization. Keep secrets and local scratch artifacts out of commits; requested
repository documentation and intentional content artifacts are not scratch files.

When finishing, state what changed, what was verified, and what remains uncertain.
Separate observed code behavior, proposed architecture, and production assumptions.
Update this file when repository commands or ownership change.

## Basis

Adapted from [alpen's AGENTS.md](https://github.com/alpenlabs/alpen/blob/e65b41cca362bedd627956e1fa4b4334165baee1/AGENTS.md),
[asm's AGENTS.md](https://github.com/alpenlabs/asm/blob/35524c126a1fbdc87cce0ec2c2df1c76c9130f2b/AGENTS.md), and
[Koshi's component-reading guidance](https://github.com/alpenlabs/koshi-app/blob/48a4e01ad009d225802b05d1e1193c7773ad3786/AGENTS.md).
These sources inform the workflow; their Rust, blockchain, serialization-format,
and tool-specific instructions are not requirements for this Flutter repository.
