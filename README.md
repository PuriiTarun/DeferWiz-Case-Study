<p align="center">
  <img src="assets/hero.svg" alt="DeferWiz" width="100%" />
</p>
<p align="center"><strong>Android app for managing exam deferrals</strong></p>
<p align="center">Kotlin · Jetpack Compose · Supabase · PostgreSQL</p>

## Why we built it

Requesting a deferred exam can involve forms, emails, and a lot of back-and-forth. For our software engineering project at MacEwan University, we wanted to bring that process into one Android app.

DeferWiz gives students a place to submit requests and follow their progress. Faculty can manage availability and requests, while administrators have tools for scheduling and oversight.

Our four-person team placed **second out of 32 teams** in the 2026 project competition. This was a team result, and we're confirming the exact award wording before making the case study public.

## A look at the app

The original app supports different experiences depending on who's signed in. These screenshots show the Android interface we built, not redesigned mockups.

<p align="center">
  <img src="assets/product-overview.webp" alt="DeferWiz welcome, faculty tools and accessibility settings" width="100%" />
</p>

### Signing up and scheduling

I worked extensively on the account experience, including registration, sign-in, verification, password recovery, and two-factor authentication. The faculty screens also support setting availability for deferred exam sessions.

<p align="center">
  <img src="assets/workflow-details.webp" alt="DeferWiz registration and faculty availability screens" width="100%" />
</p>

### From a student request to the admin view

Students can enter the course, exam date, request type, and reason for a deferral. On the staff side, the app includes dashboards and tools for organizing requests and sessions.

<p align="center">
  <img src="assets/student-admin-workflows.webp" alt="DeferWiz student deferral form and administrator analytics" width="100%" />
</p>

*The student name is hidden in this screenshot. The admin figures are sample data from the project, not real university statistics.*

## What I worked on

I spent most of my time building and connecting the Android interface. I worked on the login and account flows, two-factor authentication, navigation, accessibility settings, and connecting screens to the app's data and authentication services. I also contributed to testing and debugging across the project.

Some features, including messaging, role-specific dashboards, and NFC-based exam attendance, were team efforts. I've kept the [contribution notes](docs/CONTRIBUTIONS.md) separate so my work isn't confused with the whole team's work.

## How it was built

| Part | Technology |
| --- | --- |
| Android app | Kotlin and Jetpack Compose |
| Authentication | Supabase Auth, email verification, TOTP |
| Database | PostgreSQL through Supabase |
| App state | View models, coroutines, StateFlow |
| Device features | NFC for exam-session attendance |

The app uses separate screens for students, faculty, proctors, and administrators. Compose screens connect through application state and repository classes to authentication and data services.

For a closer look, see the [architecture notes](docs/ARCHITECTURE.md).

## Project details

**Team:** Tarun Puri, Mujtaba Nadeem, Ralph Francisco, and Micah Brink  
**Course project:** MacEwan University, January to April 2026  
**Recognition:** Second place out of 32 teams (exact award title pending confirmation)

This repository documents the project and its design. It doesn't contain the original team's source code, APK, backend configuration, or user records.

[Team attribution](ATTRIBUTION.md) · [Architecture](docs/ARCHITECTURE.md) · [Contributions](docs/CONTRIBUTIONS.md)