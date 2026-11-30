# Kids-app compliance review

Collected: 2026-11-27 by a research subagent. It inspected the code read-only and checked official sources.
Caveat: Apple, Google Play and YouTube rules are **published platform policy**. COPPA, AADC, GDPR and Australian applicability questions are **legal interpretation that needs counsel**.

## Summary

The app contains **no ads, Firebase Analytics or Crashlytics**. The serious risks are:

- YouTube playback in child-facing screens
- no way to delete the parent account
- no link to the privacy policy inside the app
- microphone and camera permissions declared for features that do not exist
- more child profile data stored than needed

The plan puts deletion and the parent-recovery fix in M10, which is too late given app-store requirements.

## What the code shows

- **No ad or analytics SDKs.**
  - `pubspec.yaml:33-39` lists only Firebase core, auth, firestore, app_check, storage and messaging.
  - `ios/Podfile.lock` has no FirebaseAnalytics or GoogleAppMeasurement.
  - `AndroidManifest.xml:58` removes the Android advertising ID (`AD_ID`).
  - `global_config.dart:16` sets `showCrashlytics = true`, but nothing uses it.
- **YouTube embedded in child-facing song screens.**
  - `song_card.dart:42` and `new_songs_screen.dart:145` open `YoutubeVideoWidget`.
  - The widget sets `autoPlay: true` (`youtube_video_widget.dart:46-47`).
  - Thumbnails load directly from `img.youtube.com` (`utility.dart:170`).
- **Child profile data.**
  - The child model stores `full_name`, the **full date of birth** (`dob`), `parent_email`, completed lessons and screen time (`cuser_model.dart:13-24`).
  - The full date of birth is captured from `selectedDate.toString()` at `cregister_screen.dart:147`.
  - Avatars are preset images, yet each one is uploaded to Storage as `avatars/{childId}.png` and read back through a download URL anyone with the link can open (`media_utility.dart:27-32`).
- **Microphone and camera.**
  - The app declares `RECORD_AUDIO` (`AndroidManifest:4`) and the iOS microphone, camera and photo-library permissions (`Info.plist:47-52`).
  - Listen-and-repeat never actually records. The bloc never calls `startRecording`, and `_stopRecording` returns a placeholder file name, `'test.m4a'` (`listen_and_repeat_bloc.dart:113-115`).
  - Nothing uses the camera or photo picker.
- **Parent gate.**
  - The gate is a 4-digit passcode that can be reset by entering the parent's birth year (`passcode_service.dart:152-186`, `parent_screen.dart:88-175`).
  - Registration labels the birth-year field "Used as Parent Zone password" (`rs_3.dart:126`).
- **Deletion.**
  - Only child-profile deletion exists (`cuser_provider.dart:382-440`), and it leaves the child's avatar in Storage.
  - There is no way to delete the parent account.
  - The app never revokes the Sign in with Apple token on deletion.
- **Privacy policy.** The app has no link to a privacy policy or terms. The only contact is a support email link (`app_constants.dart:10`).
- **Other findings.**
  - iOS allows unencrypted HTTP to any server (`NSAllowsArbitraryLoads`, `Info.plist:42-45`).
  - The push-notification token is stored on the parent's user document (`utility.dart:267`).
  - External links, sharing and review prompts sit in parent settings, behind the gate (`psetting_screen.dart:21`).

## Risks, ranked

1. **YouTube in the children's area.**
   - *Platform policy:* YouTube API Developer Policies III.J (child-directed apps) and III.E.4.j require checking each video's "made for kids" status, disabling tracking, and complying with COPPA and GDPR. III.E.4.i: autoplay sends data to YouTube before the child interacts. Apple guideline 1.3 forbids links out of the app unless they are behind a parental gate, and the YouTube player's own UI contains such links.
   - *Legal (needs counsel):* under COPPA, the app operator is responsible for what an embedded third party collects.
   - *Plan:* move this to M0/M2. Either disable autoplay, check "made for kids" status and remove YouTube links out of the app, or host the song videos yourselves on the CDN.
2. **No parent-account deletion.**
   - *Platform policy:* Apple guideline 5.1.1(v) and Apple's deletion guidance require deleting the full account inside the app and revoking the Sign in with Apple token. Google Play's data-deletion policy requires in-app deletion plus a web link.
   - *Plan:* deletion is scheduled for M10. Move a minimal version, still running on Firebase, to M1/M2. It must remove Storage avatars, the push token and the Apple token.
3. **No privacy policy in the app.**
   - *Platform policy:* Apple 5.1.4(b) and Google Play Families require an accurate privacy policy. COPPA requires a direct notice to parents and an online notice.
   - *Plan:* make it an M0 release gate, together with an inventory of every data flow.
4. **COPPA consent under the 2025 amended rule.** The rule took effect on 2025-06-23 and compliance was required by 2026-04-22, so **it applies now**.
   - *Legal (needs counsel):* whether data the parent types in counts as collected "from a child", and what consent and notice are needed.
   - *Platform/legal requirements:* the amended rule requires a written data-retention policy and a written security programme. It also adds biometric identifiers, such as voiceprints, to the definition of personal information.
   - *Plan:* store a birth year or age band instead of the full date of birth, and write down how long each field is kept.
5. **Microphone declared but unused.**
   - *Platform policy:* Apple asks apps to request only the permissions they need. Google Play Families requires disclosing microphone and camera data from children.
   - *Legal:* COPPA's audio exception (§312.5(c)(9)) covers only immediate use followed by deletion. Uploading recordings or scoring pronunciation could make them voiceprint (biometric) data.
   - *Plan:* make "recordings stay on the device, are deleted immediately, and are never uploaded" an acceptance criterion. Remove the camera and photo permissions now.
6. **Birth-year parent gate.**
   - *Platform policy:* Apple 1.3 requires a parental gate before links and purchases. The "Add for $5" purchase in the drawer (`drawer_screen.dart:241`) needs checking. A birth year is easy to guess, and the app itself tells users it is the password.
   - *Plan:* the plan already calls for replacing birth-year recovery, but not until M10. Move it to M2.
7. **App-store category declarations.**
   - *Platform policy:* the Apple Kids Category choice is effectively permanent. Declaring a children-only audience on Google Play brings the Families rules: no advertising or device identifiers, and only approved SDKs. Google Sign-In and Firebase must comply.
   - *Plan:* write a decision record (ADR) in M0, and add an SDK allow-list check to CI.
8. **Avatar links and transport security.** Avatar files that anyone with the link can open, plus permitted unencrypted HTTP, conflict with the required security programme.
   - *Plan:* covered by private media uploads in plan section 4.10.
9. **UK, EU and Australia** (legal; all need counsel).
   - *UK:* the 15 standards of the Age Appropriate Design Code, including high-privacy defaults and data minimisation. The Data (Use and Access) Act 2025 adds a duty on children's "higher protection matters", reportedly in force since 2026-02-05.
   - *EU:* the age at which a child can consent under GDPR Article 8 varies from 13 to 16 by member state.
   - *Australia:* the OAIC Children's Online Privacy Code must be registered by 2026-12-10; its start date is not yet set.
   - *Plan:* carry out a data protection impact assessment (DPIA) in M0.

## Section the agent recommends adding to the plan

Title: "Children's privacy and store compliance gates".

- **M0 release gates:**
  - Decide the app-store categories and declared audience.
  - Inventory every SDK and data flow.
  - Publish a privacy policy and a direct notice to parents.
  - Write a data-retention schedule.
  - Carry out a counsel-reviewed DPIA.
- **M1/M2:** in-app account deletion with Sign in with Apple token revocation; the YouTube controls from risk 1.
- **M2:** replace the parent gate and the birth-year recovery.
- **CI checks** (plan section 4.13): fail the build on a banned SDK (analytics, ads, or Crashlytics without review), on new or changed permissions, or on any link out of the app reachable from child screens.
- **Change-review trigger:** any new child data, recording, telemetry or third-party SDK needs a privacy review first. This turns the principle in plan section 1.4 into a required step.

## Agent caveats

- No Firebase guidance on Analytics or Crashlytics in kids' apps was found. This does not matter today, since neither is installed.
- It did not check whether the Australian code has been finalised, or the current date of the Google Play Families page.

## Sources

- [Apple App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) (1.3, 5.1.1(v), 5.1.4)
- [Apple: offering account deletion](https://developer.apple.com/support/offering-account-deletion-in-your-app/)
- [Amended COPPA Rule, Federal Register 2025-05904](https://www.federalregister.gov/documents/2025/04/22/2025-05904/childrens-online-privacy-protection-rule)
- [FTC COPPA rule](https://www.ftc.gov/legal-library/browse/rules/childrens-online-privacy-protection-rule-coppa)
- [Google Play Families policy](https://support.google.com/googleplay/android-developer/answer/9893335?hl=en)
- [Play Families self-certified ads SDKs](https://support.google.com/googleplay/android-developer/answer/12918983)
- [YouTube API Developer Policies](https://developers.google.com/youtube/terms/developer-policies)
- [YouTube made-for-kids status](https://developers.google.com/youtube/v3/guides/made_for_kids_status)
- [ICO Children's code (AADC)](https://ico.org.uk/media/for-organisations/uk-gdpr-guidance-and-resources/childrens-information/childrens-code-guidance-and-resources/age-appropriate-design-a-code-of-practice-for-online-services-2-1.pdf)
- [ICO: using children's information](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/childrens-information/using-childrens-information-a-guide/)
- [OAIC Children's Online Privacy Code](https://www.oaic.gov.au/privacy/privacy-registers/privacy-codes/childrens-online-privacy-code)
- [OAIC exposure draft](https://www.oaic.gov.au/news/media-centre/oaic-releases-exposure-draft-of-the-childrens-online-privacy-code)

## Reviewer notes

- **Correction to my earlier concern:** Firebase Analytics and Crashlytics are **not** in the app. The website's privacy claim of "No third-party SDKs and analytics" is still inaccurate, because the Firebase SDKs and the YouTube player are third-party Google SDKs. Change either the wording or the app.
- **Europe gaps the agent did not cover** (the owner made Europe a primary market):
  - transferring EU and UK data to US servers (the policy says the servers are in the US) needs the EU–US Data Privacy Framework or standard contractual clauses, or hosting in the EU or by region;
  - the EU Digital Services Act provisions on minors may apply;
  - Article 8 consent ages need to be configurable per country.
  These affect the choice of datastore and hosting that will replace Firebase.
- **Effect on milestone order:** account deletion, the privacy policy link, the YouTube controls, the parent gate, and cutting child data (full date of birth to birth year; avatar references instead of uploads) are all **small changes needed for Kids Category approval**. They should come before the large architecture work, and most do not need the new backend.
- **New finding for the code review:** listen-and-repeat is a placeholder that does not record. Its template claims a capability the app does not have.
