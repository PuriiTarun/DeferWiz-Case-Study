<p align="center">
  <img src="assets/deferwiz-logo.png" alt="DeferWiz logo" width="280">
</p>

# DeferWiz

*MacEwan University | Software engineering project | January to April 2026*

## About

DeferWiz is an Android application for managing university exam deferrals, from the initial student request to attendance at the rescheduled exam. It connects students, faculty, administrators and proctors within one application.

An exam deferral requires more than a request form. Faculty must review the request, availability and exam rooms need to be coordinated, and students need to receive scheduling information. We developed DeferWiz around these responsibilities, with separate interfaces for each role.

Our four-person team placed **second out of 32 teams** and received IEEE recognition.

## Application overview

<img src="assets/product-overview.webp" alt="Original welcome, faculty and accessibility screens" width="100%">

| Role | Responsibilities |
| --- | --- |
| Student | Submit and track requests, communicate with faculty and access exam information. |
| Faculty | Review requests, approve and assign exams, upload exams and manage availability. |
| Administrator | Manage users, rooms and exam sessions, and review analytics. |
| Proctor | Support exam attendance and scheduling availability. |

<img src="assets/student-admin-workflows.webp" alt="Student request form and administrator analytics" width="100%">

## System architecture

<img src="assets/architecture.svg" alt="Compose screens, ViewModels, repositories, Supabase Auth and PostgreSQL" width="100%">

DeferWiz uses a native Android interface written in Kotlin. Compose screens interact with ViewModels and repository classes, separating interface state from backend operations. Supabase provides authentication, database access, storage and real-time services.

The diagram is a high-level overview rather than a complete map of the source code.

## Technical implementation

<details>
<summary><strong>Authentication and account security</strong></summary>

Registration includes email verification, and password recovery has separate email, OTP and password screens. Supabase Auth manages authentication.

The two-factor authentication repository handles TOTP enrollment, enrollment verification, sign-in challenges and disabling a factor. Google Authenticator generates verification codes. The app tracks pending sign-in challenges so the interface can respond to unfinished verification steps.

</details>

<details>
<summary><strong>Android application architecture</strong></summary>

Jetpack Compose and Navigation Compose provide the interface and navigation. ViewModels manage screen state, coroutines support asynchronous operations, and StateFlow exposes observable state to the interface. Repository classes handle authentication, requests, messaging and other application data. Hilt is included for dependency injection.

</details>

<details>
<summary><strong>Database and backend integration</strong></summary>

The application uses Supabase's Kotlin client, including Auth, PostgREST, Storage and Realtime modules. PostgreSQL is the underlying relational database. Repository classes provide operations for courses, deferral requests, exam enrollment, rooms and sessions. The Android build includes Ktor with OkHttp for networking.

</details>

<details>
<summary><strong>Exam deferral and scheduling</strong></summary>

Students submit exam information and a reason for their request. Faculty can review requests, approve and assign exams, upload exam material and manage availability. Administrative screens cover rooms, sessions and user management.

<img src="assets/workflow-details.webp" alt="Registration and faculty availability screens" width="100%">

</details>

<details>
<summary><strong>NFC exam attendance</strong></summary>

The application includes a student ID host card emulation service and an NFC attendance reader. The reader uses Android's NFC adapter and IsoDep communication to interact with a compatible device during attendance. This is separate from ordinary account sign-in.

</details>

<details>
<summary><strong>Messaging and notifications</strong></summary>

Request messaging is organized around conversations associated with deferral requests. The messaging repository supports loading conversations, sending messages and tracking read state. The application also includes administrative direct messaging and notification repositories. Supabase Realtime is included in the application dependencies.

</details>

<details>
<summary><strong>Accessibility and appearance</strong></summary>

The settings repository uses Android DataStore to persist preferences and exposes them through StateFlow. Settings include theme selection, color vision modes, font scaling, high-contrast text and reduced motion.

</details>

## My contributions

I developed a substantial portion of the Android application, particularly the interface and account flows. My work included email verification, TOTP two-factor authentication, navigation, accessibility settings, database and API integration, and testing and debugging.

I also contributed to NFC exam-session login. Messaging, dashboards and attendance were shared team features.

[Individual contribution notes](docs/CONTRIBUTIONS.md)

## Testing and validation

During development, I tested and debugged application workflows and backend integration. The original project includes unit and instrumentation test scaffolding, with JUnit, Espresso and Compose testing dependencies.

The original application has not been rebuilt or tested for this portfolio revision, so no automated test results or coverage figures are reported here.

## Tech stack

| Area | Technologies |
| --- | --- |
| Android | Kotlin, Jetpack Compose, Material 3, Navigation Compose |
| Application state | ViewModels, coroutines, StateFlow |
| Dependency injection | Hilt |
| Backend | Supabase Auth, PostgREST, Storage, Realtime, PostgreSQL |
| Networking | Ktor, OkHttp |
| Preferences | Android DataStore |
| Device integration | Android NFC, host card emulation |
| Testing dependencies | JUnit, Espresso, Compose UI testing |

## Project outcome

The team completed the application as a university software engineering project and placed second among 32 teams. The project gave me practical experience developing a native Android interface, integrating authentication and database services, and working on features that span several user roles.

## References

- [Jetpack Compose](https://developer.android.com/compose)
- [Android ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel)
- [Kotlin coroutines](https://kotlinlang.org/docs/coroutines-overview.html)
- [Supabase documentation](https://supabase.com/docs)
- [Android NFC](https://developer.android.com/develop/connectivity/nfc)
- [Technical architecture notes](docs/ARCHITECTURE.md)

## Team

Tarun Puri, Mujtaba Nadeem, Ralph Francisco and Micah Brink.

[Project credits](ATTRIBUTION.md). This repository is a portfolio case study; the original source code, APK and backend configuration are not included.
