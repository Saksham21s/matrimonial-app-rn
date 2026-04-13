# Authentication Flow Overview

## Auth Methods

The app supports two authentication methods:

1.  **Phone + OTP** -- Primary method. User enters phone number, receives SMS with OTP, verifies.
2.  **Google Sign-In** -- Secondary method. OAuth flow via Google.

## Flow Diagram

```mermaid
flowchart TD
    Start[App Launch] --> Restore{Has Stored Token?}
    Restore -->|Yes| Validate{Token Valid?}
    Restore -->|No| Welcome[Welcome Screen]

    Validate -->|Valid| Main[Main App]
    Validate -->|Expired| Refresh{Has Refresh Token?}
    Refresh -->|Yes & Works| Main
    Refresh -->|No or Failed| Welcome

    Welcome -->|Login| Login[Login Screen]
    Welcome -->|Register| Register[Register Screen]

    Login --> SendOtp[Send OTP]
    SendOtp --> VerifyOtp[Verify OTP]
    VerifyOtp -->|Success| LoginToken[Store Tokens]
    LoginToken --> Hydrate[Fetch Profile]
    Hydrate -->|Complete| Main

    Register --> SignupOtp[Signup + OTP]
    SignupOtp --> PersonalDetails[Onboarding Flow]
    PersonalDetails --> RegistrationSuccess
    RegistrationSuccess --> Main
```

## Service Layer

```typescript
const authService = {
  loginSendOtp: (payload) => apiClient.post(AUTH_ROUTES.loginSendOtp, payload),
  loginVerifyOtp: (payload) => apiClient.post(AUTH_ROUTES.loginVerifyOtp, payload),
  loginGoogle: (payload) => apiClient.post(AUTH_ROUTES.loginGoogle, payload),
  registrationGoogle: (payload) => apiClient.post(AUTH_ROUTES.registrationGoogle, payload),
  registration: (payload) => apiClient.post(AUTH_ROUTES.registration, payload),
  verifyRegistrationOtp: (payload) => apiClient.post(AUTH_ROUTES.verifyRegistrationOtp, payload),
  logout: (payload) => apiClient.post(AUTH_ROUTES.logout, payload),
};
```

## Token Architecture

| Token | Storage | Lifetime | Purpose |
|-------|---------|----------|---------|
| Access Token | SecureStore | Short (15 min) | API Authorization |
| Refresh Token | SecureStore | Long (30 days) | Obtain new access token |

## Related Documents

- [Phone OTP Authentication](./02-phone-otp-authentication.md)
- [Google Authentication](./03-google-authentication.md)
- [Session Restore Flow](./04-session-restore-flow.md)
- [Auth Context Deep Dive](../03-state-management/03-auth-context-deep-dive.md)
