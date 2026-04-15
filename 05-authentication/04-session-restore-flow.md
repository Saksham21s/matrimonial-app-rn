# Session Restore Flow

## Sequence

On app launch, `AuthProvider` calls `restore()`:

```mermaid
sequenceDiagram
    participant App as App Launch
    participant Auth as AuthProvider
    participant SS as SecureStore
    participant QC as QueryClient
    participant API as Backend
    participant FCM as FCM Service

    App->>Auth: restore()
    Auth->>SS: get ACCESS_TOKEN
    Auth->>SS: get LAST_APP_OPEN
    Auth->>SS: get IS_PREMIUM

    alt Has Token
        Auth->>Auth: Check inactivity (< 3 days?)
        Auth->>QC: Set stub profile (photo, name from cache)
        Auth->>QC: invalidateQueries(profile) [background]
        Auth->>Auth: setIsAuthenticated(true)
        Auth->>FCM: syncTokenWithBackend()
    else No Token
        Auth->>Auth: setIsAuthenticated(false)
    end
    Auth->>Auth: setIsLoading(false)
```

## Stub Profile Pattern

To avoid a blank screen while the profile loads from the network, the app creates a "stub" profile from cached data:

```typescript
queryClient.setQueryData(queryKeys.user.profile(), {
  thumbnail_image: photoRes.data,   // Cached photo URL
  first_name: nameRes.data?.split(' ')[0] || '',
  last_name: nameRes.data?.split(' ').slice(1).join(' ') || '',
  has_premium_account: premiumRes.data === 'true',
  is_stub: true  // Marks as partial data
});

// Trigger background refetch
queryClient.invalidateQueries({ queryKey: queryKeys.user.profile() });
```

The stub profile is shown immediately while the full profile loads in the background. Components check for `is_stub` to avoid showing incomplete data for critical fields.

## Inactivity Detection

```typescript
if (timeRes.data && (now - parseInt(timeRes.data) > APP_CONFIG.INACTIVITY_THRESHOLD)) {
  queryClient.clear();  // 3 days inactive -- refresh all data
}
```

## Related Documents

- [Auth Context Deep Dive](../03-state-management/03-auth-context-deep-dive.md)
- [Auth Flow Overview](./01-auth-flow-overview.md)
- [Token Management](../12-security/03-token-management.md)
