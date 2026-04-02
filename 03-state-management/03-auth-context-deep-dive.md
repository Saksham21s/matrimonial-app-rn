# Auth Context Deep Dive

## State Shape

```typescript
interface AuthState {
  isAuthenticated: boolean;   // Derived from React state + query cache
  isLoading: boolean;         // True during session restore
  isPremium: boolean;         // From server profile response
  login: (payload, options?) => Promise<{ ok: boolean }>;
  logout: () => Promise<{ ok: boolean }>;
  restore: () => Promise<void>;
  hydrateProfile: () => Promise<UserProfile | null>;
}
```

## Session Restore Flow

When the app starts, `AuthProvider` calls `restore()`:

```mermaid
sequenceDiagram
    participant App as App Start
    participant Auth as AuthProvider
    participant Secure as SecureStore
    participant QC as QueryClient
    participant FCM as FCM Service
    participant API as Backend API

    App->>Auth: Mounts
    Auth->>Auth: restore() called
    Auth->>Secure: getItem(ACCESS_TOKEN)
    Auth->>Secure: getItem(LAST_APP_OPEN)
    Auth->>Secure: getItem(IS_PREMIUM)

    Secure-->>Auth: token found

    Auth->>Auth: Check inactivity (3 day threshold)

    Auth->>Secure: getItem(USER_PHOTO, USER_NAME)

    alt Has cached photo/name
        Auth->>QC: setQueryData(profile, stubbed data)
        Auth->>QC: invalidateQueries(profile) [background refetch]
    end

    Auth->>FCM: syncTokenWithBackend()
    Auth->>Secure: setItem(LAST_APP_OPEN, now)

    Auth->>Auth: setIsAuthenticated(true)
    Auth->>Auth: setIsLoading(false)

    alt No token found
        Auth->>Auth: setIsAuthenticated(false)
        Auth->>Auth: setIsLoading(false)
    end
```

## Login Flow

```typescript
const login = useCallback(async (payload, options = {}) => {
  const { access, refresh } = resolveTokens(payload);
  const userData = payload.data || payload;

  // Extract user info
  const userObj = {
    id: userData.user_id || userData.profile_id,
    first_name: userData.first_name,
    last_name: userData.last_name,
    has_premium_account: userData.has_premium_account,
  };

  // Batch all storage writes
  const tasks = [
    secureStorageService.setItem(STORAGE_KEYS.LAST_APP_OPEN, now),
    secureStorageService.setItem(STORAGE_KEYS.ACCESS_TOKEN, access),
    secureStorageService.setItem(STORAGE_KEYS.REFRESH_TOKEN, refresh),
    secureStorageService.setItem(STORAGE_KEYS.USER_ID, String(userObj.id)),
    secureStorageService.setItem(STORAGE_KEYS.IS_PREMIUM, String(isPrem)),
  ];

  await Promise.all(tasks);

  // Fetch full profile in background
  await hydrateProfile();
  setIsAuthenticated(true);
  fcmService.syncTokenWithBackend();

  return { ok: true };
}, []);
```

## Logout Flow

The logout is a multi-step cleanup sequence:

1.  Set auth state to false immediately (block protected screens)
2.  Delete FCM token (stop push notifications)
3.  Call logout API with refresh token
4.  Clear all SecureStore keys
5.  Remove all query caches (except lookups)
6.  Nullify profile and registration data

```typescript
const logout = useCallback(() => {
  setIsAuthenticated(false);
  setAuthState(false);
  setIsPremium(false);

  // Step 2-3: FCM cleanup + API call
  return fcmService.deleteToken()
    .then(() => secureStorageService.getItem(STORAGE_KEYS.REFRESH_TOKEN))
    .then((res) => {
      if (res?.data) return authService.logout({ refresh: res.data });
    })
    // Step 4-6: Clear local state
    .then(() => secureStorageService.clearAll())
    .then(() => {
      queryClient.removeQueries({ predicate: (q) => q.queryKey[0] !== 'lookup' });
      queryClient.setQueryData(queryKeys.user.profile(), null);
      queryClient.setQueryData(['user', 'registrationDraft'], {});
    });
}, []);
```

## Inactivity Detection

The app tracks the last open time. If 3 days have passed since last use, the entire query cache is cleared (forcing fresh data), but the auth token is preserved (so user stays logged in):

```typescript
const timeRes = await secureStorageService.getItem(STORAGE_KEYS.LAST_APP_OPEN);
const now = Date.now();

if (timeRes.data && (now - parseInt(timeRes.data) > APP_CONFIG.INACTIVITY_THRESHOLD)) {
  queryClient.clear(); // Clear cached data but keep auth tokens
}
```

## Premium State

Premium status is extracted from the profile response and cached in SecureStore:

```typescript
const isPrem = !!res.data.data.has_premium_account;
setIsPremium(isPrem);
secureStorageService.setItem(STORAGE_KEYS.IS_PREMIUM, String(isPrem));
```

## Related Documents

- [Session Restore Flow](../05-authentication/04-session-restore-flow.md)
- [Logout and Cleanup](../05-authentication/06-logout-and-cleanup.md)
- [Token Management](../12-security/03-token-management.md)
