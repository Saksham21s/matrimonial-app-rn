# Token Management -- Secure Authentication with JWT

## Why Token Management Matters

Authentication in a mobile app is fundamentally different from the web. In a browser, cookies are automatically sent with every request. In a mobile app, you manually manage tokens using a combination of:

- **Access tokens** -- Short-lived (15 min) JWTs that authenticate API requests
- **Refresh tokens** -- Long-lived (30 days) opaque strings that issue new access tokens
- **Secure storage** -- Encrypted device storage for both token types
- **Token refresh mechanism** -- Automatic refresh when access token expires

Poor token management leads to:
- Users being logged out unexpectedly (token expired, no refresh)
- Security vulnerabilities (tokens stored in plain text)
- Race conditions (multiple requests all trying to refresh simultaneously)
- Stale sessions (tokens persist after logout)

## Token Lifecycle

```mermaid
flowchart TD
    Login["User logs in\nvia OTP or Google"] --> Store["Store tokens:\n- Access: SecureStore\n- Refresh: SecureStore"]
    
    Store --> API["API call with\nAuthorization: Bearer <access>"]
    API --> Check{"Response\n401?"}
    
    Check -->|"No"| Continue["Continue\nRequest succeeds"]
    Check -->|"Yes"| Refresh{"Has refresh\ntoken?"}
    
    Refresh -->|"Yes"| CallRefresh["POST /auth/token/refresh/\n(with refresh token)"]
    CallRefresh -->|"Success"| Update["Update access token\nRetry original request"]
    CallRefresh -->|"Failed"| ForceLogout["Force logout\nClear all tokens"]
    
    Refresh -->|"No"| ForceLogout
    
    ForceLogout --> Done["Login screen\nUser must re-authenticate"]
```

## Token Types

| Token | Lifetime | Format | Storage | Purpose |
|-------|----------|--------|---------|---------|
| Access Token | ~15 minutes | JWT (JSON Web Token) | SecureStore | Authenticate API requests |
| Refresh Token | ~30 days | Opaque string | SecureStore | Issue new access tokens |

**Why short-lived access tokens?**
- If an access token is leaked, it is only valid for 15 minutes
- The server can revoke refresh tokens (blacklist them)
- Short-lived tokens reduce the window of vulnerability

## The Token Refresh Subscriber Pattern

The most complex part of token management: when multiple API calls fail with 401 simultaneously, only ONE refresh request should be made. All other failed requests wait for that single refresh to complete.

```mermaid
flowchart LR
    Req1["Request 1\nfails 401"] --> Queue["Queue\nrefresh subscriber"]
    Req2["Request 2\nfails 401"] --> Queue
    Req3["Request 3\nfails 401"] --> Queue
    
    Queue --> Refresh["ONE refresh request\nsent to server"]
    Refresh --> Success["Refresh succeeds"]
    
    Success --> Notify1["Notify Request 1\nRetry with new token"]
    Success --> Notify2["Notify Request 2\nRetry with new token"]
    Success --> Notify3["Notify Request 3\nRetry with new token"]
```

```javascript
let isRefreshing = false;         // Only one refresh at a time
let refreshSubscribers = [];      // Queue of waiting callbacks

const subscribeTokenRefresh = (callback) => {
  refreshSubscribers.push(callback);
};

const onTokenRefreshed = (newToken, error) => {
  // Notify all waiting requests
  refreshSubscribers.forEach(callback => callback(newToken, error));
  refreshSubscribers = [];  // Clear the queue
};

// In the API interceptor:
const handle401 = async (originalRequest) => {
  if (!isRefreshing) {
    isRefreshing = true;

    try {
      // Get refresh token from SecureStore
      const refreshToken = await secureStorageService.getItem('refresh_token');

      if (!refreshToken?.data) {
        // No refresh token -- force logout
        forceLogout();
        return;
      }

      // Refresh the access token
      const response = await authService.refreshToken({ refresh: refreshToken.data });

      if (response.ok) {
        const newAccessToken = response.data?.access;
        await secureStorageService.setItem('access_token', newAccessToken);
        onTokenRefreshed(newAccessToken, null);
      } else {
        onTokenRefreshed(null, new Error('Refresh failed'));
        forceLogout();
      }
    } catch (error) {
      onTokenRefreshed(null, error);
      forceLogout();
    } finally {
      isRefreshing = false;
    }
  }

  // Wait for the refresh to complete
  return new Promise((resolve, reject) => {
    subscribeTokenRefresh((newToken, error) => {
      if (error) {
        reject(error);
        return;
      }
      // Retry the original request with the new token
      originalRequest.headers.Authorization = `Bearer ${newToken}`;
      resolve(apiClient.retry(originalRequest));
    });
  });
};
```

## Token Injection

Every API request needs the access token injected into the Authorization header:

```javascript
const injectAuthHeader = async (config) => {
  // Skip auth routes (login, register, refresh)
  if (isAuthRoute(config.url)) return config;

  const token = await secureStorageService.getItem('access_token');

  if (token?.data) {
    config.headers = {
      ...config.headers,
      Authorization: `Bearer ${token.data}`,
    };
  }

  return config;
};
```

## Session Restore Flow

When the app launches, it needs to restore the user's session:

```mermaid
flowchart TD
    Launch["App launches"] --> CheckToken{"Refresh token\nin SecureStore?"}
    
    CheckToken -->|"Yes"| RefreshToken["POST /auth/token/refresh/\nGet new access token"]
    CheckToken -->|"No"| Login["Show login screen"]
    
    RefreshToken -->|"Success"| GetProfile["GET /auth/profile/\nFetch user profile"]
    RefreshToken -->|"Failed"| ClearTokens["Clear old tokens\nShow login screen"]
    
    GetProfile -->|"Success"| Main["Go to Main App\nUser is authenticated"]
    GetProfile -->|"Expired"| RefreshToken["Token expired\nTry refresh again"]
```

## Security Best Practices

| Practice | Why |
|----------|-----|
| Store tokens in SecureStore | Platform-native encryption, not plaintext AsyncStorage |
| Never expose tokens in JavaScript state | Tokens should not be in React state, Redux, or Context |
| Clear tokens on logout | Prevent stale session access |
| Invalidate refresh token on server | Prevent token reuse after logout |
| Short access token lifetime (15 min) | Limit window of vulnerability if token is stolen |
| No token logging | Never log token values, even in development |

## Common Mistakes

1. **Storing tokens in React state** -- If a token is in React state, it can be read from the component tree. The token should only be accessed by the API client from SecureStore.

2. **No request queuing during refresh** -- Without the subscriber pattern, N failed requests will make N simultaneous refresh calls, causing rate limiting and race conditions.

3. **Not handling refresh failure gracefully** -- If the refresh token is expired or revoked, the app should clear tokens and show the login screen, not silently fail.

4. **Storing refresh token in the same place as access token** -- While both go in SecureStore, they should have separate keys for granular control during cleanup.

## Where To Go Next

- [Token Refresh Mechanism](../04-api-services/02-token-refresh-mechanism.md) -- Detailed refresh flow
- [Data Security](./01-data-security.md) -- Broader data protection
- [Secure Storage Strategy](../04-api-services/05-secure-storage-strategy.md) -- Storage implementation
- [Auth Flow Overview](../05-authentication/01-auth-flow-overview.md) -- Complete auth lifecycle
