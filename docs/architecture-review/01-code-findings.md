# Code findings: the plan's claims checked against the source

Collected: 2026-11-27 by a code-review subagent at commit `613fd905`. The agent read code only and changed nothing. It did not run tests.
Paths are relative to `lib/src/` unless they start with `scripts/` or `test/`.

**Summary:** most of the plan's claims about the source are correct. The plan misses two things: the old lesson player is **unreachable dead code**, which changes several of its migration and metrics claims, and the content scripts have a **critical write-access problem**.

## 1. The plan's claims, checked

| Claim | Verdict | Evidence |
|---|---|---|
| Providers are built as static, preconstructed instances | Confirmed | `config/provider_config.dart:8-75` (25 static providers) |
| `injector.dart` is empty | Confirmed | file is 0 bytes |
| Screens run Firestore queries directly | Confirmed | `course_screen.dart:25,44`, `story_screen.dart:43,62`, `new_songs_screen.dart:111`, `songs_category_grid.dart:25`, `lesson_category_page.dart:60`. The plan missed `paverage_learning_widget.dart:130` |
| There are two different lesson models | Confirmed | `core/model/course/course_model.dart` (plain classes) vs `features/lessons/models/lesson.dart:36` (generated union of 21 lesson types plus `unknown`) |
| Recommendations can open the old `lesson_content_screen` | **Wrong in practice** | It is built only at `recommended_lessons_list.dart:123`, and `RecommendedLessonsList` is never instantiated. The old player is dead code |
| Template list; `conversation_view` | Confirmed | 21 template folders match. `ConversationView` is a sub-view used only by `ball_slide_view.dart:35` |
| "Use one explicit exhaustive renderer dispatch" | Partly right | A type switch already exists at `lesson_page.dart:264-412`, but its catch-all branch `_ =>` (line 412) stops the compiler from flagging lesson types it does not handle |
| `AuthRepository` exposes `UserCredential`; Google and Apple sign-in are unimplemented there | Confirmed, but the repository is **dead code** | `repo/auth/auth_repo.dart:30-35`. It has no callers |
| Birth year is the Parent Zone password and resets the passcode | Confirmed | `rs_3.dart:126,145`; `passcode_service.dart:151-176` |
| Media caching uses a manual per-template switch with gaps | Confirmed | `media_cache_manager.dart:30-108`. Tea-making is commented out (:66); holi and lesson-recommendation are missing |
| The network branch of `CustomImage` ignores `boxFit` | Confirmed | `custom_image.dart:108,129` |
| Metrics behaviour as described in plan §4.9.1 | Mostly right | Lesson once-guard at `lesson_page.dart:138`; story IDs come from `nameEn` (`story_provider.dart:165`); the reward needs 5 completed lessons (`reward_provider.dart:9,387`); `markActiveLearningDay` has no caller; `LearningSessionWrapper` is unused. However, the `LAudioProvider.nextContent()` completion and the "legacy lesson-screen session" both live only in the dead player |
| `incrementTotalLessonsCompleted` reads a list, appends, and writes it back | Confirmed | `lesson_provider.dart:40-88`. Errors are only logged |
| `onepali_recom_db.dart` is fully commented out | Confirmed | 110 lines, none live |
| Font declarations have no weight metadata | Confirmed | `pubspec.yaml:122-138` |
| `story_repo_test` asserts nothing real | Confirmed | `test/repo/story/story_repo_test.dart:34` |

## 2. Problems the plan misses, most severe first

1. **CRITICAL: the content scripts write to Firestore using only the public API key.** All 7 scripts hardcode `API_KEY` (`scripts/*.gs:3`) and send REST PATCH requests with no authentication header (for example `plan_appscript.gs:25-28`). If these scripts still work, the deployed security rules must let *anyone* write to `courses`, `plans` (which hold prices), `reward_collection`, `blog`, `stories`, `songs` and `printables`. Check the deployed rules first. This outranks the plan-assignment concern.
2. **CRITICAL (privacy): some child data sits in top-level collections keyed only by `childId`.** `recom_lesson`, `recom_song`, `recom_story`, `creward` and `notification_setting` store no parent identifier (`recommended_lesson_provider.dart:39,67`, `reward_provider.dart:108,119`). Security rules cannot check who owns these records, so any signed-in user may be able to read or write another child's data.
3. **HIGH: deletion is incomplete.** Deleting a child leaves its `users/{p}/children/{c}/completed_content` subcollection behind (`cuser_provider.dart:410-440`). There is no way to delete the parent's account at all, which Apple guideline 5.1.1(v) and COPPA require.
4. **HIGH (blocks content growth): the lesson screens children actually use have no authoring tool.** `lesson_appscript.gs:2` writes to `courses`, which only the dead UI reads (`lesson_provider.dart:110`). There is no script in the repo for the live collections: `lesson_levels/*/categories`, `lessons/{id}/contents`, `story_levels` and `song_categories`. The offline "retry" button also refetches `courses` (`home_screen.dart:121`).
5. **HIGH (wrong metrics and lost progress):**
   - The only code that saves lesson "continue learning" progress is in the dead player (`saveOrUpdateLessonProgress`), so the live lesson player never records where a child stopped.
   - Learning time is recorded only by `story_content_screen.dart:31`, so "average daily learning time" counts stories only.
6. **HIGH: signing out leaves the previous account's data in memory.** Sign-out happens before the reward listeners are cancelled, and the static providers are never reset (`auth_provider.dart:465-480`). The next account to sign in can see the previous child's data. Sign-out also wipes all saved preferences.
7. **MEDIUM: offline use is unreliable.** The media cache holds at most 100 objects (`media_cache_manager.dart:24`), and caching starts without waiting for the result (`lesson_page.dart:210`). There is no crash reporting (no Crashlytics or Sentry), so failures on users' devices go unseen.
8. **MEDIUM (performance):**
   - Streams are created inside `build()`, so they resubscribe on every rebuild (`course_screen.dart:44`, `story_screen.dart:62`, `new_songs_screen.dart:111`).
   - Each level row opens its own listener (`course_screen.dart:83`, `story_screen.dart:101`).
   - The story catalog streams whole story documents.
   - The codebase has only 2 query `.limit(` calls.
9. **MEDIUM (weak parent-passcode security):**
   - The passcode attempt counter is written by the client, so the lockout can be bypassed (`passcode_service.dart:126-145`).
   - The PIN is protected with a single salted SHA-256 hash, which is fast to brute-force (`passcode_utility.dart:25`).
   - Web App Check uses the placeholder key `'recaptcha-v3-site-key'` (`app_check_util.dart:20`).
10. **LOW:**
    - `assignPlanToUser` has no callers, and there is no in-app purchase package, so **no entitlement exists in the app yet**.
    - `flutter_dotenv` is unused.
    - `responsive_builder` and `flutter_flip_card 0.0.6` are thin or stale dependencies. `youtube_player_flutter` runs inside a web view.
    - `custom_image.dart:137` has an operator-precedence bug: `width ?? 0 / 2` divides 0 instead of the width. Line 70 force-unwraps `width!`, which can be null.
11. **Test reality:**
    - 65 test files, 181 tests, and 26 placeholder `expect(true, isTrue)` assertions across 24 files.
    - **There are no tests under `features/lessons`**, which holds 124 files: the live player and every template.
    - The only lesson widget test covers a widget used only by the dead player.

## 3. Where coupling is worst, and what to fix first

The worst coupling is not the screens. It is the way every provider works out who the current parent and child are on its own:
- 39 direct `FirebaseAuth.instance` uses
- 19 `ChildLocalStorage.getCurrentChildId` calls across 13 files
- 21 `GuestUtil.isGuestUser` checks
- 27 places where providers or helpers pull other providers out of the widget tree (`BuildContext`), for example `MetricsTrackingHelper` and `laudio_provider.dart:154`

Firestore calls are concentrated in `cuser_provider` (13), `reward_provider` (11), `screen_time_service` (10) and `pz_notification_repo` (9).

Building the new backend (M1) before fixing this puts the API on top of client logic that is scattered and partly dead. The cheapest high-value steps, in order:

1. **Lock down Firestore security rules** (about a day). Stop the scripts' API-key-only writes, and move the top-level child collections under `users/{p}/children/{c}`.
2. **Delete dead code:** the old player, `RecommendedLessonsList`, `LessonAudioProvider`, `courses` and `fetchCourses`, `AuthRepository`, the commented-out database file and `flutter_dotenv`. This removes roughly 1,500 lines, and with them the plan's "player parity" work for code nobody can reach.
3. **Add one `LearnerScope` service** that holds the parent, child and guest state. Inject it everywhere, and reset all providers on sign-out and when switching child.
4. **Fix completion writes.** Use one idempotent completion workflow (safe to retry without double-counting). Add a once-guard for song completion. Wire lesson resume and session timing into `LessonPage`.
5. **Move the 7 Firestore streams out of UI files** into repositories that are created once, not inside `build()`.
6. **Replace the media cache's manual list** with an asset list provided by each lesson type, and remove the `_` catch-all so the type switch is exhaustive.
7. **Write a lesson authoring script** for `lessons/{id}/contents` that validates content using the app's own decoding code. This is the real first step toward educators publishing without code changes, and it can happen before the CDN work in M7.

## 4. Size

Generated `.g.dart` and `.freezed.dart` files are excluded.

| Area | Files | Lines of code |
|---|---|---|
| `screen` | 97 | 20,091 |
| `core` | 131 | 15,454 |
| `features` | 124 | 13,037 |
| `provider` | 31 | 5,955 |
| `config` | 5 | 740 |
| `repo` | 6 | 272 |
| **Total** (including the `lib/` root) | about 374 | about 55,800 |

- **Firestore use:** 53 `FirebaseFirestore` references and 111 `.collection(` calls, each spread across 33 files; 7 UI files import `cloud_firestore`; 12 live `.snapshots()` listeners.
- **State management:** 29 ChangeNotifier providers (25 of them static) and 18 Blocs or Cubits.
- **Largest files:** `lesson_content_screen.dart` (1,166 lines, dead code) and `lesson_page.dart` (441 lines).

## Reviewer notes

- **This corrects my first-pass review.** I recommended starting the backend with entitlements. The code shows **no entitlement or in-app purchase exists yet**: `assignPlanToUser` has no callers. Entitlements are therefore *new work* to build on the server from the start, not a migration. The more urgent security items are the script write access and the child collections that rules cannot protect.
- **The plan's player-consolidation milestone (M8) mostly disappears.** The old player is dead code: delete it rather than reaching "parity" with it.
- **The content-growth goal is blocked today.** There is no authoring path for the live lesson collections. With 10 items now and a target of 1,000, a validated authoring tool is the most important piece of work.
- **The reliability goal has concrete gaps:** lesson resume is never saved, learning time covers only stories, and nothing reports crashes.
