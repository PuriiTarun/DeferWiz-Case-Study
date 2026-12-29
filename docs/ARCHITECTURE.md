<img src="../assets/deferwiz-logo.png" alt="DeferWiz" width="96" align="right">

# System architecture

**How the Android application connects four user roles to shared services.**

[DeferWiz](../README.md)

<img src="../assets/architecture.svg" alt="Android interface, application logic and Supabase services" width="100%">

The four roles have different responsibilities, but their screens depend on the same underlying account and exam data. A student request needs to remain connected to faculty review, scheduling and attendance as it moves through the application.

## From an interface action to backend data

<img src="../assets/data-flow.svg" alt="Compose sends an action to a ViewModel, repositories access services, and StateFlow exposes updated interface state" width="100%">

Compose handles the interface and Navigation Compose connects screens. ViewModels manage screen state, while repositories handle operations involving accounts, requests and other application data. Coroutines allow asynchronous work and StateFlow exposes observable state.

Supabase provides Auth, PostgREST, Storage and Realtime services. PostgreSQL holds relational application data. Hilt is included for dependency injection, and Ktor with OkHttp supports networking.

## Authentication is more than a password

<img src="../assets/account-flow.svg" alt="Registration email verification and conditional TOTP sign-in challenge" width="100%">

A sign-in action passes from the Compose screen through the ViewModel and authentication repository to Supabase Auth. Depending on the account state, the interface may need to show an additional verification step rather than proceed directly to the application.

Authentication identifies the account. Access to role-specific operations is a separate authorization concern; the diagrams do not establish that every backend permission has been audited.

## Device features and local state

NFC attendance uses Android's host card emulation and reader capabilities rather than the ordinary account sign-in flow. Accessibility and appearance preferences are persisted locally through DataStore.

These diagrams describe the major components, not every class, database relationship or security control.

[Next: Implementation walkthrough](IMPLEMENTATION.md) · [My contributions](CONTRIBUTIONS.md)
