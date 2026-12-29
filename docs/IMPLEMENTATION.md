<img src="../assets/deferwiz-logo.png" alt="DeferWiz" width="96" align="right">

# Implementation walkthrough

**Following the application from account creation to exam attendance.**

[DeferWiz](../README.md)

<img src="../assets/workflow-details.webp" alt="Original registration and faculty availability screens" width="100%">

## Creating and securing an account

Registration includes email verification. Password recovery has separate email, OTP and password screens. The TOTP repository supports enrollment, verification, sign-in challenges and disabling a factor. Google Authenticator generates the verification codes, and pending challenges allow the interface to respond to unfinished verification.

<img src="../assets/account-flow.svg" alt="Email verification and conditional TOTP challenge" width="100%">

## Coordinating a deferred exam

<img src="../assets/exam-journey.svg" alt="Student, faculty, administrator and proctor responsibilities" width="100%">

<img src="../assets/student-admin-workflows.webp" alt="Student request form and administrator analytics" width="100%">

Students enter exam information and a reason for their request. Faculty review requests, approve and assign exams, upload exam material and manage availability. Administrators coordinate rooms, sessions and users.

Request-specific conversations support loading conversations, sending messages and tracking read state. Administrative direct messaging and notification repositories are also included. Supabase Realtime is part of the application dependencies.

## Attendance at the session

<img src="../assets/nfc-flow.svg" alt="Student host card emulation communicates with an NFC attendance reader using IsoDep" width="100%">

The application includes a student ID host card emulation service and an NFC attendance reader. The reader uses Android's NFC adapter and IsoDep to communicate with a compatible device. This is a separate workflow from account authentication.

## Making the interface usable

<img src="../assets/product-overview.webp" alt="Original welcome, faculty and accessibility screens" width="100%">

DataStore persists appearance and accessibility preferences, exposed through StateFlow. The settings include theme selection, color vision modes, font scaling, high-contrast text and reduced motion.

## Development and validation

During development, I tested and debugged application workflows and backend integration. The original project includes unit and instrumentation test scaffolding. The application has not been rebuilt or tested for this portfolio revision, so no test results or coverage figures are reported.

<details>
<summary><strong>Technology reference</strong></summary>

- Android: Kotlin, Jetpack Compose, Material 3, Navigation Compose
- State and dependency injection: ViewModels, coroutines, StateFlow, Hilt
- Backend: Supabase Auth, PostgREST, Storage, Realtime, PostgreSQL
- Networking: Ktor, OkHttp
- Local preferences: Android DataStore
- Device integration: Android NFC, host card emulation
- Testing dependencies: JUnit, Espresso, Compose UI testing

</details>

<details>
<summary><strong>Technical references</strong></summary>

- [Jetpack Compose](https://developer.android.com/compose)
- [Android ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel)
- [Kotlin coroutines](https://kotlinlang.org/docs/coroutines-overview.html)
- [Supabase documentation](https://supabase.com/docs)
- [Android NFC](https://developer.android.com/develop/connectivity/nfc)

</details>

[System architecture](ARCHITECTURE.md) · [Next: My contributions](CONTRIBUTIONS.md)
