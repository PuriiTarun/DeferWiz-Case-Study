<div align="center">

<img src="assets/hero.svg" alt="DeferWiz" width="100%">

### One place to request, manage, and schedule deferred exams.

**Kotlin** &nbsp;·&nbsp; **Jetpack Compose** &nbsp;·&nbsp; **Supabase** &nbsp;·&nbsp; **PostgreSQL**

[Explore the app](#inside-deferwiz) &nbsp;·&nbsp; [My contributions](#what-i-worked-on) &nbsp;·&nbsp; [Architecture](docs/ARCHITECTURE.md)

</div>

---

## A better way to handle exam deferrals

At university, requesting a deferred exam can involve forms, emails, and several people trying to coordinate a new date. For our software engineering project, we wanted to put the process in one Android app instead.

We built **DeferWiz** for students, faculty, and administrators. Students can submit a request and track its progress. Faculty can review requests and manage availability. Administrators can organize sessions and see activity across the app.

**Our four-person team placed second out of 32 teams** in the 2026 project competition at MacEwan University.

<p align="center">
  <img src="assets/product-overview.webp" alt="Original DeferWiz welcome, faculty and accessibility screens" width="100%">
</p>

## Inside DeferWiz

### 01 / Getting into the app

Registration and sign-in aren't just a single screen. We worked through email verification, password recovery, and TOTP two-factor authentication, with the interface responding to each step.

<p align="center">
  <img src="assets/workflow-details.webp" alt="Original registration and faculty availability screens" width="100%">
</p>

### 02 / From request to scheduling

Students enter the exam information and explain why they need a deferral. On the staff side, faculty can manage their availability and administrators can review activity and organize exam sessions.

<p align="center">
  <img src="assets/student-admin-workflows.webp" alt="Original student deferral form and administrator analytics screens" width="100%">
</p>

### 03 / Different people, different screens

<p align="center">
  <img src="assets/role-overview.svg" alt="Three roles in DeferWiz: students submit and track requests, faculty review and set availability, and administrators organize sessions" width="100%">
</p>

## What I worked on

I spent a lot of time building and connecting the Android screens, especially the account and authentication flows. My work covered navigation, accessibility settings, TOTP two-factor authentication, and connecting parts of the interface to Supabase. I also worked on testing and debugging as the project came together.

DeferWiz was a team project. Messaging, dashboards, and NFC-based attendance involved work from multiple members, so I don't present those as features I built alone.

[More about my contributions](docs/CONTRIBUTIONS.md)

## Behind the screens

The Android app uses **Jetpack Compose** for the interface and **ViewModels, coroutines, and StateFlow** for screen state and asynchronous operations. **Supabase Auth** handles accounts, while **PostgreSQL** stores application data. The team also implemented **NFC** for exam attendance.

Rather than a large implementation diagram, the [architecture page](docs/ARCHITECTURE.md) shows where the UI, app logic, authentication, and data services connect.

---

**Team:** Tarun Puri, Mujtaba Nadeem, Ralph Francisco, Micah Brink  
**Project:** MacEwan University, January to April 2026  
**Repository:** Portfolio case study, not a distribution of the original code or APK

[Team credits and publication notes](ATTRIBUTION.md)
