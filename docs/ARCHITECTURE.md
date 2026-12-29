# Technical implementation

[DeferWiz case study](../README.md)

The application combines a native Android interface with Supabase authentication and data services. Students, faculty, proctors and administrators use different screens within the app.

<img src="../assets/architecture.svg" alt="Overview of Android screens, application logic, Supabase Auth and PostgreSQL" width="100%">

## Authentication

Sign-in is one example of how the components interact. The Compose screen receives the user's input and passes the action to a ViewModel. The authentication repository communicates with Supabase Auth and returns the result to the application.

A successful password check isn't always the end of the process. Depending on the account state, the interface may need to request another verification step or display an error. The application includes email verification and TOTP two-factor authentication.

## Application data and state

PostgreSQL stores application data through Supabase. Repository classes connect the application to its data services, while ViewModels and StateFlow help the interface reflect changes in state. Coroutines support asynchronous operations.

NFC exam-session login is another part of the Android application, separate from the ordinary request and scheduling workflows.

The illustration describes the main components rather than every class or security control in the original implementation.
