# Technical architecture

This overview describes the architecture at a level appropriate for a portfolio case study without exposing the team's implementation or backend configuration.

1. **Android UI:** Jetpack Compose screens display student and staff workflows.
2. **Application state:** View models, navigation and coroutine/StateFlow-based state link user actions to repository operations.
3. **Authentication:** Supabase Authentication supports email and Google sign-in. Account verification, recovery and TOTP challenge flows add state transitions that the UI must handle.
4. **Data access:** Application repository classes communicate with Supabase-backed application data stored in PostgreSQL.
5. **NFC:** Student and exam-session components handle device interaction related to exam attendance, with server-side verification design requiring a separate privacy/security review.

```mermaid
sequenceDiagram
    participant User
    participant UI as Compose screen
    participant VM as View model
    participant Auth as Auth repository
    participant Service as Supabase Auth
    User->>UI: Sign in
    UI->>VM: Submit credentials
    VM->>Auth: Request authentication
    Auth->>Service: Authenticate
    Service-->>Auth: Authentication result
    Auth-->>VM: Account/session state
    VM-->>UI: Verified next state or error
    UI-->>User: Challenge, destination or recovery
```

The diagram is conceptual. It intentionally omits request parameters, endpoints, token formats, policy details and potentially sensitive keys. Confirm exact role permissions and final app behavior against the source before public claims.
