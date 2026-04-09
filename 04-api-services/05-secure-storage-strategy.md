# Secure Storage Strategy

## Two-Tier Storage Architecture

The app uses two storage systems with distinct purposes:

```mermaid
flowchart TD
    subgraph Tier1["Tier 1: SecureStore (expo-secure-store)"]
        A[Access Token]
        B[Refresh Token]
        C[User ID]
        D[Premium Status]
        E[User Photo/Name Cache]
        F[Last App Open]
    end
    subgraph Tier2["Tier 2: AsyncStorage"]
        G[Query Cache Persistence]
        H[User Preferences]
        I[Onboarding Status]
        J[Last Sync Time]
        K[Failed Messages]
        L[Lookup Cache Bundle]
        M[Manual Language Choice]
    end
```

## SecureStore (Tier 1)

Used exclusively for sensitive data that must be encrypted at rest:

```typescript
const STORAGE_KEYS = {
  ACCESS_TOKEN: 'access_token',
  REFRESH_TOKEN: 'refresh_token',
  USER_ID: 'user_id',
  TOKEN_EXPIRY: 'token_expiry',
  ONBOARDING_SKIPPED: 'onboarding_skipped',
  MODE_A_REDIRECT_SHOWN: 'mode_a_redirect_shown',
  LAST_APP_OPEN: 'last_app_open',
  USER_PHOTO: 'user_photo',
  USER_NAME: 'user_name',
  IS_PREMIUM: 'is_premium',
};
```

### Response Pattern

All storage methods return a consistent response:

```typescript
interface StorageResponse<T> {
  data: T | null;
  error: { code: string; message: string } | null;
}

// Example usage:
const res = await secureStorageService.getItem(STORAGE_KEYS.ACCESS_TOKEN);
if (res.data) {
  // Use token
} else {
  // Handle error
}
```

### Clear All

```typescript
clearAll: () => {
  const clearPromises = Object.values(STORAGE_KEYS).map(key =>
    SecureStore.deleteItemAsync(key)
  );
  return Promise.all(clearPromises);
}
```

## AsyncStorage (Tier 2)

Used for all non-sensitive cached data:

```typescript
const CACHE_KEYS = {
  USER_PREFERENCES: 'user_preferences',
  ONBOARDING_COMPLETE: 'onboarding_complete',
  LAST_SYNC_TIME: 'last_sync_time',
};

asyncStorageService.getItem(key, parseJson = true) {
  return AsyncStorage.getItem(key).then(value => {
    if (value === null) return { data: null, error: null };
    if (parseJson) {
      try { return { data: JSON.parse(value), error: null }; }
      catch { return { data: value, error: null }; }
    }
    return { data: value, error: null };
  });
}
```

## Data Classification

| Data Type | Storage | Why |
|-----------|---------|-----|
| Access/Refresh Tokens | SecureStore | Compromise allows impersonation |
| User ID | SecureStore | Personally identifiable |
| Photos (URLs) | SecureStore | Privacy sensitive |
| Premium Status | SecureStore | Affects billing |
| Query Cache | AsyncStorage | Non-sensitive, requires network to use |
| Preferences | AsyncStorage | Non-sensitive, no PII |
| Onboarding Status | AsyncStorage | Non-sensitive |
| Language Choice | AsyncStorage | Non-sensitive |
| Failed Messages | AsyncStorage | Non-sensitive, transient |

## Related Documents

- [API Client Architecture](./01-api-client-architecture.md)
- [Token Management](../12-security/03-token-management.md)
- [Data Security](../12-security/01-data-security.md)
