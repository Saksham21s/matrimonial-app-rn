# TanStack Query Cache Strategy

## Cache Architecture

TanStack Query (v5) is the backbone of server state management. The cache is organized into three tiers:

```mermaid
flowchart LR
    subgraph Tier1["In-Memory Cache"]
        A[QueryClient Cache]
    end
    subgraph Tier2["AsyncStorage Persistence"]
        B[createAsyncStoragePersister]
    end
    subgraph Tier3["SecureStore"]
        C[Auth Tokens & Credentials]
    end
    A <-->|persistQueryClient| B
```

## Query Client Configuration

```typescript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000,         // 5 minutes
      gcTime: 24 * 60 * 60 * 1000,       // 24 hours
      retry: 2,
      retryDelay: attempt => Math.min(1000 * 2 ** attempt, 15000),
      networkMode: 'offlineFirst',
    },
    mutations: {
      retry: 1,
      retryDelay: 2000,
      networkMode: 'offlineFirst',
    },
  },
});
```

### Configuration Rationale

| Parameter | Value | Why |
|-----------|-------|-----|
| staleTime | 5 min | Profile data and matches change infrequently. No need to refetch on every screen focus |
| gcTime | 24 hours | Keeps old data available for instant display while background refetch runs |
| retry | 2 | Transient network failures are common on mobile. Two retries recover most issues |
| retryDelay | Exponential | Prevents thundering herd on server during connectivity loss |
| networkMode | offlineFirst | Works immediately from cache when offline, refetches when online |

## Cache Persistence

The query cache is persisted to AsyncStorage so data survives app restarts:

```typescript
const persister = createAsyncStoragePersister({
  storage: AsyncStorage,
  key: 'MATRIMOON_QUERY_CACHE',
});

persistQueryClient({
  queryClient,
  persister,
  maxAge: 24 * 60 * 60 * 1000,
  dehydrateOptions: {
    shouldDehydrateQuery: (query) => {
      const primary = query.queryKey[0];
      return ['matches', 'profileDetail', 'engagementStats', 'user', 'notifications', 'lookups']
        .includes(primary);
    },
  },
});
```

### Selective Dehydration

Only certain query types are persisted. Auth queries and temporary data are excluded to avoid stale auth state being restored.

## Query Key Factory

```typescript
const queryKeys = {
  user: {
    all: ['user'],
    profile: () => [...queryKeys.user.all, 'profile'],
    preferences: () => [...queryKeys.user.all, 'preferences'],
  },
  matches: {
    all: ['matches'],
    list: (tab, filter) => [...queryKeys.matches.all, tab, filter],
    detail: (id) => ['profileDetail', id],
    stats: () => ['engagementStats'],
  },
  chat: {
    conversations: () => [...queryKeys.chat.all, 'conversations'],
    messages: (cid) => [...queryKeys.chat.all, 'messages', String(cid)],
  },
  notifications: {
    unreadCount: () => ['notifications', 'unreadCount'],
    list: () => ['notifications', 'list'],
  },
};
```

## Cache Invalidation Strategy

### Targeted Invalidation

After a profile interaction (interest, shortlist, block), only related caches are invalidated:

```typescript
const invalidate = useCallback(() => {
  const keys = [
    ['profileDetail', profileId],
    ['matches'], ['engagementStats'],
    ['interestsSent'], ['interestsReceived'],
    ['shortlistsSent'], ['blockedProfiles'], ['profileViews']
  ];
  keys.forEach(k => queryClient.invalidateQueries({ queryKey: k }));
}, [queryClient, profileId]);
```

### Smart Cache Updates (No Invalidation)

Instead of invalidating and refetching, the app uses `setQueryData` to update cache in-memory. The `updateGlobalProfileState` function searches all relevant caches for the target profile and updates its state directly, providing instant UI feedback without network calls.

## Related Documents

- [Context Providers](./02-context-providers.md)
- [Priority Task System](./06-priority-task-system.md)
- [Lookup Cache Strategy](./05-lookup-cache-strategy.md)
- [Caching Strategy](../11-performance-optimization/01-caching-strategy.md)
