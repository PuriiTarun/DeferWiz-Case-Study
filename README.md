<img src="assets/deferwiz-logo.png" alt="DeferWiz" width="96" align="right">

# DeferWiz

**University exam deferrals, from request to attendance.**

Native Android application developed at MacEwan University, January to April 2026.

<img src="assets/product-overview.webp" alt="DeferWiz welcome, faculty and accessibility screens" width="100%">

DeferWiz connects students, faculty, administrators and proctors in one application. Instead of treating exam deferral as a form submission, we built around the entire process: reviewing a request, coordinating a new exam session, communicating with the student and recording attendance.

<img src="assets/project-result.svg" alt="Second place out of 32 teams; four-person team; IEEE recognition" width="100%">

## From request to exam day

<img src="assets/exam-journey.svg" alt="Student submits a request, faculty reviews it, administrators coordinate the session, proctors manage attendance" width="100%">

<img src="assets/student-admin-workflows.webp" alt="Original student request form and administrator analytics" width="100%">

Students can track requests and communicate with faculty through request-specific conversations. Faculty can approve requests, assign exams, upload exam material and manage availability. Administrators manage rooms, sessions and users, with analytics to monitor exam activity. Proctors support attendance at the scheduled session.

## Engineering the application

<img src="assets/architecture.svg" alt="Android interface, application logic and Supabase backend" width="100%">

The app uses Kotlin and Jetpack Compose, with ViewModels, StateFlow and coroutines for interface state and asynchronous operations. Repositories connect the Android application to Supabase Auth, PostgreSQL and other backend services.

<img src="assets/workflow-details.webp" alt="Registration and faculty availability screens from the original application" width="100%">

### Account verification

<img src="assets/account-flow.svg" alt="Email verification during registration; password sign-in followed by TOTP challenge when enabled" width="100%">

Supabase Auth handles account authentication. The two-factor authentication repository supports TOTP enrollment, verification, sign-in challenges and disabling a factor. Google Authenticator generates the codes. Separate recovery screens handle forgotten passwords.

### Beyond the request form

**NFC attendance.** A student ID host card emulation service and an NFC reader using IsoDep support attendance at exam sessions.

**Messaging.** Request-specific conversations support sending messages and tracking read state. Administrative direct messaging and notifications are also included.

**Accessibility.** Android DataStore persists preferences for theme, color vision modes, font scaling, high-contrast text and reduced motion.

[Explore the implementation, technology stack and testing notes](docs/IMPLEMENTATION.md) · [Architecture notes](docs/ARCHITECTURE.md)

## My role

I developed a substantial portion of the Android application, working on the interface, account security and backend integration. My work included email verification, TOTP authentication, navigation, accessibility, database and API integration, NFC exam-session login, and testing and debugging.

[Individual contributions](docs/CONTRIBUTIONS.md)

---

Developed by Tarun Puri, Mujtaba Nadeem, Ralph Francisco and Micah Brink.

[Project credits](ATTRIBUTION.md) · Portfolio case study; original source code and APK are not included.
