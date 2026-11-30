# Architecture plan review: working notes

Subject: `ONEPALI_V2_PLAN.md` (then 1,843 lines, at commit `613fd905`)
Started: 2026-11-27
Status: in progress. Intermediate notes, not the final review.

## Owner-confirmed goals (2026-11-27)

| Topic | Answer | Effect on the review |
|---|---|---|
| Why the redesign is happening | Content growth, reliability/bugs, long-term foundation | Rank work by: (1) educators can publish without code, (2) no lost progress or wrong metrics, (3) clean boundaries |
| Why move off Firebase | Scale/capability, server authority | Doing the server early is justified. Proving a second datastore early is justified only if Firestore limits are named |
| Team | Small team joining soon | The plan's scope is less of a concern, but it needs one clear critical path so new people can start |
| Not a driver | A new visual design, cost, vendor independence for its own sake | Figma/Widgetbook/Code Connect tooling is secondary |

## Review inputs

| Input | File | Status |
|---|---|---|
| Plan, read in full | — | done |
| Spot-check of 4 code claims | this file | done |
| Code deep-dive | `01-code-findings.md` | done |
| Comparable apps | `02-comparable-apps.md` | done |
| Vision (onepali.fun) | `03-vision-check.md` | done |
| Kids-app compliance | `04-compliance.md` | done |
| Koshi app and server (reference architecture) | `05-koshi.md` | done (added after v1 of the review, which had skipped it) |
| `../story-media-pipeline` | `06-story-media-pipeline.md` | done. The plan did not mention this repo |
| Other O Nepali repos | — | none found. The parent folder can't be listed (sandbox); GitHub `alpenlabs` has no other matching repos |
| Final review | `REVIEW.md` | done (v1); will be updated with the Koshi findings |

## Code claims confirmed so far

- `LessonBloc` creates `LessonRepository()` itself and watches a stream: `lib/src/features/lessons/blocs/lesson_bloc/lesson_bloc.dart:26`
- The client writes the user's plan: `lib/src/provider/pzone/pz_plan/pz_plan_provider.dart:72`
- Text scaling is turned off for the whole app: `lib/src/config/app_initializer.dart:225`
- Song completion has no once-only guard: `lib/src/screen/song/song_video_player_screen.dart:38-50`
- Size: 399 Dart files under `lib/`. Git history: one human committer in the last year.

## First-pass findings, re-checked against the goals

| # | Finding | Still valid after the goals? |
|---|---|---|
| 1 | The plan is too big for one developer | **Weakened.** A team is coming. Replace with: the plan needs a critical path and a list of deferred work |
| 2 | Security items (client-written plan, birth year as parent password) are scheduled late, in M10 | **Stronger.** Server authority is a stated driver, so entitlements belong in the first server slice |
| 3 | M1 sends public catalog reads through the API, then M7 moves them to a CDN | **Still valid.** Authority matters more than the catalog. Start with entitlements, rewards and progress writes |
| 4 | Moving progress writes to an HTTP API loses Firestore's offline queue, so an outbox must be built | **Still valid, and central to the reliability goal.** Needs an explicit decision on what to do in the meantime |
| 5 | Nothing says why Firebase must be replaceable | **Partly answered (scale/capability).** The plan still needs to name the Firestore limits it expects to hit |
| 6 | The framework comparison is not worth doing | **Still valid.** Nothing in the goals favours replacing Flutter |
| 7 | Kids-app compliance is missing | **Pending** the compliance review |
| 8 | The lesson-reset bug has a cheap fix (load the lesson once instead of streaming) | **Still valid**, and it is a reliability goal |
| 9 | The document is too long and heavily hedged | **Still valid**, and more important now that new people must onboard from it |

## Owner answers, second round (2026-11-27)

- **Firebase:** "Firebase is not for production." Moving off Firebase is a **committed migration**, not just keeping the option open. Finding 5 is resolved: the plan should treat leaving Firebase as the target, with a sequence and an end date, not a hedged "replaceability proof" (M11).
- **Content volume:** about 10 lessons, stories and songs today. The short-term target is **100–1,000**, a 10–100x increase. The **content pipeline is therefore the critical path:** authoring, validation, preview, media handling and publishing. Today these are the Apps Script scripts, and the plan defers a CMS. At this volume, a template-based authoring tool for educators belongs in the first milestones, not in M13 ("richer authoring").
- **Users and scale:** there are few users today. The goal is to build for a large number of users. The progress problems come from reading the code, not from user reports, but they still count as design requirements for scale. They are not urgent production fires.
- **Apple Kids Category: yes.** This makes guidelines 1.3 and 5.1.4 hard requirements, not optional:
  - no third-party analytics or advertising SDKs that collect identifiers;
  - a parental gate before any link out of the app or any purchase;
  - stricter review.

  The **YouTube embed** and any Firebase Analytics or Crashlytics are possible **release blockers**. The compliance review will confirm against the code.
- **Markets:** countries with significant Nepali populations. **Europe is a primary market, as the owner confirmed.** That means the UK plus the EU and EEA, with Portugal, Germany, Belgium, France, the Netherlands, Ireland and others to confirm. The other likely markets are the US, Australia, Canada, Japan, South Korea and Hong Kong. The Gulf states and Malaysia have many Nepali migrant workers without their children, so they are probably not family markets.
  - **Nepal and India are also markets**, as the owner confirmed. The reason given: quality Nepali-language children's content is scarce there too. This **reverses an assumption in the plan.** Sections 1.1 and 1.5 explicitly drop Nepal as a baseline and design only for the diaspora. Consequences:
    - **Devices:** in Nepal and India, families mostly use Android phones, often low-end. Tablets are much less common. The plan's tablet-first rule and its iPad-heavy forecast are wrong for these markets. Low-end Android phones become a primary device class, not a "preserved path". Plan section 1.5 has to be rewritten with separate device assumptions per market.
    - **Network and data cost:** connections are intermittent and data is expensive. Offline downloads, small media files (compressed audio, WebP or AVIF images, no autoplay video) and download size become product requirements, not just reliability work. CDN choice must include servers in South Asia (India has many; Nepal few).
    - **Pricing and payment** (*to verify*):
      - $6.99–$9.99 a month is out of reach for most families in these markets, so regional pricing tiers are needed.
      - Check whether Google Play and App Store purchases work in Nepal.
      - Local wallets (eSewa, Khalti) cannot sell in-app digital goods outside the store's billing system unless an alternative-billing program covers Nepal or India.
      - **This affects the entitlement model:** it may need prices by region, and possibly non-store or web purchase sources.
    - **Language:** the FAQ says navigation and instructions are in English. Children in Nepal may expect Nepali instructions, and children in India may be Nepali or Hindi speakers. The plan's separation of interface language from learning language (section 5.12) becomes necessary, not optional.
    - **Product framing:** the vision is "connect diaspora children with their roots". For children in Nepal the product is native-language early learning, not a link to their roots. The value, content tone and parent messaging differ. **Product question for the owner:** one app for both audiences, or different presets and collections per market?
    - **Privacy law** (*needs counsel*):
      - India's Digital Personal Data Protection Act 2023 and its 2025 Rules require verifiable parental consent for under-18s and prohibit tracking, behavioural monitoring and targeted ads aimed at children.
      - Nepal has the Individual Privacy Act 2018.
      - Cross-border transfer rules (India restricts transfers only to countries it blacklists) feed into the decision about where data is stored.
    - **Scale:** Nepal and India could become the largest user base by number. That supports the owner's goal of building for a very large number of users, and makes cost per user (CDN bandwidth, server reads) a real design limit.
  - **Japan is a primary market**, as the owner confirmed. It has one of the largest and fastest-growing Nepali communities, with many families and children in Japanese schools. What it changes:
    - **Interface language:** children raised in Japan are more likely to be comfortable in Japanese than in English. Interface languages therefore go beyond English and Nepali (Japanese, possibly Hindi later), so the interface-language setting must be designed for more than two languages from the start.
    - **Privacy law:** Japan's APPI. It has no specific children's code, but it covers cross-border transfers and requires consent for sensitive data (*needs counsel*).
    - **Devices:** iPads are common in Japan, so the tablet assumption holds better there than in Nepal or India.
    - **Pricing:** set a yen price tier.
  - **What Europe specifically changes:**
    - The age of digital consent under GDPR Article 8 is set by each member state, anywhere from 13 to 16. Consent and age handling must be configurable by country.
    - The UK has its own Age Appropriate Design Code and UK GDPR.
    - The EU Digital Services Act adds obligations for minors on online platforms. Legal counsel must confirm whether it applies here.
    - Users have rights to access, erase and move their data. Deletion and export must reach all copies, including backups and operation receipts.
    - Moving EU and UK data to US servers needs a lawful mechanism, such as the EU–US Data Privacy Framework or standard contractual clauses. **EU-region hosting, or a design that can place data by region, should be decided before choosing the datastore that replaces Firebase.**
  - **Compliance:** several regimes apply at once: COPPA (US), the UK Age Appropriate Design Code, GDPR-K (EU), the Australian Privacy Act and the upcoming Children's Online Privacy Code, Canada's PIPEDA, Japan's APPI.
  - **Data location:** the privacy policy says servers are in the US. Serving EU and UK users then needs a legal basis for cross-border data transfer. Choose the hosting region and data-location approach before choosing the replacement datastore.
  - **Latency:** users span Asia-Pacific, Europe and North America. Global CDN delivery of content and media matters more than server compute.

## What the answers change

| Area | Before | After |
|---|---|---|
| Moving off Firebase | Hedged, proven late (M11) | Committed. Plan the target store, hosting and order now. Firebase Auth is the last thing to move |
| Content pipeline | M7, with richer authoring in M13 | **First priority** together with server authority. 10 items to 1,000 is impossible without validated, template-based authoring and asset handling |
| Activity templates | About 20 templates migrated one by one | Lock down a small, well-tested set of activity types (supported by the comparable-apps research) so educators can produce at volume |
| Immutable releases and CDN | Possibly over-engineered | Justified at 1,000 items with media. Use a simple versioned JSON format with content-hashed asset URLs |
