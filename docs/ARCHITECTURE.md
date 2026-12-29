# Architecture

DeferWiz is a Kotlin Android app built with Jetpack Compose. It has separate screens for students, faculty, proctors, and administrators.

## Main components

| Component | What it does |
| --- | --- |
| **Jetpack Compose** | Displays the screens and forms. |
| **Navigation and ViewModels** | Manage where users go and how screen state changes. |
| **Coroutines and StateFlow** | Handle asynchronous work and updates to the interface. |
| **Supabase Auth** | Handles sign-in, account sessions, and authentication-related flows. |
| **Supabase and PostgreSQL** | Store and retrieve the application's data. |
| **NFC** | Supports the team's exam attendance feature. |

## A sign-in example

A user enters their details on the Android sign-in screen. The ViewModel passes that request to the authentication repository, which communicates with Supabase Auth. The result comes back to the ViewModel so the app can show the next screen, request another verification step, or display an error.

This is a simplified description of the sign-in flow. The full application has additional checks and states.

The original source code and backend configuration are kept in the team's project, not this portfolio repository.
