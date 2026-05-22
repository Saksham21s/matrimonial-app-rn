# Data Security -- Protecting User Information at Every Layer

## Why Data Security Matters

A social discovery app stores deeply personal information: profile photos, phone numbers, private conversations, relationship preferences, and payment details. A security breach is not just a technical problem -- it destroys user trust and can have legal consequences.

Data security in a mobile app operates at multiple layers:

1. **Data at rest** -- How data is stored on the device
2. **Data in transit** -- How data is sent to the server
3. **Data classification** -- What data needs what level of protection
4. **Access control** -- Who can access the data
5. **Cleanup** -- How data is removed when no longer needed

## The Data Classification System

Not all data needs the same level of protection. Classifying data by sensitivity ensures appropriate security without over-engineering:

```mermaid
flowchart TD
    subgraph Critical["Critical Data\n(Encrypted at rest + transit)"]
        Auth["Auth tokens\nAccess + Refresh tokens"]
        UserID["User ID\nPersonal identifier"]
        Payments["Payment info\nTransaction records"]
    end

    subgraph Sensitive["Sensitive Data\n(Encrypted at rest)"]
        Photos["Profile photos\nPrivate images"]
        Phone["Phone number\nPersonal contact"]
        Chat["Chat messages\nPrivate conversations"]
    end

    subgraph Internal["Internal Data\n(No PII, needs auth)"]
        Prefs["Partner preferences\nNot personally identifiable"]
        Matches["Match list\nAggregated profiles"]
        Cache["Query cache\nAPI responses"]
    end

    subgraph Public["Public Data\n(No protection needed)"]
        Theme["App theme choice\nLanguage preference"]
        Onboarding["Onboarding progress\nScreen completion"]
    end

    Critical -->|"expo-secure-store"| Encrypted
    Sensitive -->|"expo-secure-store"| Encrypted
    Internal -->|"AsyncStorage"| Plain
    Public -->|"AsyncStorage"| Plain
```

## Data Classification Table

| Classification | Examples | Storage | Encryption | Deleted On |
|---------------|----------|---------|------------|------------|
| Critical | Auth tokens, user ID | SecureStore | AES-256 (Android), Keychain (iOS) | Logout |
| Sensitive | Photo URLs, phone number | SecureStore | AES-256 (Android), Keychain (iOS) | Account deletion |
| Internal | Query cache, preferences | AsyncStorage | Platform encryption only | Cache expiry |
| Public | Theme, language choice | AsyncStorage | None | App uninstall |

## Secure Storage Implementation

```javascript
import * as SecureStore from 'expo-secure-store';

// Storage keys -- consistent naming convention
const STORAGE_KEYS = {
  ACCESS_TOKEN: 'access_token',
  REFRESH_TOKEN: 'refresh_token',
  USER_ID: 'user_id',
  PHONE_NUMBER: 'phone_number',
};

// Secure wrapper
export const secureStorageService = {
  setItem: (key, value) => SecureStore.setItemAsync(key, value),
  getItem: (key) => SecureStore.getItemAsync(key).then(val => val ? { data: val } : null),
  deleteItem: (key) => SecureStore.deleteItemAsync(key),
  
  clearAll: () => Promise.all(
    Object.values(STORAGE_KEYS).map(key => SecureStore.deleteItemAsync(key))
  ),
};
```

## Platform Security Features

| Feature | iOS | Android |
|---------|-----|---------|
| Encryption | Keychain Services (hardware-backed) | EncryptedSharedPreferences (AES-256) |
| Key storage | Secure Enclave (hardware) | Android Keystore (TEE) |
| Biometric | Face ID / Touch ID | Fingerprint / Face unlock |
| App sandbox | System enforced | System enforced |
| Clipboard protection | iOS 14+ user notification | Android 10+ block |

## Security Rules for Development

1. **No hardcoded secrets** -- API keys, tokens, and secrets are loaded from environment variables, never hardcoded.

2. **No PII in logs** -- Filter out phone numbers, email addresses, and auth tokens from any log output.

3. **No sensitive data in Redux/Context** -- Auth tokens are stored in SecureStore, not in React state or Context.

4. **No plaintext passwords** -- Passwords are never stored locally. Authentication uses token-based flow.

5. **No insecure network calls** -- All API calls use HTTPS. HTTP requests are rejected.

## Logout Security (Data Cleanup)

When the user logs out, all sensitive data must be removed:

```mermaid
flowchart LR
    Logout["Logout initiated"] --> SecureClean["Clear SecureStore\nAll encrypted keys"]
    SecureClean --> CacheClean["Clear Query Cache\nBut keep lookup data"]
    CacheClean --> FCM["Delete FCM token\nStop push notifications"]
    FCM --> Server["POST /auth/logout/\nInvalidate refresh token on server"]
    Server --> Draft["Clear registration draft\nRemove PII"]
    Draft --> Done["Done\nAll local user data removed"]
```

```javascript
const logout = async () => {
  // 1. Clear all encrypted storage
  await secureStorageService.clearAll();

  // 2. Clear query cache (keep lookups for next session)
  queryClient.removeQueries({
    predicate: (query) => query.queryKey[0] !== 'lookup'
  });

  // 3. Clear sensitive user data specifically
  queryClient.setQueryData(['user', 'profile'], null);
  queryClient.setQueryData(['user', 'registrationDraft'], {});

  // 4. Delete FCM token (stop push notifications on this device)
  await fcmService.deleteToken().catch(() => {});

  // 5. Invalidate refresh token on server
  const token = await secureStorageService.getItem('refresh_token');
  if (token?.data) {
    await authService.logout({ refresh: token.data }).catch(() => {});
  }
};
```

## Common Security Mistakes

1. **Storing tokens in plain AsyncStorage** -- AsyncStorage is not encrypted. Anyone with device access can read tokens.

2. **Logging API responses with sensitive data** -- API responses contain phone numbers, tokens, and personal info. Log responsibly.

3. **Not clearing data on logout** -- If the user logs out and someone else uses the phone, the old data should not be accessible.

4. **Hardcoded API keys in JavaScript bundle** -- Minified or not, strings in the bundle are readable. Use environment variables and backend proxy.

## Where To Go Next

- [Screen Capture Protection](./02-screen-capture-protection.md) -- Preventing visual data leaks
- [Token Management](./03-token-management.md) -- Auth token lifecycle
- [Secure Storage Strategy](../04-api-services/05-secure-storage-strategy.md) -- Secure storage implementation details
