# Scalability Considerations

## Architecture Scalability

### 1. Horizontal Scaling: Feature Modules

Each feature is independently developed, tested, and can be code-split at the module level:

```typescript
// Lazy loading example for large features
const MatchesScreen = React.lazy(() => import('../features/matches'));
const ChatScreen = React.lazy(() => import('../features/chat'));
const SubscriptionScreen = React.lazy(() => import('../features/subscription'));
```

### 2. TanStack Query Cache Scaling

The query client is configured with smart defaults for scale:

```typescript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000,       // 5 min -- reduces refetch pressure
      gcTime: 24 * 60 * 60 * 1000,     // 24 hours -- keeps history available
      retry: 2,                          // Max retries for transient errors
      retryDelay: attempt => Math.min(1000 * 2 ** attempt, 15000), // Exponential backoff
      networkMode: 'offlineFirst',       // Works offline when possible
    },
  },
});
```

### 3. Query Cache Persistence

Using `@tanstack/react-query-persist-client` with AsyncStorage persister. The cache survives app restarts, reducing initial load time:

```typescript
const persister = createAsyncStoragePersister({
  storage: AsyncStorage,
  key: 'MATRIMOON_QUERY_CACHE',
});

persistQueryClient({
  queryClient,
  persister,
  maxAge: 24 * 60 * 60 * 1000,  // 24 hour persistence
  dehydrateOptions: {
    shouldDehydrateQuery: (query) => {
      const primary = query.queryKey[0];
      return ['matches', 'profileDetail', 'engagementStats', 'user', 'notifications', 'lookups'].includes(primary);
    }
  }
});
```

## Data Scalability

### FlashList for Large Datasets

@shopify/flash-list replaces FlatList for the matches feed, handling thousands of items with:
-   Estimated item size for optimal recycling
-   Draw distance of 3000px for smooth scrolling
-   removeClippedSubviews for memory management
-   overrideItemId for stable identity across re-renders

### Pagination Strategy

Cursor-based pagination for infinite scroll:

```typescript
// Server returns cursor for next page
const getMatches = (cursor, limit = 20, filters) => {
  const url = `${MATCHES_ROUTES.feed}?cursor=${cursor}&limit=${limit}${filters}`;
};

// TanStack Query's useInfiniteQuery handles cursor management
useInfiniteQuery({
  queryKey: ['matches', tab, filter],
  queryFn: ({ pageParam }) => matchesService.getMatches(pageParam, 20, filter),
  getNextPageParam: (lastPage) => lastPage.data?.data?.next_cursor || undefined,
});
```

## Network Scalability

### Request Deduplication

TanStack Query deduplicates identical in-flight requests automatically. If two components both mount and request the same query, only one network request is made.

### Retry with Backoff

```typescript
const withRetry = (fn, maxAttempts = 4, baseDelay = 1000) => {
  const attempt = (n) =>
    fn().catch(err => {
      const isNetwork = err?.message?.toLowerCase().includes('network request failed') ||
                        err?.message?.toLowerCase().includes('timeout');

      if (n < maxAttempts && isNetwork) {
        return new Promise(res => setTimeout(res, baseDelay * 2 ** (n - 1)))
          .then(() => attempt(n + 1));
      }
      throw err;
    });
  return attempt(1);
};
```

### Offline-First Mode

Uses `networkMode: 'offlineFirst'` which:
-   Returns cached data when offline
-   Re-fetches when connection restores
-   Queues mutations and replays on reconnect

## WebSocket Scalability

### Heartbeat Mechanism

30-second ping/pong keeps connections alive in mobile environments where networks frequently cycle:

```typescript
this.heartbeatId = setInterval(() => {
  if (this.socket?.readyState === WebSocket.OPEN) {
    this.socket.send(JSON.stringify({ type: 'ping' }));
  }
}, 30000);
```

### Reconnection with Cap

Maximum 5 reconnection attempts with delay to prevent server overload on network issues:

```typescript
this.maxReconnectAttempts = 5;

if (!this.manualDisconnect && this.reconnectAttempts < this.maxReconnectAttempts) {
  this.reconnectId = setTimeout(() => {
    this.reconnectAttempts++;
    this.connect();
  }, this.reconnectDelay);  // 10 seconds
}
```

## Lookup Data Optimization

Reference data (countries, religions, occupations) is fetched once and cached forever. The sequential fetching prevents network congestion at app startup:

```typescript
const PRIORITY_ORDER = ['maritalStatuses', 'nationalities', 'religions', 'countries', ...];

const runSequence = async (index, bundle) => {
  if (index >= PRIORITY_ORDER.length) return bundle;

  await queryClient.ensureQueryData({ queryKey: ['lookup', key], queryFn: fetcher });
  // 100ms delay between each request to avoid throttling
  await new Promise(resolve => setTimeout(resolve, 100));

  return runSequence(index + 1, bundle);
};
```

## State Synchronization at Scale

The `updateGlobalProfileState` function efficiently updates all in-memory caches after an interaction, avoiding unnecessary refetches across screens:

```typescript
const updateGlobalProfileState = (targetId, newState, action) => {
  // Searches through ALL query caches for the target ID
  // Updates: matches list, activity list, profile detail, etc.
  // All these caches are updated in-memory without API calls
  const queryPatterns = [
    ['matches'], ['activity'], ['profileDetail'],
    ['interestsSent'], ['interestsReceived'],
    ['shortlistsSent'], ['profileViews'], ['blockedProfiles']
  ];
  // ... updates each cache pattern
};
```

## Bundle Size

Dependency overrides in package.json patch known vulnerabilities. The app tree-shakes unused code via Metro bundler. SVG transformer allows importing SVGs as components rather than bundling a full icon library.

## Related Documents

- [Caching Strategy](../11-performance-optimization/01-caching-strategy.md)
- [FlashList Optimization](../11-performance-optimization/02-flash-list-optimization.md)
- [Network Optimization](../11-performance-optimization/04-network-optimization.md)
- [Bundle Size Optimization](../11-performance-optimization/03-bundle-size-optimization.md)
