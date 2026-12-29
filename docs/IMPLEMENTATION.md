# Implementation reference

[Return to the case study](../README.md)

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

<img src="../assets/workflow-details.webp" alt="Registration and faculty availability screens" width="100%">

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

## References

- [Jetpack Compose](https://developer.android.com/compose)
- [Android ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel)
- [Kotlin coroutines](https://kotlinlang.org/docs/coroutines-overview.html)
- [Supabase documentation](https://supabase.com/docs)
- [Android NFC](https://developer.android.com/develop/connectivity/nfc)
- [Technical architecture notes](ARCHITECTURE.md)

