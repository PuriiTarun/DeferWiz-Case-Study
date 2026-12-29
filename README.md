<div align="center">
  <img src="assets/hero.svg" alt="DeferWiz, Android exam deferral platform" width="100%" />
  <p><strong>A native Android app built to make exam deferral requests easier to manage.</strong></p>
  <p>MacEwan University · January to April 2026 · Four-person team project</p>
  <p>
    <a href="#the-project">The project</a> ·
    <a href="#inside-the-app">Inside the app</a> ·
    <a href="#what-i-worked-on">My contributions</a> ·
    <a href="#technical-design">Technical design</a>
  </p>
</div>

---

## The project

Exam deferrals involve more than submitting a form. Students need to make requests and understand what happens next, while faculty and administrators need tools to review requests, communicate and coordinate deferred exam sessions.

Our team built **DeferWiz**, a Kotlin and Jetpack Compose Android application bringing these workflows into a shared experience, with role-specific interfaces backed by Supabase.

**My role:** I contributed extensively to authentication, account flows, UI implementation, accessibility and integration between screens and application data. DeferWiz was developed with **Mujtaba Nadeem, Ralph Francisco and Micah Brink**; shared features and the team's competition result are not individual achievements.

**Team recognition:** Second place among 32 teams in a MacEwan software engineering competition (user-reported; precise award citation pending verification).

## Inside the app

<p align="center"><img src="assets/product-overview.webp" width="100%" alt="Three authentic DeferWiz Android screens: welcome, faculty quick actions and accessibility settings" /></p>

<p align="center"><sub>Original app screenshots, presented in a consistent frame. No interface elements have been invented.</sub></p>

| Account experience | Faculty workflows | Accessibility |
| :--- | :--- | :--- |
| Registration, sign-in, verification, recovery and two-factor authentication. | Faculty-specific navigation, scheduling availability and request-related tools. | Appearance settings and accessibility controls for different reading needs. |

### From account creation to scheduling

<p align="center"><img src="assets/workflow-details.webp" width="100%" alt="Two authentic DeferWiz screens: registration form and faculty availability selection" /></p>

### Student requests and administration

<p align="center"><img src="assets/student-admin-workflows.webp" width="100%" alt="Authentic DeferWiz student request form and administrator dashboard with personal identifiers covered" /></p>

<sub>These screens are from the original team application. Identifying information has been covered in an opaque, flattened export. Dashboard values are example project data, not verified university operational metrics.</sub>

Students can prepare deferral requests with course and exam information. The administrator interface provides review and coordination tools. These screenshots illustrate the interface, not a successful request, a completed review, or backend authorization guarantees.

Messaging, NFC-based attendance features, and other role-specific tools are described in the documentation but are not shown using unreviewed or sensitive screenshots.

## What I worked on

I focused heavily on the account experience and worked across much of the interface.

- **Authentication and account flows:** Registration, email and Google sign-in, email verification, password recovery and TOTP two-factor authentication.
- **Android UI:** Jetpack Compose layouts, navigation, screen states and settings.
- **Accessibility:** Theme and reading-related controls across the app experience.
- **Integration and troubleshooting:** Connecting screen behavior to authentication and application data, testing flows and resolving issues.

The team also developed NFC-related exam attendance functionality and role-specific administration. My exact ownership of shared modules and their security boundaries should be verified against the original project before making more detailed individual claims.

## Technical design

| Layer | Technology / responsibility |
| --- | --- |
| Android UI | Kotlin, Jetpack Compose |
| Navigation and state | Navigation, view models, coroutines and StateFlow |
| Authentication | Supabase Auth, email/Google sign-in, OTP and TOTP flows |
| Data | Supabase-backed PostgreSQL |
| Device capability | Android NFC components for exam attendance |

```mermaid
flowchart LR
    A["Compose screens"] --> B["View models and app state"]
    B --> C["Authentication flow"]
    B --> D["Role-specific workflows"]
    C --> E["Supabase Auth"]
    D --> F["Repositories"]
    F --> G["Supabase / PostgreSQL"]
    D --> H["NFC components"]
```

*Simplified component overview, not an independently verified security or permission diagram.*

### Engineering considerations

**Keeping account state consistent.** Authentication screens must reflect the actual verification and session state, including failed or interrupted account setup.

**Supporting multiple user roles.** The app has student, faculty, proctor and administrator experiences. Different screens do not, by themselves, prove backend authorization, so we avoid presenting UI visibility as a security guarantee.

**Making complex workflows usable.** We worked on navigation, form behavior, settings and accessibility across a large application rather than treating each screen as an isolated mockup.

## About this repository

This is a **portfolio case study**, not the original application repository or a downloadable build. It does not contain the source code, APK, backend credentials or student records.

The team produced the application as university coursework. [Architecture notes](docs/ARCHITECTURE.md) · [Contribution boundaries](docs/CONTRIBUTIONS.md) · [Team attribution](ATTRIBUTION.md).

> **Private review draft:** Team and course publication permission, precise award wording, licensing and selected technical claims still require verification. Do not make this repository public without completing the [release review](docs/RELEASE_REVIEW.md).
