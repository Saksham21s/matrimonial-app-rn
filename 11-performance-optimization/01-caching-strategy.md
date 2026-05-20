# Caching Strategy -- Making Every Load Instant

## Why Caching Matters

Mobile apps face a fundamental challenge: every API call costs time, battery, and bandwidth. On a slow network (3G or congested 4G), a single API call can take 3-10 seconds. On metered data plans, every unnecessary request costs the user money.

Caching solves this by storing API responses locally so the app can show data instantly without waiting for the network. In a social discovery app, caching is critical because:

- Users browse many profiles quickly (matches feed)
- Users switch between tabs frequently (activity, matches, chat)
- Users reopen the app multiple times per session
- Users may have poor connectivity (subway, rural areas)

## Multi-Tier Caching Architecture

```mermaid
flowchart TD
    subgraph Tier1["Tier 1: In-Memory Cache\n(RAM - Fastest)"]
        QC["TanStack Query Cache\nKey-value store of all API responses\nstaleTime: configurable"]
        SC["Structural Sharing\nSame data shape = same reference\nNo unnecessary re-renders"]
    end

    subgraph Tier2["Tier 2: AsyncStorage Persistence\n(Disk - Fast)"]
        Persist["Persist Query Client\nSave cache to AsyncStorage\nSurvives app restarts"]
        Dehydrate["Selective Dehydration\nOnly cache important queries\n(not auth tokens)"]
    end

    subgraph Tier3["Tier 3: SecureStore\n(Encrypted - Secure)"]
        SS["expo-secure-store\nAuth tokens, user ID\nHardware-backed encryption"]
    end

    subgraph Tier4["Tier 4: Cache Bundle\n(Disk - Long Term)"]
        CB["Lookup Data Bundle\nCountries, religions, etc.\n24-hour cache, rarely changes"]
    end

    Tier1 --> Tier2
    Tier2 --> Tier3
    Tier3 --> Tier4
```

## Tier 1: In-Memory Query Cache (Fastest)

TanStack Query stores all API responses in a JavaScript object in memory:

```javascript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000,     // 5 minutes before data is stale
      gcTime: 24 * 60 * 60 * 1000,  // 24 hours before garbage collection
    },
  },
});
```

**Key configuration decisions:**

| Setting | Value | Reasoning |
|---------|-------|-----------|
| staleTime | 5 minutes | Data like profile lists is fresh for 5 min; user can still see it |
| gcTime | 24 hours | Keep cached data for a full day; user may reopen app later |
| networkMode | 'offlineFirst' | Show cached data when offline, refetch when online |

## Tier 2: AsyncStorage Persistence (Disk)

The in-memory cache is persisted to AsyncStorage so it survives app restarts:

```javascript
const persister = createAsyncStoragePersister({
  storage: AsyncStorage,
  key: 'APP_QUERY_CACHE',
});

persistQueryClient({
  queryClient,
  persister,
  maxAge: 24 * 60 * 60 * 1000,  // 24 hour max cache age

  // Only persist important queries (not ephemeral data)
  dehydrateOptions: {
    shouldDehydrateQuery: (query) => {
      const key = query.queryKey[0];
      return ['matches', 'conversations', 'user', 'lookups', 'notifications']
        .includes(key);
    },
  },
});
```

**Why selective dehydration?** Not all cached data needs to survive app restarts:
- Matches feed data: Yes (user expects to see profiles immediately)
- Auth tokens: No (stored in SecureStore separately)
- Chat messages: Maybe (recent messages, not full history)
- Form drafts: No (re-fetched from server on edit screen mount)

## Tier 3: SecureStore (Encrypted)

Auth tokens and user IDs are stored separately in encrypted storage:

```javascript
import * as SecureStore from 'expo-secure-store';

await SecureStore.setItemAsync('access_token', token);  // AES-256 encrypted
await SecureStore.getItemAsync('access_token');            // Decrypted on read
```

**Why separate from AsyncStorage?**
- AsyncStorage data is stored as plaintext (not encrypted)
- Auth tokens are the most sensitive data in the app
- SecureStore uses platform-native encryption (iOS Keychain, Android EncryptedSharedPreferences)

## Tier 4: Long-Term Cache Bundle

Static lookup data (countries, religions, traditions) rarely changes. These are cached with a 24-hour expiration:

```javascript
const useLookupCache = (lookupKey, fetchFn) => {
  return useQuery({
    queryKey: ['lookup', lookupKey],
    queryFn: fetchFn,
    staleTime: Infinity,       // Never automatically refetch
    gcTime: 24 * 60 * 60 * 1000,  // Cache for 24 hours
  });
};
```

**Why Infinity staleTime?** Lookup data changes only when the admin panel updates it. Users rarely need to see new lookup options within the same session. On the next day's launch, the cache is fresh from AsyncStorage persistence.

## Stale-While-Revalidate Pattern

This is the core caching strategy. It provides instant loading with fresh data:

```mermaid
flowchart LR
    Mount["Screen mounts"] --> Check{"Cache exists\nand not expired?"}
    
    Check -->|"Yes"| Show["Show cached data\nImmediately (0ms)"]
    Check -->|"No"| Loading["Show skeleton\nLoading state (wait)"]
    
    Show --> Stale{"Cache is\nstale?"}
    Stale -->|"No (<5min)"| Done["Done\nInstant render"]
    Stale -->|"Yes (>5min)"| Refetch["Background refetch\nUpdate cache silently"]
    Refetch --> Update["UI updates\nWhen refetch completes"]
    
    Loading --> Fetch["Fetch from API"]
    Fetch --> Render["Render content"]
```

## Selective Query Invalidation

After mutations, only affected queries are invalidated:

```javascript
// BAD -- invalidates everything
queryClient.invalidateQueries();

// GOOD -- invalidates only what changed
queryClient.invalidateQueries({ queryKey: ['matches', activeTab] });
queryClient.invalidateQueries({ queryKey: ['engagementStats'] });
```

**Invalidation rules:**

| Mutation | Invalidate These Query Keys |
|----------|---------------------------|
| Send interest | ['matches', tab], ['engagementStats'] |
| Save partner preferences | ['matches', 'all'], ['user', 'profile'] |
| Send chat message | ['chat', 'messages', conversationId] |
| Update profile | ['user', 'profile'] |
| Complete registration | ['user', 'profile'], ['matches'] |

## Cache Performance Metrics

| Cache Tier | Access Time | Capacity | Use Case |
|-----------|-------------|----------|----------|
| In-memory (Tier 1) | <1ms | ~50MB (bounded by JS heap) | Active screen data |
| AsyncStorage (Tier 2) | ~5-10ms read | ~6MB (AsyncStorage limit) | Persisted app data |
| SecureStore (Tier 3) | ~5-15ms read | ~1MB | Auth tokens |
| Cache Bundle (Tier 4) | ~10ms read | ~2MB | Lookup/static data |

## Common Mistakes

1. **No cache invalidation strategy** -- Data goes stale and users see outdated information. Always invalidate after mutations.

2. **Too-long stale times** -- A 30-minute stale time means users see 30-minute-old data. Balance freshness with performance.

3. **Persisting everything** -- Persisting large media URLs or cached images to AsyncStorage fills the storage limit. Persist only small JSON data.

4. **Ignoring cache on mutations** -- After a mutation, the cache still has the old data. Always invalidate or update the cache after writes.

## Where To Go Next

- [TanStack Query Cache Strategy](../03-state-management/01-react-query-cache-strategy.md) -- Deeper cache configuration
- [Flash List Optimization](./02-flash-list-optimization.md) -- List rendering performance
- [Network Optimization](./04-network-optimization.md) -- Network-level optimizations
