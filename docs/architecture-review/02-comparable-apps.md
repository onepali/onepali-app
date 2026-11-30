# Comparable apps research

Collected: 2026-11-27, by a research subagent using web sources.
Caveat: the agent worked from a summary of the plan, not the plan itself. Duolingo is the only comparable app with public engineering write-ups. Facts not publicly documented are marked **(unverified)**.

## Comparable apps

### Khan Academy Kids (ages 2–8, from Duck Duck Moose, which Khan acquired in 2016)

- **Client tech:** not published **(unverified)**. Khan's main app moved to React Native, but nothing confirms the Kids app did.
- **Offline:** mostly online. Only one Library area, "Kodi's Suitcase", works offline.
- **Parents and children:** several child profiles per parent; a parent section can restrict things such as videos.
- **Money and privacy:** entirely free, with no ads, subscriptions or in-app purchases.
- **Content authoring:** not documented **(unverified)**.

Sources: [pricing](https://www.khanacademy.org/kids/pricing), [help center](https://khankids.zendesk.com/hc/en-us/categories/360000586232-Khan-Academy-Kids), [TechCrunch](https://techcrunch.com/2016/08/26/kids-app-maker-duck-duck-moose-joins-khan-academy/), [React Native post](https://blog.khanacademy.org/our-transition-to-react-native/)

### Duolingo ABC (literacy, ages 3–8)

- **Client tech:** separate native apps. iOS launched in 2020; Android (Kotlin, split into feature modules) in 2023.
- **Audio:** narration is assembled at runtime from reusable clips (letter, "says", phoneme) and synchronised with the animation.
- **Offline and money:** advertised as working offline; free, with no ads and no in-app purchases.
- **How the main Duolingo app handles progress and content:**
  - It keeps a local copy of course progress and updates it immediately, even when offline.
  - Finished sessions are queued and uploaded when the connection returns.
  - It deliberately does not predict the outcome of paid actions or other important results before the server confirms them.
  - Offline lessons download only after the home screen has loaded.
  - It is moving from downloading the whole course's metadata to downloading only the current section, which cuts that data by up to 90%.
  - AI-generated content is formatted and published to S3, where the app picks it up.
- **Content authoring for ABC itself:** not documented **(unverified)**.

Sources: [ABC Android](https://blog.duolingo.com/a-good-read-building-duolingo-abc-for-android/), [frontend prediction](https://blog.duolingo.com/frontend-prediction/), [engineering problems](https://blog.duolingo.com/unique-engineering-problems), [Airflow case study](https://www.astronomer.io/airflow-in-action/duolingo/), [App Store](https://apps.apple.com/us/app/learn-to-read-duolingo-abc/id1440502568)

### Lingokids

- **Client tech:** Ruby on Rails backend, React Native app shell, games built in Unity.
- **Content model:** game mechanics are modular and reused across subjects and difficulty levels. Only 20–30% of prototypes reach production. Educators curate the text and voice-over. Whether games are delivered as data or need an app update is **(unverified)**.
- **Offline:** a paid (Plus) feature. Parents download individual activities from the Parents Area.
- **Parent gate:** the parent enters a birth year to open the Parents Area, which contains the subscription, screen-time limits and accounts.
- **Free vs paid:** free users get 10 activities a day. Plus adds offline play, 4 child profiles and screen-time limits.
- **Privacy:** COPPA compliant and kidSAFE certified.

Sources: [engineering jobs](https://jobs.lingokids.com/departments/engineering), [prototypes](https://lingokids.com/blog/posts/lingokids-prototypes), [offline](https://help.lingokids.com/hc/en-us/articles/212078109-Can-I-use-Lingokids-offline), [Parents Area](https://help.lingokids.com/hc/en-us/articles/115005129325-Parents-Area), [safety](https://help.lingokids.com/hc/en-us/articles/205124431-Is-it-safe-for-kids)

### Heritage-language apps

- **Gus on the Go:** a separate app for each language, about $3.99 each, covering roughly 30 languages including Hindi and Filipino. Each has 10 vocabulary lessons and games. Content appears to ship inside the app with no backend **(unverified)**.
- **Dinolingo:** 50 languages, ages 2–14. One subscription covers up to 6 children. It has a parent dashboard with progress reports and syncs across devices; offline is limited to downloaded videos.
- **Little Pim:** mostly video, $9.99 a month.
- No Nepali, Tamil or "Kahani" app with a publicly documented architecture was found.

Sources: [Gus Filipino](https://apps.apple.com/us/app/gus-on-the-go-filipino/id774937812), [Dinolingo reports](https://help.dinolingo.com/article/311-where-are-the-child-reports), [Dinolingo App Store](https://apps.apple.com/us/app/id1537076111), [roundup](https://lingopie.com/blog/best-language-learning-apps-for-kids/)

### PBS Kids

- Collects no personal information from children and shares only anonymised data. GBH (a PBS station) collects only anonymous, aggregated analytics. Both claims come from third-party reviews, not the policies themselves.

Sources: [Common Sense review](https://privacy.commonsense.org/review/PBS-Kids), [GBH kids privacy](https://wgbh.org/privacy/kids)

## UX patterns these apps share

- Instructions are narrated first, for children who cannot read yet.
- Large touch targets.
- A world or hub to explore, with an adaptive or guided path inside it (Khan, Lingokids).
- Parent gates are simple knowledge checks such as birth year, not PINs.
- Several child profiles on one shared family device.
- Offline content is chosen by the parent per activity (Lingokids) rather than downloading the whole catalogue.

## Lessons for O Nepali, as reported by the agent

1. **YouTube songs are the biggest App Store risk.** Apple's Kids Category rules forbid links out of the app unless they are behind a parental gate, and they restrict third-party analytics ([guidelines 1.3 / 5.1.4](https://developer.apple.com/app-store/review/guidelines/)). An embedded YouTube player shows YouTube branding and related videos, and it tracks viewers. The options are: host the song videos yourself on the CDN, put YouTube behind the parent gate, or stay out of the Kids Category. Firebase Analytics needs the same check. None of the comparable apps send children to YouTube.
2. **Local-first progress with an outbox matches what Duolingo does.** Copy Duolingo's limit: never update entitlements or purchases optimistically, only after the server confirms. Treat progress events as append-only facts that the server merges, not as general conflict resolution.
3. **Immutable content releases on a CDN fit the industry pattern.** The risk of over-engineering is a full signed-manifest and compatibility system for one educator team and a few hundred lessons. Start with versioned JSON, asset URLs that include a content hash, a minimum app version for each activity type, and downloads one unit at a time.
4. **Templates are right; keep the set small.** Lock down 5–8 well-tested activity types before promising "no app release needed". A new mechanic will still need an app update, as it does at every comparable app.
5. **Offline should mean downloads the parent chooses, and it can be a paid perk.** Automatically downloading the whole catalogue is probably more than needed.
6. **Make audio-first a rule in the content schema.** Every prompt carries an audio clip ID. Consider assembling narration from reusable clips, as Duolingo ABC does. Instructions are narrated in Nepali, with English optional for parents who play along.
7. **Keep the parent zone and gate simple.** A birth-year or maths gate, multiple child profiles, screen-time limits and a short progress summary cover what Lingokids and Dinolingo offer.
8. **The separate API may be early.** Gus works with essentially no backend. The CDN releases plus Firebase Auth and in-app purchases may be enough until entitlements or educator workflows outgrow Firebase.

## Reviewer notes (reconciling with the owner's goals)

- **Lesson 8 conflicts with a confirmed goal.** The owner gave server authority as one reason for the backend move. The API is still justified for entitlements, rewards and progress; what this research suggests is that the API should *not* serve the catalog.
- **This changes my earlier criticism of the birth-year gate.** A birth-year gate is common industry practice (Lingokids uses one) for keeping children out of adult screens. The real problems are narrower: O Nepali's copy calls the birth year a *password*, uses it for *recovery*, and lets it protect sensitive actions such as plans and deletion.
- **Confirmed by this research:** the YouTube and Kids Category risk is the most likely issue to block a release. The compliance review will check it against the code.
- **Supports my earlier advice to cut back:** start with simpler content releases, a small locked set of activity types, and parent-chosen downloads.
