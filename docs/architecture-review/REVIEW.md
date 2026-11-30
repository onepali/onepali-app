# Review of the O Nepali architecture and redesign plan

Reviewed: `ONEPALI_V2_PLAN.md` (then 1,843 lines), against code at commit `613fd905`
Date: 2026-11-27
Inputs (supporting detail and evidence):
- [00-review-notes.md](00-review-notes.md): owner goals, market notes and working log
- [01-code-findings.md](01-code-findings.md): the plan's claims checked against the source, plus issues the plan missed
- [02-comparable-apps.md](02-comparable-apps.md): Khan Academy Kids, Duolingo ABC, Lingokids and heritage-language apps
- [03-vision-check.md](03-vision-check.md): the plan compared with what onepali.fun promises
- [04-compliance.md](04-compliance.md): COPPA, Apple Kids Category, Google Play Families, YouTube rules, UK/EU and Australia
- [05-koshi.md](05-koshi.md): Koshi app and server checked as the plan's reference architecture (§3.10)
- [06-story-media-pipeline.md](06-story-media-pipeline.md): the YouTube production repository, and how the app and YouTube feed each other

## Verdict

The plan diagnoses the code accurately and gets the hard data problems right. These include:
- treating completion, repeats, answers, time and rewards as separate facts;
- giving every write an ID so retries can't double-count;
- importing old progress without inventing history;
- not building a generic Firestore proxy.

**It should not be implemented as written.** It is built on assumptions the owner has since corrected, it misses the most urgent risks in the code, and its milestone order does not follow the confirmed goals:

1. **The audience is wrong.** The plan designs only for diaspora families on tablets. The confirmed markets also include Nepal and India (mostly low-end Android phones, costly data, low prices), Japan (Japanese-speaking children) and Europe (GDPR, where data is stored). This changes device targets, interface languages, pricing, entitlements and data location.
2. **It misses urgent security and store-blocking problems:**
   - the content scripts write to production with only the public API key;
   - some child data can't be protected by Firestore rules;
   - there is no way to delete a parent account;
   - there is no privacy policy link in the app;
   - YouTube plays with autoplay in the children's area.

   All of these come before any redesign.
3. **The critical path is in the wrong place.** The owner's main driver is growing from about 10 to between 100 and 1,000 pieces of content. The lessons children actually use have **no authoring tool at all**, yet the plan defers authoring tools to M13 and spends early milestones on routing the catalog through the API, Figma tooling and a framework comparison.
4. **Leaving Firebase is now a commitment, not an option.** The plan's hedged "prove it could be replaced" approach (M11) should become a planned migration with a target stack, a hosting region and an order of steps.

## Owner-confirmed context

| Topic | Confirmed |
|---|---|
| Drivers | Content growth, reliability, a long-term foundation |
| Backend | Leave Firebase ("not for production"). Reasons: scale and server authority |
| Content | About 10 items now; 100–1,000 in the short term |
| Users | Few today; build for a large user base |
| Team | Small team joining soon |
| Stores | Apple Kids Category listing planned |
| Markets | Diaspora countries (US, UK, Europe, Australia, Canada, Japan, Korea, Hong Kong, …) **plus Nepal and India** |

## What the plan gets right (keep)

- §4.9.1 records current completion and metrics behaviour, and §4.15 imports history without inventing it. Both are excellent and should be kept almost word for word.
- Write operations carry an ID so retries are safe, completion only ever increases, and learning time has one owner.
- Content revisions are fixed per session and the catalog can change without disturbing an open lesson. This is justified at 1,000 items.
- Domain-specific API endpoints, with no generic database proxy.
- Content refers to media by stable IDs, never by Firebase URLs.
- The roots framing, free exploration without scoring, and no social network.
- Server-side checks that the parent owns the child, rather than a client-side flag.

## Findings

### A. Fix now, before any redesign work

These are small and most do not need the new backend. Each one is either a live risk or blocks the Kids Category listing.

| # | Issue | Evidence | Action |
|---|---|---|---|
| A1 | **Content scripts write to production Firestore using only the public API key, with no auth header.** If they still work, the rules allow anyone to write courses, plans (prices), stories, songs, rewards and blog posts | `scripts/plan_appscript.gs:3,25-28`; no `Authorization` header in any script (verified) | Read the deployed rules today. Lock public collections to admin writes. Publish only through an authenticated service account |
| A2 | **Child data in top-level collections keyed only by `childId`** (`recom_lesson/song/story`, `creward`, `notification_setting`), so rules can't check who owns it | `recommended_lesson_provider.dart:39`, `reward_provider.dart:108` (verified) | Move under `users/{p}/children/{c}/…`, or add a parent ID and enforce it in rules |
| A3 | **No parent-account deletion.** Child deletion leaves `completed_content` and the avatar behind | `cuser_provider.dart:382-440` | Account deletion in the app, with Sign in with Apple token revocation (Apple 5.1.1(v), Google Play) |
| A4 | **No privacy policy link in the app.** The website says "No third-party SDKs", but Firebase and the YouTube player are Google SDKs | no policy link anywhere in `lib/` | Add the link. Make the policy accurate. Add a direct notice to parents (COPPA) |
| A5 | **YouTube embedded with autoplay in children's song screens.** It shows YouTube's own UI, which links out of the app | `youtube_video_widget.dart:46-47` | Short term: autoplay off, Made-for-Kids checks, no ways out of the app. Target: host the song videos on our CDN (none of the comparable apps send children to YouTube) |
| A6 | **Microphone, camera and photo permissions declared, but no feature uses them** (listen-and-repeat is a stub) | `Info.plist:47-52`, `listen_and_repeat_bloc.dart:113-115` | Remove them until a reviewed feature needs them |
| A7 | **The birth year is the parent password and the reset method**, and the passcode lockout counter is stored on the client | `rs_3.dart:126`, `passcode_service.dart:126-186` | A birth-year *gate* is common in the industry (Lingokids uses one). Stop calling it a password, stop using it for recovery, and require real re-authentication for purchases and deletion |
| A8 | **More child data than needed:** full date of birth, full name, parent email on the child record, and avatars uploaded per child | `cuser_model.dart:13-24`, `media_utility.dart:27-32` | Store birth year or an age band. Store a reference to a built-in avatar instead of uploading a copy |
| A9 | **Signing out leaves the previous account's state in memory.** Static providers are never reset | `auth_provider.dart:465-480` | Reset all scoped state on sign-out and when switching child |
| A10 | **Dead code inflates the plan's scope:** the old lesson player, `RecommendedLessonsList`, `AuthRepository`, `courses`, and a commented-out database file | [01-code-findings.md](01-code-findings.md) §1 | Delete about 1.5k lines. Plan milestone M8 (player consolidation) then largely disappears |

### B. Changes to the plan itself

**B1. Rewrite the audience and device assumptions (plan §1.1, §1.5).**
- Design for each market:
  - low-end Android phones as a primary target (Nepal, India);
  - tablets as primary where they are common (Japan, the diaspora in the West).
- Make download size, compressed media, parent-chosen offline downloads and South Asian CDN points of presence requirements, not nice-to-haves.
- Ask the owner one product question: is it one app with different presets per market, or one audience? Children in Nepal are learning their own language, not reconnecting with roots.

**B2. Treat interface language and learning language as separate settings with more than two values from day one.**
- The interface should support English, Nepali and Japanese, with Hindi later.
- All learning content stays in Nepali, with narrated audio for every prompt, since the app serves children aged 3–8.
- The plan already separates the two (§5.12) but treats it as an expansion. Move it into the content schema now.

**B3. Make the content pipeline the critical path.** Today the live collections (`lessons/{id}/contents`, `lesson_levels`, `story_levels`, `song_categories`) have no authoring path in the repo. The only lesson script writes to `courses`, which the app no longer reads. Steps:
1. Define a **small, fixed set of activity types** (about 6–10 tested templates out of the current 21), each with a versioned schema and a list of the assets it needs.
2. Build a validated authoring path. A script or simple form is fine at first. It must validate content with the same decoding code the app uses and include a preview.
3. Publish immutable releases to object storage and a CDN, with content-hashed asset URLs, a current-release pointer and the minimum app version each activity type needs.

**The CDN is foundational, not a later optimisation (owner-confirmed: the app is heavy on content).** Media files (audio, illustrations, animations and video) will make up most of the bytes and most of the cost at 1,000 items. Users in Asia-Pacific, South Asia, Europe and North America all need nearby edge servers. Requirements:
- immutable, content-hashed media URLs with long cache lifetimes;
- image and audio variants per device and market (small sizes for low-end phones);
- **adaptive-bitrate video streaming (HLS)** for self-hosted songs and stories, so playback works on slow networks;
- signed or tokenised URLs only for paid content that needs them;
- cost per GB delivered tracked as an operations metric.

This replaces plan M3, M7 and M13's "richer authoring" as the first major track. The heavier signed-manifest and compatibility machinery can grow later.

**B4. Plan the Firebase exit as a migration, not a "replaceability proof" (§3.8, §4.10, M11).**
- **Decide where data lives first:** EU/UK, US, India and Japan users, against the policy's "servers in the US" statement. Choose between one region with legal transfer mechanisms and region-aware storage.
- **Recommended target, to confirm in an ADR:**
  - a managed relational database such as Postgres: the plan's uniqueness and transaction needs (operation receipts, unique completed attempts, seat counts, entitlements) and parent reporting fit relational storage naturally;
  - object storage plus a CDN for content and media;
  - push notifications through APNs and FCM directly, or a provider;
  - identity moved last, behind a verifier and account mapping.
- **Order:**
  1. public content (moves straight to the CDN, not through the API);
  2. new server-owned capabilities (entitlements, seats, deletion);
  3. progress;
  4. profiles;
  5. auth.
- Drop the plan's "second datastore prototype in M1". Build the real target instead.

**B5. Start the server with authority over new things, not the catalog.**
- `assignPlanToUser` has no callers and there is no in-app purchase package, so **no entitlement system exists yet**. Build it on the server from the start: store server notifications from the App Store and Google Play, the trial, monthly and annual plans, **child seats** (3 included, $5 each extra) and **regional prices**.
- Possibly also non-store purchases for Nepal and India. Check what store billing and alternative billing allow there.
- Child-profile creation must check the seat count on the server.
- Do not route the public catalog through the API (plan M1) and then move it to the CDN (M7). That is two migrations for the least valuable data.

**B6. In the client, fix the learner scope before adding the API (plan §3.5, §4.3).**
- The worst coupling is not the screens. It is that 39 `FirebaseAuth.instance` calls, 19 child-ID lookups and 21 guest checks each work out "who is this" on their own, plus 27 places that fetch providers from the widget tree.
- One injected `LearnerScope` service plus repositories for the 7 UI Firestore streams makes the later switch to the API a change to a single adapter.
- Do this before or alongside the first server slice.

**B7. Progress reliability: list the concrete gaps, and count the cost of the outbox.**
- Today:
  - lesson resume is never saved by the live player;
  - learning time is recorded only for stories;
  - song completion can be counted twice;
  - lesson completion reads, appends and writes the whole list back;
  - crashes are not reported.
- Moving writes from Firestore (which queues offline writes for free) to HTTP means building a local database, an outbox, sync and reconciliation.
- Do it, as Duolingo does and as the scale goal needs, but in steps:
  1. fix the gaps above in Firestore now, using deterministic document IDs;
  2. build the outbox together with the progress API.
- Never update entitlements or rewards optimistically on the client.

**B8. Add a "Children's privacy and store compliance" section** ([04-compliance.md](04-compliance.md)). It should cover:
- **M0 release gates:**
  - the store audience declarations;
  - an inventory of SDKs and data flows;
  - the privacy policy and parent notice;
  - a retention schedule;
  - a DPIA (data protection impact assessment) reviewed by a lawyer, covering COPPA (amended rule in force since April 2026), UK AADC, GDPR Article 8 (consent age 13–16, varying by country), India's DPDP Act, Japan's APPI and Australia's children's code.
- **CI checks:**
  - fail the build on forbidden SDKs (ads, analytics or Crashlytics without review);
  - flag new or changed permissions;
  - fail if any link out of the app is reachable from child screens.
- **A required privacy review** before collecting any new child data, recordings or telemetry, or adding a third-party SDK.

*The owner has committed to compliance, and the patterns for it are well established.* Because the app's users are all aged 3–8, they are below the consent age in every country, from 13 in some to 16 in others. With an adult account always required first, the **parent always gives consent**, so the variation between GDPR countries matters much less in practice. The common approach is:
- a parent account and consent before any child profile;
- data kept to a minimum;
- one hosting region with standard transfer mechanisms (the EU–US Data Privacy Framework or standard contractual clauses), or hosting in the EU;
- per-country details set in configuration, not code;
- optionally, a kids-privacy consent provider (for example kidSAFE certification, or verified-parental-consent services such as PRIVO) instead of building consent tooling ourselves.

**B9. Guest mode conflicts with the privacy policy**, which requires an adult account before a child uses the app (plan line 34 and line 687 versus the website policy). Either remove guest mode, or have a lawyer approve a narrow, data-free version of it.

**B10. Decide on Flutter and drop the framework comparison (plan §3.11).**
- There are about 56k lines of working Flutter. Nothing in the goals favours a rewrite.
- Keep the four device-test slices as acceptance tests, adding a **low-end Android phone** to them.
- Figma, Code Connect, Widgetbook and Codemagic are not drivers. Defer them until the team and the visual redesign exist.

**B11. Remove scope that doesn't trace to the vision:**
- web as a platform;
- institution-managed accounts and device-provisioning partnerships;
- the replacement track for App Check;
- design-token export.

**B13. One content library feeding the app and YouTube** ([06-story-media-pipeline.md](06-story-media-pipeline.md)). The plan never mentions `../story-media-pipeline`, which produces story video, narration, artwork and subtitles for YouTube. The owner's direction is that the app and YouTube will feed each other.
- **Two sources, one release process.** Structured activity content (Apps Script today) and produced media (the pipeline) both publish into one versioned asset store, with stable IDs and records of provenance and rights. AI-generated voice and images need their generator, terms and human review recorded.
- **Back up production masters now.** The pipeline's generated media is excluded from Git, and its own README says "Git alone does not back up those assets". Put approved masters in object storage as part of S0.
- **A work and its editions.** The channels have different goals:
  - YouTube is for reach and passive viewing, with longer episodes.
  - The app is for active learning and repeat play, with short interactive segments, and it does not optimise for screen time.

  So a *work* (script, characters, narration, art, subtitles) has channel-specific *editions*: a YouTube episode, an app story with chapters, pause points, word-level read-along timing and tappable vocabulary, an audio bedtime version, and activities built from the story. Editing is done per channel; it is not automatic conversion.
- **Self-hosted video in the app**, encoded as HLS from the same masters, replaces the YouTube embed (A5). Links from the app to YouTube go behind the parent gate.
- **One brand source.** `brand/palette.json` is a copy of `app_colors.dart`. Keep one source for design tokens, fonts and character designs, shared by the app and video production.
- **Content throughput.** Reaching 100–1,000 items depends on production speed, not only on authoring tools. The pipeline should start at production masters.
- **Workspace.** The plan's `onepali-content` workspace (§5.1) should cover both sources, either by absorbing the pipeline repository or by defining the publishing contract it feeds.

**B14. Koshi: correct the citation and borrow the right parts** ([05-koshi.md](05-koshi.md)). The plan's §3.10 claims are accurate, and the commits it cites are still the current main. But:
- **It cites code Koshi is replacing.** `koshi-core` and `koshi-storage` are the old path. Main runs an in-memory preview backing, and the new `sm-core`/`rt` runtime is arriving through 12 unmerged branches. Cite `rowspec.rs` and `sm-core`/`rt` instead.
- **Copy these:**
  - CI hygiene: actions pinned to commit SHAs, zizmor, a 14-day Dependabot cooldown, supply-chain audit, contract READMEs per module, and a TestFlight upload workflow that runs builds one at a time;
  - retry rules: "retryable" means the outcome is unknown, so never replay a request that failed in transport, and use idempotency keys on creation;
  - read models accept only writes with a newer revision;
  - stored error kinds are append-only;
  - webhooks: verify the signature on the raw bytes before parsing, and keep deduplication records (this applies to App Store and Google Play notifications);
  - server basics: separate liveness and readiness checks, request IDs, the trusted-proxy rule, graceful shutdown, a distroless image;
  - a local dev stack with mock services (`koshi-testkit`).
- **Do not inherit these:**
  - the FoundationDB store direction, which is wrong for entitlements, seats, deletion and reporting;
  - wallet-signature authentication;
  - a shared Rust core, which agrees with the plan.
- **Server skeleton.** Starting from the axum hardening layer is reasonable if the backend team knows Rust. O Nepali still needs relational migrations, Apple and Google sign-in, entitlements, and deployment as code, none of which Koshi has.
- **Koshi gaps O Nepali must avoid:** no ADRs, no metrics or crash reporting, no deployment or infrastructure as code, and long-lived stacked branches.
- **Kids-app rule from Koshi.** A declined prompt can be retried but must never be triggered again automatically. Apply this to parent gates and purchase sheets.

**B12. Restructure the document** so the incoming team can act on it:
1. a 3–4 page decision summary covering goals, markets, the milestone path and what's out of scope;
2. ADRs;
3. the current detail as a reference appendix.

Remove the §5.15/§5.17 changelogs and most of the disclaimers.

### C. Corrections to the plan's code claims

- The old lesson player (`lesson_content_screen.dart`) is **unreachable**. The plan's parity matrix, its "recommendations open the old player" claim, and the `LAudioProvider` completion trigger all describe dead code.
- `AuthRepository` has no callers. It is dead code, not a boundary to reconcile.
- `assignPlanToUser` has no callers. It is not a live exploit path today. The real write exposure is A1.
- The lesson type switch already exists (`lesson_page.dart:264-412`). What is missing is exhaustiveness: remove the `_ =>` catch-all.
- §3.10 cites Koshi modules (`koshi-core`, `koshi-storage`) that Koshi is replacing (see B14).
- §5 says to inspect existing O Nepali repositories, but `../story-media-pipeline` is never mentioned (see B13).
- Missed by the plan: `paverage_learning_widget.dart:130` queries Firestore directly; there are **no tests under `features/lessons`** (124 files); and 26 tests assert nothing real.

## Proposed sequence

These are work packages, not dates. The goal behind each is shown in brackets.

| Step | Work | Goal |
|---|---|---|
| **S0. Stop the bleeding** (days) | A1–A2 rules lockdown; A3 deletion; A4 policy link; A5 YouTube controls; A6 permissions; A8 data minimisation; A9 sign-out reset; A10 dead-code removal; back up the story-pipeline masters to object storage; adopt Koshi's CI hygiene | Security, Kids Category |
| **S1. Decisions** | ADRs: markets and devices; interface language model; data location and hosting region; target stack after Firebase; entitlement model with seats and regional pricing; guest mode; Flutter confirmed. Also the counsel-reviewed DPIA | Foundation |
| **S2. Client seams** | `LearnerScope`, repositories for UI streams, exhaustive activity dispatch, per-type asset lists, fixes for progress gaps (resume, time, song guard, idempotent completion IDs), crash reporting, tests for `features/lessons` | Reliability |
| **S3. Content pipeline** | Fixed activity-type set with schemas; validated authoring and preview for live content; one asset store for activity content and story-pipeline masters; the work/edition model; immutable releases on object storage and CDN; HLS video; client reads the CDN; per-market media sizes and offline packs | **Content growth (critical path)** |
| **S4. Server v1** | New service in the chosen region, using Koshi's hardening and webhook patterns: identity verification, entitlements from store notifications, seats, account deletion, profile CRUD with ownership checks; local dev stack with a fake backend | Server authority |
| **S5. Progress API** | Local database plus outbox, idempotent operations API, legacy import (§4.15 as written), parent insights projection | Reliability at scale |
| **S6. Finish leaving Firebase** | Remaining private data, then identity; Firestore retired | Leave Firebase |
| Later | Guided paths, objective evidence, design-system tooling, recording features (after privacy review) | Expansion |

S2 and S3 can run in parallel once S0 is done. S1 decisions about data location must be made before S4.

## Open decisions for the owner

1. One app for both audiences (Nepal and India learners, diaspora families), or one app with different presets per market?
2. Interface languages at launch: English and Nepali only, or Japanese as well?
3. Data location: a single region with transfer mechanisms, or region-aware storage? (This affects the choice of datastore.)
4. Nepal and India payments: store-only with regional prices, or also local wallets? (This needs a check on store policy.)
5. Guest mode: remove it, or keep a lawyer-approved, data-free version?
6. Songs: keep YouTube behind controls, or host them ourselves?
7. Confirm the market list, especially which European countries and whether Korea and Hong Kong are included.
8. Content workspace: absorb `story-media-pipeline` into `onepali-content`, or keep it separate and define a publishing contract?
9. Backend language: Rust (Koshi familiarity, axum skeleton) or another language the incoming team knows better?
