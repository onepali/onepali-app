# Vision check: onepali.fun compared with the plan

Collected: 2026-11-27 by a research subagent.
Pages read: Home, About, FAQ, Contact, Privacy, Terms. The site has no pricing, features or blog pages; pricing appears only in the FAQ and Terms.

## 1. What the site promises

- **Audience:** "overseas families who want their children to embrace their Nepali roots". The site describes the app as a bridge to grandparents, to relatives in Nepal, and to family traditions. ([About](https://onepali.fun/about))
- **Age range:** "ages 3 to 8" ([FAQ](https://onepali.fun/faq)). The privacy policy says the app is "directed toward children under the age of 13".
- **Features promised:**
  - letter tracing
  - vocabulary quizzes
  - traditional stories and songs
  - "play, listen, speak, read and write"
  - festival and food culture
  - lessons "tailored to their age"
  - parent progress tracking and screen-time limits
  - printable worksheets
  - everyday conversation, rhymes and themed songs
  - animated stories on the YouTube channel
  - "Connect with Nepali families to keep learning beyond the app" (About)
- **Pricing (FAQ and [Terms](https://onepali.fun/terms)):**
  - 7-day free trial
  - $6.99 a month billed annually, or $9.99 a month billed monthly
  - one subscription covers up to 3 children; each extra child profile costs $5
  - billing only through the App Store or Google Play
  - after cancelling, access continues until the end of the paid period
- **Platforms:** iOS and Android, on "tablets and mobile devices", with tablets recommended. No web app.
- **Languages:** Nepali is the learning language. "Navigation and instructions are in English" (FAQ).
- **Privacy ([policy](https://onepali.fun/privacy-policy)):**
  - an adult must create a verified account before a child uses the app
  - the policy claims verifiable parental consent
  - "No third-party SDKs and analytics"
  - servers are in the US
  - child data is erased "from active systems and backups"
  - the Parent Zone password is the parent's year of birth
- **Offline:** only printables are described as working offline. The app makes no offline promise.
- **Launch status is inconsistent:** the home page says the MVP has been released, while the FAQ says it describes "planned features for 2026 launch".

## 2. Gaps between the site and the plan

### Promised on the site, but missing or ignored in the plan

- **The subscription model.** The plan has only a generic "server-verified entitlement" (lines 399, 867, 1332). It does not cover the trial, monthly versus annual billing, access lasting until the paid period ends, or the **limit of 3 children with paid extra seats**. The seat limit is a count-based entitlement and has to be enforced when a child profile is created (the Children module, line 860), not only when content is opened.
- **Guest mode conflicts with the privacy policy.** The plan's first journey includes a "Guest/child scope" (line 34), and line 687 proposes browsing without signing in. The policy says an adult with a verified email "must… create an account before permitting a child to use the App".
- **The 3–8 age range is never stated.** Many 3–5 year olds cannot read, so audio-first instructions are essential, not optional. "Tailored to their age" also conflicts with the plan's rule to keep learning level separate from age (line 28). Age can still feed discovery, since the year of birth is already collected.
- **Community.** The About page promises connecting with other families, but plan section 1.6 excludes any social network. Excluding it is the safer choice for children; the site's promise needs to match, for example by saying this happens outside the app.
- **Privacy and compliance.** The plan never mentions COPPA, verifiable parental consent, US data hosting, deleting child data from backups, or the "no third-party SDKs" claim. Firebase and the YouTube embed are both Google services, so that claim is doubtful.

### In the plan, but not traceable to the site

- Schools, community settings, institution-managed accounts, "deployment partners" and device-provisioning partnerships (section 1.5). The site describes a consumer app sold through the app stores.
- Web as a secondary platform. The site has no web app.
- The full offline design (G6, section 5.9). It fits the owner's reliability goal, but it is not a marketed feature.
- Replacement plans for every Firebase service. These are justified by the owner's goals, not by anything on the site.

### Consistent with the site

The roots framing, the grandparents quotation (line 26), stories, songs, printables, parent controls, YouTube with no offline promise (line 767), and deferring speech features and multiple guardians (section 5.12).

## 3. What this means for the architecture

1. **Entitlement model.** A server-side entitlement per account that records the plan, the billing period, the trial state, which store it came from and the number of child seats. It is updated from App Store and Google Play server notifications. It must follow the account across iOS and Android, because the policy allows one account on several devices. Make this an early decision instead of leaving it in M10: it is revenue, and the client can currently write it (line 203).
2. **Child profiles.** Creating a profile becomes a server operation that checks the seat limit. Decide what happens when a subscription lapses while the account has more than 3 profiles.
3. **Consent before any child access.** Account creation and parental consent must come before any child scope. Remove guest mode, or have a lawyer approve a narrow version of it.
4. **Privacy in the backend design.** Host in the US. Child-data deletion must reach backups, operation receipts (line 1388) and event logs. Make the list of third-party services match the policy wording.
5. **Language.** English interface and Nepali content, with audio narration. The plan's separate interface and learning languages (section 5.12) already fit this.
6. **Offline** is a reliability feature only, not a marketed one.

## Reviewer notes

- **Two new findings I missed in my first pass:**
  - Guest mode conflicts with the privacy policy, which requires an adult account first.
  - Seat-based entitlements (3 children, $5 per extra seat) are missing from the plan.
- **Confirmed:** pulling entitlements early is right. They are revenue, the client can currently write them, and they were a stated reason for the backend move (server authority).
- **New risk:** "No third-party SDKs and analytics" is a public claim. If the app ships Firebase Analytics or Crashlytics, or embeds YouTube, the claim may be untrue. The compliance review checks this against `pubspec.yaml`.
- **Cut from the plan:** web, institutions and device provisioning do not trace to the vision.
