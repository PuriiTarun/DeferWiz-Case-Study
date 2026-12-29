# How DeferWiz works

DeferWiz is a native Android app built with Kotlin and Jetpack Compose. Students, faculty, proctors, and administrators have different screens for their parts of the exam deferral process.

## Android app

Jetpack Compose handles the interface. Navigation and ViewModels connect the screens, while coroutines and StateFlow help manage changes in app state.

## Accounts and data

Supabase Auth manages sign-in and account sessions. The app includes email verification, account recovery, and TOTP two-factor authentication.

Application data is stored in PostgreSQL through Supabase. The screens communicate with data and authentication services through the app's repository classes.

## Exam attendance

The team also worked on NFC-based exam attendance. It is a separate part of the app from the ordinary request and scheduling screens.

## Sign-in flow

This is a simplified view of how the Android interface connects to authentication:

```mermaid
flowchart LR
    A[Sign-in screen] --> B[ViewModel]
    B --> C[Authentication repository]
    C --> D[Supabase Auth]
    D --> C
    C --> B
    B --> E[Next screen or error]
```

The diagram shows the main pieces, not the full implementation. It leaves out tokens, service configuration, and other security details.
