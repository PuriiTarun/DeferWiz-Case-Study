# Architecture

[Back to the case study](../README.md)

DeferWiz is an Android app with different interfaces for students, faculty, proctors, and administrators. The code behind those screens handles navigation, account state, and communication with Supabase.

## How the pieces connect

<p align="center">
  <img src="../assets/architecture.svg" alt="DeferWiz architecture: Compose screens connect through ViewModels and repositories to Supabase authentication and PostgreSQL data, with NFC as a separate device feature" width="100%">
</p>

The diagram is a simplified overview, not a map of every class in the original application.

## An example: signing in

When someone submits their sign-in details, the screen sends the action to its ViewModel. The authentication repository communicates with Supabase Auth, then sends the result back. The app can continue to the right screen, ask for another verification step, or show an error.

That last part mattered when working on verification and two-factor authentication. The interface had to account for more than just a successful sign-in.

## Other parts of the app

**Stored data.** DeferWiz uses PostgreSQL through Supabase for application data such as requests and scheduling information.

**Screen state.** ViewModels, coroutines, and StateFlow help connect user actions to changes shown in the Compose interface.

**Attendance.** The team also worked on NFC-based exam attendance. It's a separate feature from submitting and reviewing requests.

This case study doesn't include backend configuration, credentials, or the original implementation.
