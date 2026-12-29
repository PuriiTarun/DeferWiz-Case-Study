<p align="center">
  <img src="assets/hero.svg" alt="DeferWiz" width="100%">
</p>

<p align="center">
  <strong>An Android app for managing deferred exams.</strong>
</p>

<p align="center">
  Kotlin · Jetpack Compose · Supabase · PostgreSQL
</p>

## The project

DeferWiz started with a problem we knew from university: arranging a deferred exam can mean going back and forth between forms, emails, and different people.

We built an Android app to bring those steps together. Students can submit a request and check its progress. Faculty can manage requests and availability, while administrators can organize exam sessions.

We developed DeferWiz as a four-person software engineering project at MacEwan University in early 2026. Our team placed second out of 32 teams in the project competition.

## Inside the app

<p align="center">
  <img src="assets/product-overview.webp" alt="DeferWiz welcome screen, faculty tools, and accessibility settings" width="100%">
</p>

### Accounts and scheduling

I worked on registration, sign-in, account verification, password recovery, and two-factor authentication. I also worked across the app's navigation and settings. Faculty can set availability for exam sessions.

<p align="center">
  <img src="assets/workflow-details.webp" alt="Registration and faculty availability screens" width="100%">
</p>

### Student requests and administration

Students can enter the exam details and explain why they need a deferral. The administrator view includes an overview of requests and exam activity.

<p align="center">
  <img src="assets/student-admin-workflows.webp" alt="Student deferral request form and administrator analytics screen" width="100%">
</p>

## My work

I spent a large part of the project building the Android interface and connecting it to the app's authentication and data services.

My work included account flows, TOTP two-factor authentication, screen navigation, accessibility settings, Supabase integration, and testing and debugging. Other parts of the app, including messaging, dashboards, and NFC attendance, were developed across the team.

I've described my work in more detail in [Contributions](docs/CONTRIBUTIONS.md).

## Under the hood

- **Android:** Kotlin, Jetpack Compose
- **Accounts:** Supabase Auth, email verification, TOTP
- **Data:** Supabase and PostgreSQL
- **App logic:** ViewModels, coroutines, StateFlow
- **Attendance:** NFC integration

Read the [architecture notes](docs/ARCHITECTURE.md) for how the main parts connect.

---

DeferWiz was developed by **Tarun Puri, Mujtaba Nadeem, Ralph Francisco, and Micah Brink** as a MacEwan University course project, January to April 2026.

This is a case study of the original team app. The source code and APK are not included here.

[Team credits](ATTRIBUTION.md)
