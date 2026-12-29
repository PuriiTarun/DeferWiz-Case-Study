<img src="assets/hero.svg" alt="DeferWiz" width="100%">

*MacEwan University · Software engineering project · January to April 2026*

# DeferWiz: Exam deferrals

Our team of four developed DeferWiz to explore how universities could manage deferred exams through an Android application. We finished second out of 32 teams in the project competition.

## Project context

An exam deferral involves more than submitting a form. A student needs to explain the request, faculty need to review it and provide availability, and someone needs to coordinate the exam session. We designed DeferWiz around those responsibilities.

<img src="assets/product-overview.webp" alt="Original DeferWiz welcome, faculty and accessibility screens" width="100%">

## Designing the application

The student and staff interfaces serve different purposes. A student needs to know what information to submit and what happens next. Faculty and administrators need to see requests alongside the information required to schedule an exam.

<img src="assets/student-admin-workflows.webp" alt="Student deferral request form and administrator analytics" width="100%">

*The student request form and administrator analytics screen from our original app.*

The application also includes a proctor role for exam attendance.

<img src="assets/role-overview.svg" alt="Student, faculty and administrator responsibilities" width="100%">

## Developing the Android app

My work focused on the interface and the connection between the Android application and Supabase. Authentication was a substantial part of that work.

**Account verification and two-factor authentication.** I worked on registration, email verification and TOTP using Google Authenticator. The account screens needed to handle verification and recovery as well as ordinary sign-in.

**Navigation and accessibility.** I built and connected screens in Jetpack Compose, including settings and accessibility controls. I also worked on the state changes that determine what users see as they move through the app.

**Data integration.** I connected parts of the interface to Supabase and PostgreSQL-backed data, and tested and debugged the application during integration.

<img src="assets/workflow-details.webp" alt="Registration and faculty availability screens" width="100%">

*Registration and faculty availability illustrate two different workflows within the same application.*

## Technical implementation

We used Kotlin and Jetpack Compose for Android, Supabase Auth for accounts, and PostgreSQL for application data. ViewModels, repositories, coroutines and StateFlow connect the interface to the underlying services. NFC was also used for exam-session login.

The [architecture notes](docs/ARCHITECTURE.md) explain the sign-in flow and the relationship between these components. My [contribution notes](docs/CONTRIBUTIONS.md) cover my individual work in more detail.

## Project outcome

By April 2026, our team had developed an Android application covering student requests, faculty scheduling, administration and exam attendance. The project placed second among 32 teams.

DeferWiz gave me practical experience connecting mobile interfaces to authentication and database services within a larger team application.

**Team:** Tarun Puri, Mujtaba Nadeem, Ralph Francisco and Micah Brink.

[Project credits](ATTRIBUTION.md) · This repository documents the project; the original source code and APK are not included.
