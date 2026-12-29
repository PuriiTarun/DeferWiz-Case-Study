<img src="assets/hero.svg" alt="DeferWiz" width="100%">

*MacEwan University · Software engineering project · January to April 2026*

# DeferWiz

DeferWiz is an Android application for managing university exam deferrals, from the initial student request to attendance at the rescheduled exam. It connects students, faculty, administrators and proctors through a single application, with separate interfaces for each role.

We developed DeferWiz as a four-person software engineering project at MacEwan University. Our team placed **second out of 32 teams** and received IEEE recognition.

## Project context

An exam deferral involves more than submitting a form. A student needs to explain the request, faculty need to review it and provide availability, and someone needs to coordinate the exam session. We designed DeferWiz around those responsibilities.

<img src="assets/product-overview.webp" alt="Original DeferWiz welcome, faculty and accessibility screens" width="100%">

## How an exam deferral works

**Students** submit requests with their course, exam details and reason for deferral. They can track request statuses and communicate with faculty.

**Faculty** review requests, manage availability and coordinate deferred examinations.

**Administrators** oversee requests, manage exam rooms and sessions, and monitor activity through administrative analytics.

**Proctors** manage exam attendance, supported by NFC-based exam-session login.

<img src="assets/student-admin-workflows.webp" alt="Student deferral request form and administrator analytics" width="100%">

*Student request form and administrator analytics from the original application.*

## Account security and accessibility

DeferWiz uses Supabase Auth for authentication and sessions. Users can verify their email, recover their password and enable time-based one-time password (TOTP) authentication using Google Authenticator.

The app also includes real-time messaging, role-specific navigation, appearance settings and accessibility controls.

## Developing the Android app

My work focused on the interface and the connection between the Android application and Supabase. Authentication was a substantial part of that work.

**Account verification and two-factor authentication.** I worked on registration, email verification and TOTP using Google Authenticator. The account screens needed to handle verification and recovery as well as ordinary sign-in.

**Navigation and accessibility.** I built and connected screens in Jetpack Compose, including settings and accessibility controls. I also worked on the state changes that determine what users see as they move through the app.

**Data integration.** I connected parts of the interface to Supabase and PostgreSQL-backed data, and tested and debugged the application during integration.

<img src="assets/workflow-details.webp" alt="Registration and faculty availability screens" width="100%">

*Registration and faculty availability illustrate two different workflows within the same application.*

## Technical implementation

We used Kotlin and Jetpack Compose for Android, Supabase Auth for accounts, and PostgreSQL for application data. ViewModels, repositories, coroutines and StateFlow connect the interface to the underlying services. NFC was also used for exam-session login.

<img src="assets/architecture.svg" alt="Android application architecture and Supabase services" width="100%">

The [architecture notes](docs/ARCHITECTURE.md) explain the sign-in flow and the relationship between these components. My [contribution notes](docs/CONTRIBUTIONS.md) cover my individual work in more detail.

## Project outcome

By April 2026, our team had developed an Android application covering student requests, faculty scheduling, administration and exam attendance.

DeferWiz gave me practical experience connecting mobile interfaces to authentication and database services within a larger team application.

**Team:** Tarun Puri, Mujtaba Nadeem, Ralph Francisco and Micah Brink.

[Project credits](ATTRIBUTION.md) · This repository documents the project; the original source code and APK are not included.
