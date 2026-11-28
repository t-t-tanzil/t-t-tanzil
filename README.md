<div align="center">
# Taqi Tahmid Tanzil
 
### Senior Mobile AI Engineer
 
Android · Flutter · Kotlin Multiplatform · FastAPI · On-Device ML & LLM Integration
 
I build mobile apps that keep working where demos break, and I own the product around them: the app, its API, its AI features and the store release.
 
9 years in mobile engineering · 20+ apps shipped · 4 apps on Google Play built solo
 
[![Portfolio](https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=google-chrome&logoColor=white)](https://www.taqitahmid.dev/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/t-t-tanzil/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:t.tanzil92@gmail.com)
 
</div>
---
 
## What I'm building
 
Since May 2026, I've been building and shipping my own products under **Taqsoft**. I pick the problem, set the price and build every layer myself: app, backend, billing, AI and release.
 
| Product | What it does | What I built |
|---|---|---|
| [**TaqLens**](https://play.google.com/store/apps/details?id=app.taqlens) | Offline-first camera translation and language-learning app. Reads, translates, speaks and explains text from signs, menus and pages. | Kotlin Multiplatform · Native Compose and SwiftUI · On-device text recognition and translation · FastAPI · Google Cloud Run · Gemini |
| [**Vexylt**](https://play.google.com/store/apps/details?id=com.taqi.vexylt) · [Web](https://vexylt.com/) | Link-in-bio product with customizable pages, QR sharing, analytics and a Pro tier. | Kotlin Multiplatform · React web app · Python · FastAPI · PostgreSQL · Google Play Billing · RevenueCat |
| [**Savecount**](https://play.google.com/store/apps/details?id=com.taqi.savecount) | Renewal and expiry tracker that turns scanned documents into renewal records. | Flutter · Firebase · On-device document scanning (ML Kit) · Gemini translation · RevenueCat |
| [**Ignyr**](https://play.google.com/store/apps/details?id=com.taqi.Ignyr) | Habit and streak tracker with recurring schedules, reminders, statistics and a global leaderboard. | Flutter · Firebase |
| [**Dogshow**](https://play.google.com/store/apps/details?id=com.taqi.dogshow.dog_show) | Dog-breed explorer with galleries, search and a Dog of the Day. | Flutter · Dog CEO API |
| [**SmartJSONViewer**](https://smartjsonviewer.com/) | Web-based JSON formatter and explorer. | React · Vite |
 
### A closer look at the engineering
 
**TaqLens — offline translation with no cloud cost per use**
 
- Shared business logic and SQLDelight database through Kotlin Multiplatform, with native Jetpack Compose and SwiftUI interfaces.
- Text recognition and translation run on the phone: ML Kit on Android, Apple Vision and Apple Translation on iOS.
- Optional higher-quality translation and explanations from Gemini, through my FastAPI service on Google Cloud Run.
- Cloud features need user consent, are rate-limited per user, use schema-constrained output and store no text.
- 230+ tests. When v1 crashed on launch, I shipped the fix within a day, wrote the post-mortem and added a release check that blocks a broken build.
**Vexylt — subscription rules enforced on the server**
 
- Kotlin Multiplatform Android app and companion React web app.
- Moved the backend off Firebase to Python, FastAPI and PostgreSQL on Cloud Run: REST APIs, authentication and page-view/link-click analytics.
- Free-plan limits checked on the server; Pro granted only by the payment webhook. ~580 tests in CI.
- Replaced a readiness check that used 81% of the database free tier with one that skips the database.
**Savecount — no more typing in warranty details**
 
- Flutter app on Firebase.
- Document scan runs on the phone (ML Kit plus a rule-based parser) and fills in the renewal item.
- When online, only extracted text goes to Gemini for translation; photos never leave the device.
- Low cost per scan lets Pro be a one-time purchase through RevenueCat instead of a subscription.
### How I build
 
- **Phone first, cloud when it earns its cost.** On-device ML runs offline; cloud AI runs only with consent and per-user limits.
- **Rules that matter live on the server.** Plan limits and paid access are enforced by the backend and payment webhooks, not the app.
- **Measure, then fix.** Tests, crash rates, cost per request.
- **Own failures openly.** Post-mortems and release checks, not quiet patches.
---
 
## Professional experience
 
- **Truely Travel eSIM** — Mobile Team Lead / Software Engineer. Led the mobile team through a full Flutter rebuild on Clean Architecture, wrote native Kotlin modules for in-app eSIM activation, and built the Fastlane + Codemagic pipeline that cut the release cycle 40%. Owned the mobile roadmap, hiring and incident response. Downloads grew from about 4,500 to 150,000+ while I led mobile.
- **Potential Inc.** — Senior Software Engineer. Led Dexulin, a clinical Android app streaming data from BLE-connected InBody medical devices and Google Fit with defensive reconnection, plus on-device movement detection with ML Kit and MediaPipe. Shipped 5+ Android and Flutter apps across healthcare, industrial IoT and social.
- **QuirkyBuddy Inc.** — Senior Software Engineer (Contract). Mobile architecture consulting against a GraphQL API.
- **Dhrubok Infotech Services** — Software Engineer / Mobile Team Lead. Led a Flutter banking app from empty repo to release, delivered 8+ client projects as a Certified Scrum Master, and set the team's code review and architecture standards.
- **Miaki Media** — Android Developer. Built telecom value-added-service apps with carrier billing, migrated Java code to Kotlin and cut the crash rate 30%.
- **Binary Ventures** — Junior Android Developer. Built Android ride-sharing features including real-time tracking and trip management.
---
 
## Selected apps in the stores
 
Some of the applications I've built or contributed to across my career:
 
- [TaqLens](https://play.google.com/store/apps/details?id=app.taqlens) — Camera translation and language learning.
- [Savecount](https://play.google.com/store/apps/details?id=com.taqi.savecount) — Renewal and expiry tracking with on-device document scanning.
- [Vexylt](https://play.google.com/store/apps/details?id=com.taqi.vexylt) — Link-in-bio product.
- [Truely](https://apps.apple.com/us/app/truely-travel-esim-data-plan/id6480101996) — Travel eSIM application.
- [TOMO](https://apps.apple.com/us/app/tomo-%E5%8F%8B/id6737231798) — Community social app.
- [NYPD Columbia Association](https://apps.apple.com/us/app/nypd-columbia-association/id1588621313) — Civic application.
- [rePrecinct](https://apps.apple.com/us/app/reprecinct/id6444239603) — Real estate application.
- [Poshora](https://apps.apple.com/us/app/poshora-app/id6642673369) — Commerce application.
- [Payway Salary](https://apps.apple.com/us/app/payway-salary/id6642660765) — Earned-wage access application for salaried workers in Panama.
---
 
## Technical stack
 
**AI in mobile apps:** On-device ML (ML Kit, Apple Vision, MediaPipe) · On-device translation · Google Gemini · Structured outputs · Rate limiting & consent design
 
**Backend:** Python · FastAPI · PostgreSQL · REST APIs · GraphQL · Firebase · Authentication
 
**Mobile:** Kotlin · Android · Jetpack Compose · Coroutines & Flow · Hilt · Room · WorkManager · Kotlin Multiplatform · SQLDelight · Ktor · Flutter · Dart · Bloc · SwiftUI · Platform Channels
 
**Web:** React · Vite · JavaScript · TypeScript
 
**Infrastructure & delivery:** Docker · Google Cloud Run · Fastlane · Codemagic · GitHub Actions · GitLab CI · Gradle
 
**Architecture & quality:** Clean Architecture · MVVM · Offline-first systems · Modularization · Unit testing · Integration testing · UI testing
 
**Devices & payments:** BLE · Google Fit · eSIM activation · Stripe · Google Play Billing · RevenueCat · Carrier billing
 
**Engineering leadership:** Team lead · Hiring & interviewing · Mentoring · Roadmap & estimates · Incident response · Certified Scrum Master
 
---
 
## Open source: one offline-first app, three implementations
 
The same offline-first application — create records without connectivity and sync when the network returns — implemented across three technology stacks.
 
| Repository | Stack |
|---|---|
| [KmpUserList](https://github.com/t-t-tanzil/KmpUserList) | Kotlin Multiplatform · SQLDelight · Ktor Client · Koin · StateFlow · Retry and connectivity handling |
| [Android_MVVM_BoilerPlate-1.0](https://github.com/t-t-tanzil/Android_MVVM_BoilerPlate-1.0) | Kotlin · Jetpack Compose · MVVM · Clean Architecture · Hilt · Room · Retrofit · WorkManager |
| [flutter_clean_arch_boilerplate_1.0](https://github.com/t-t-tanzil/flutter_clean_arch_boilerplate_1.0) | Flutter · Dart · Clean Architecture · Offline persistence and sync |
 
---
 
## Work with me
 
Open to **senior and lead mobile AI roles** and **mobile-first product engineering**, where the app, its backend and its AI features come together. Available full-time: remote, contract or with relocation.
 
Based in Dhaka, Bangladesh (UTC+6).
 
[Portfolio](https://www.taqitahmid.dev/) · [Consulting](https://www.taqitahmid.dev/consulting) · [LinkedIn](https://www.linkedin.com/in/t-t-tanzil/) · [Email](mailto:t.tanzil92@gmail.com)
 
