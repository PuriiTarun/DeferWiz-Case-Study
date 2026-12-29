<p align="center">
  <img src="assets/hero.svg" alt="DeferWiz" width="100%">
</p>

<p align="center">
  <strong>Exam deferrals, from request to scheduling, in one Android app.</strong>
</p>

<p align="center">
  Kotlin | Jetpack Compose | Supabase | PostgreSQL
</p>

## About DeferWiz

DeferWiz was our software engineering project at MacEwan University in early 2026. We wanted to make the exam deferral process easier to manage without relying on a chain of emails and forms.

Students can submit a request and check its progress. Faculty can review requests and set their availability. Administrators can manage exam sessions and see what's happening across the app.

Our four-person team placed **second out of 32 teams** in the project competition.

## The app

<p align="center">
  <img src="assets/product-overview.webp" alt="Welcome screen, faculty tools, and accessibility settings in DeferWiz" width="100%">
</p>

**Accounts and scheduling**

The app includes registration, account verification, password recovery, and two-factor authentication. Faculty can also set their availability for deferred exams.

<p align="center">
  <img src="assets/workflow-details.webp" alt="Registration and faculty scheduling screens" width="100%">
</p>

**Student requests and administration**

Students can enter their course and exam details and explain their request. Administrators have tools for reviewing activity and organizing sessions.

<p align="center">
  <img src="assets/student-admin-workflows.webp" alt="Student request form and administrator analytics" width="100%">
</p>

## What I built

I worked on much of the Android interface, particularly the account and authentication flows, navigation, settings, and accessibility features. I also connected screens to Supabase and helped test and debug the app.

Other features, including messaging, dashboards, and NFC attendance, were developed across the team.

You can read more about my involvement in [my contributions](docs/CONTRIBUTIONS.md).

## Technology

| Area | Used |
| --- | --- |
| Android | Kotlin, Jetpack Compose |
| Authentication | Supabase Auth, email verification, TOTP |
| Database | PostgreSQL |
| App state | ViewModels, coroutines, StateFlow |
| Exam attendance | NFC |

[How the app works](docs/ARCHITECTURE.md) | [Team credits](ATTRIBUTION.md)

---

<sub>Developed at MacEwan University, January to April 2026, by Tarun Puri, Mujtaba Nadeem, Ralph Francisco, and Micah Brink. This case study contains screenshots and project documentation, not the original source code or APK.</sub>
