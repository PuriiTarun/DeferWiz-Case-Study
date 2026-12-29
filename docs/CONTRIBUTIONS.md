<img src="../assets/deferwiz-logo.png" alt="DeferWiz" width="96" align="right">

# My engineering contributions

**Tarun Puri | Android application development, security and backend integration**

[DeferWiz](../README.md)

I developed a substantial portion of DeferWiz during our four-person software engineering project at MacEwan University. My responsibilities extended across the application, from building screens and connecting backend services to supporting exam workflows and testing the integrated product.

<img src="../assets/contribution-map.svg" alt="Eight areas of individual engineering work" width="100%">

## Android development and application architecture

I developed screens and reusable interface components using Kotlin and Jetpack Compose, and worked on navigation, ViewModels, repositories and application state management.

The application has different interfaces for four user roles. Connecting these screens to shared data involves more than layout: the interface must reflect the state of account operations, requests and scheduling actions.

<img src="../assets/data-flow.svg" alt="Application data flow through Compose, ViewModels, repositories and Supabase" width="100%">

The application's architecture uses StateFlow and coroutines to expose observable state and support asynchronous operations. [System architecture](ARCHITECTURE.md) explains how these components fit together.

## Account security and session management

<img src="../assets/workflow-details.webp" alt="Original registration and faculty availability screens" width="100%">

I worked on registration, sign-in, email verification, password recovery, TOTP two-factor authentication and session management with Supabase Auth.

<img src="../assets/account-flow.svg" alt="Registration and conditional two-factor authentication flows" width="100%">

The application supports TOTP enrollment, verification, sign-in challenges and disabling a factor. Google Authenticator generates the verification codes. Pending challenges allow the interface to respond to incomplete verification, rather than treating a successful password check as the end of sign-in.

Password recovery uses separate email, OTP and new-password screens. My work connected account interfaces with the authentication operations and verification states they require.

## Database and API integration

I contributed to database design, queries and API integration using Supabase and PostgreSQL. My work involved connecting application screens and data operations so that the interface could use backend data rather than relying only on local screen state.

The application uses Supabase Auth, PostgREST, Storage and Realtime modules. Repository classes support operations involving courses, requests, exam enrollment, rooms, sessions and messaging. These are application-wide capabilities, not a claim that I independently implemented every repository.

## Role-specific exam workflows

<img src="../assets/exam-journey.svg" alt="Exam deferral lifecycle across four user roles" width="100%">

I contributed to functionality across student, faculty, administrator and proctor workflows. The shared application connects the responsibilities below:

- **Student:** submit and track deferral requests, communicate with faculty and access exam information.
- **Faculty:** review requests, approve and assign exams, upload exam material and manage availability.
- **Administrator:** manage users, rooms and exam sessions, and view analytics.
- **Proctor:** support exam attendance and scheduling availability.

<img src="../assets/student-admin-workflows.webp" alt="Student request form and administrator analytics" width="100%">

These workflows show the scope of the team application. My contributions crossed the four roles, but individual ownership of each screen and operation is not established here.

## NFC exam-session login and attendance

<img src="../assets/nfc-flow.svg" alt="NFC communication between a student device and attendance reader" width="100%">

I contributed to NFC exam-session login and attendance functionality. This part of the application uses Android device capabilities rather than the ordinary account sign-in process.

The implementation includes a student ID host card emulation service and an NFC attendance reader using Android's NFC adapter and IsoDep communication. Attendance was a shared team feature.

## Accessibility and user preferences

<img src="../assets/product-overview.webp" alt="Original welcome, faculty and accessibility screens" width="100%">

I worked on accessibility controls, appearance settings and user preferences alongside the Android interface. The application includes theme selection, color vision modes, font scaling, high-contrast text and reduced motion.

The settings repository uses Android DataStore to persist preferences and StateFlow to expose them to the interface.

## Testing, integration and project delivery

My responsibilities also included testing, debugging, integrating application components, project planning and documentation. I worked on application workflows and backend integration as the product came together.

The original project includes JUnit, Espresso and Compose testing dependencies and test scaffolding. This portfolio revision does not report new test execution, coverage or performance measurements.

<img src="../assets/project-result.svg" alt="Second place out of 32 teams, IEEE recognition and four-person team" width="100%">

Our team placed second in the April 2026 Software Engineering Competition (Android Applications Development). I received a second-place certificate signed by the chair of the IEEE Northern Canada Section Computer Society & Communications Society Joint Chapter. We reported 32 participating teams; the certificate itself does not state a team count. The result belongs to the entire team. The screenshots illustrate our shared application, not sole authorship of every feature.

[Implementation walkthrough](IMPLEMENTATION.md) · [Project credits](../ATTRIBUTION.md)
