# Logout and Cleanup

## Cleanup Sequence

The logout function performs a comprehensive cleanup in a specific order:

```mermaid
sequenceDiagram
    participant User as User Action
    participant Auth as AuthContext
    participant App as App State
    participant FCM as FCM Service
    participant API as Backend API
    participant SS as SecureStore
    participant QC as QueryClient

    User->>Auth: logout()
    Auth->>App: setIsAuthenticated(false)
    Auth->>App: setIsPremium(false)
    Auth->>FCM: deleteToken()

    FCM-->>Auth: Token deleted (or error ignored)

    Auth->>SS: getItem(REFRESH_TOKEN)

    alt Has Refresh Token
        Auth->>API: POST /auth/logout/ (invalidate refresh)
        API-->>Auth: Done
    end

    Auth->>SS: clearAll()
    Note over SS: All SecureStore keys deleted

    Auth->>QC: removeQueries (exclude lookups)
    Auth->>QC: setQueryData(profile, null)
    Auth->>QC: setQueryData(registrationDraft, {})

    Auth->>App: setIsLoading(false)
```

## Key Design Decisions

### 1. Immediate UI Response

```typescript
setIsAuthenticated(false);
setAuthState(false);
setIsPremium(false);
```

Auth state is set to false **before** any async operations. This immediately hides all protected screens, even if the cleanup takes seconds.

### 2. FCM Token Deletion

```typescript
fcmService.deleteToken().catch(() => {});
```

The FCM token is deleted first so the server stops sending push notifications to this device immediately.

### 3. Graceful API Call

```typescript
authService.logout({ refresh: res.data }).catch(() => {});
```

The server-side logout invalidates the refresh token. If this fails (network issue), local cleanup still proceeds.

### 4. Selective Cache Clearing

```typescript
queryClient.removeQueries({
  predicate: (query) => query.queryKey[0] !== 'lookup'
});
```

Lookup data (countries, religions, etc.) is preserved because it's static and will be needed again on next login. All user-specific caches are cleared.

## UserContext Logout

```typescript
const logout = useCallback(() => {
  AsyncStorage.removeItem('@matrimoon_onboarding_finished');
  queryClient.setQueryData(ONBOARDING_STATUS_KEY, false);
  queryClient.setQueryData(REGISTRATION_KEY, {});
  queryClient.setQueryData(queryKeys.user.profile(), null);
  return authLogout(); // Delegates to AuthContext
}, [authLogout, queryClient]);
```

## Related Documents

- [Auth Context Deep Dive](../03-state-management/03-auth-context-deep-dive.md)
- [Session Restore Flow](./04-session-restore-flow.md)
- [Token Management](../12-security/03-token-management.md)
