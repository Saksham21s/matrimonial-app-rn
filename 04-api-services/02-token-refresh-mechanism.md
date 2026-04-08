# Token Refresh Mechanism

## Problem

When a user's access token expires, any API call returns 401. The app must:

1.  Detect the 401 response
2.  Suspend the failed request
3.  Obtain a new token using the refresh token
4.  Retry the original request
5.  Handle concurrent 401s (only one refresh request)

## Architecture

```mermaid
sequenceDiagram
    participant API as Backend API
    participant AC as apiClient
    participant SS as SecureStore
    participant Queue as Refresh Queue

    API->>AC: 401 Unauthorized
    AC->>AC: Is this an auth route?

    alt Auth Route
        AC-->>API: Pass through (no retry)
    else Protected Route
        alt First 401
            AC->>AC: isRefreshing = true
            AC->>SS: getItem(REFRESH_TOKEN)
            AC->>API: POST /auth/token/refresh/
            API-->>AC: New access token
            AC->>SS: setItem(new token)
            AC->>AC: isRefreshing = false
            AC->>Queue: onRefreshed(token, null)
            AC->>API: Retry original request
        else Concurrent 401
            AC->>Queue: subscribeTokenRefresh(callback)
            Queue-->>AC: Callback when refresh completes
            AC->>API: Retry with new token
        end
    end
```

## Implementation

```typescript
let isRefreshing = false;
let refreshSubscribers = [];

const subscribeTokenRefresh = (cb) => refreshSubscribers.push(cb);
const onRefreshed = (token, err) => {
  refreshSubscribers.forEach((cb) => cb(token, err));
  refreshSubscribers = [];
};

const handleRefreshToken = (endpoint, options) => {
  if (!isRefreshing) {
    isRefreshing = true;

    return secureStorageService.getItem(STORAGE_KEYS.REFRESH_TOKEN)
      .then(res => {
        const refreshToken = res.data;
        if (!refreshToken) throw new Error('NO_REFRESH');

        return fetch(refreshEndpoint, {
          method: 'POST',
          body: JSON.stringify({ refresh: refreshToken }),
        }).then(res => res.json());
      })
      .then(data => {
        const newAccess = data?.access || data?.data?.access;
        if (!newAccess) throw new Error('REFRESH_FAILED');

        return secureStorageService.setItem(STORAGE_KEYS.ACCESS_TOKEN, newAccess)
          .then(() => {
            isRefreshing = false;
            onRefreshed(newAccess, null);
          });
      })
      .catch(err => {
        isRefreshing = false;
        onRefreshed(null, { ok: false, status: 401, message: 'Session expired' });

        if (err.message === 'NO_REFRESH' || err.message === 'REFRESH_FAILED') {
          secureStorageService.clearAll(); // Force logout
        }
      });
  }

  // Concurrent 401 -- queue request
  return new Promise((resolve) => {
    subscribeTokenRefresh((token, err) => {
      if (err) resolve(err);
      else resolve(apiClient.request(endpoint, options));
    });
  });
};
```

## Auth Route Blacklist

Auth routes (login, register, token refresh) are excluded from token injection AND 401 handling:

```typescript
const AUTH_BLACKLIST = [
  AUTH_ROUTES.registration,
  AUTH_ROUTES.verifyRegistrationOtp,
  AUTH_ROUTES.loginSendOtp,
  AUTH_ROUTES.loginVerifyOtp,
  AUTH_ROUTES.loginGoogle,
  AUTH_ROUTES.tokenRefresh
];

const isAuthRoute = AUTH_BLACKLIST.some(route => {
  const normalizedRoute = route.replace(/^\/+/, '').replace(/\/+$/, '');
  return normalizedEndpoint === normalizedRoute;
});
```

## Related Documents

- [API Client Architecture](./01-api-client-architecture.md)
- [Secure Storage Strategy](./05-secure-storage-strategy.md)
- [Token Management](../12-security/03-token-management.md)
