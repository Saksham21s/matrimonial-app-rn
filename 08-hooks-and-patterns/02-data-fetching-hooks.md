# Data Fetching Hooks -- The TanStack Query Pattern

## Why Data Fetching Needs a Pattern

Every screen in a social app fetches data. Without a consistent pattern, you end up with:
- Inconsistent loading states (some screens use `useState`, others use Redux)
- No caching (every screen re-fetches on mount)
- No pagination (loading all data at once)
- No cancellation (in-flight requests compete with new ones)
- Race conditions (fast tab switches show wrong data)

TanStack Query solves all of these. It provides:
- Automatic caching with configurable stale times
- Background refetching (stale-while-revalidate)
- Request deduplication (one request per query key)
- Automatic cancellation (cancel in-flight on new request)
- Pagination support (useInfiniteQuery)
- Optimistic updates with rollback

## The Query Pattern

Every data-fetching hook follows the same structure:

```mermaid
flowchart TD
    Component["Component mounts"] --> Hook["useCustomQuery() called"]
    Hook --> Cache{Query key exists\nin cache?"}
    
    Cache -->|"No"| Fetch["Fetch from API\n(queryFn)"]
    Cache -->|"Yes, fresh"| ReturnCached["Return cached data\nNo fetch needed"]
    Cache -->|"Yes, stale"| ReturnCached["Return cached data\n+ background refetch"]
    
    Fetch --> StoreCache["Store in cache\nwith staleTime setting"]
    StoreCache --> ReturnData["Return { data, isLoading, error }"]
    ReturnCached --> Render["Component renders"]
```

```javascript
const useEntityData = (id, options = {}) => {
  return useQuery({
    queryKey: ['entity', id],         // Unique cache key
    queryFn: ({ signal }) => entityService.getEntity(id, signal),  // Fetch function
    enabled: !!id,                     // Don't fetch without ID
    staleTime: 5 * 60 * 1000,         // 5 minutes before refetch
    gcTime: 10 * 60 * 1000,           // 10 minutes before garbage collection
    select: (data) => transformData(data),  // Optional transformation
    ...options,                        // Allow overriding
  });
};
```

## The Infinite Query Pattern

For paginated lists like matches, activity, and messages:

```javascript
const useInfiniteData = (filters) => {
  return useInfiniteQuery({
    queryKey: ['list', 'items', filters],
    queryFn: ({ pageParam = null, signal }) =>
      apiService.getItems(pageParam, 20, filters, signal),  // Cursor, limit, filters
    getNextPageParam: (lastPage) => {
      // Parse next cursor/page from response
      return lastPage.data?.data?.next_cursor || undefined;
    },
    staleTime: 5 * 60 * 1000,
  });
};
```

**How infinite queries work:**

1. First call: `queryFn({ pageParam: null })` -- fetches page 1
2. `getNextPageParam` extracts the cursor for page 2
3. User scrolls to bottom: `fetchNextPage()` called
4. Second call: `queryFn({ pageParam: cursor })` -- fetches page 2
5. Continue until `getNextPageParam` returns `undefined`

## Query Key Strategy

Query keys are the most important decision in TanStack Query. They must be:

1. **Unique enough** to avoid collisions
2. **Consistent enough** to enable cache invalidation
3. **Granular enough** to avoid unnecessary refetches

```javascript
// Good query key structure
['entity', id]           // Single entity
['list', type, filters]  // Paginated list
['stats']                // Dashboard stats
['chat', 'conversations'] // Chat data
['chat', 'messages', conversationId] // Chat messages
```

**Query key precedence (most specific to least specific):**

| Key | What It Invalidates |
|-----|-------------------|
| `['matches', 'all', '']` | Only the 'all' tab with no filter |
| `['matches', 'all']` | All 'all' tab queries with any filter |
| `['matches']` | All matches queries across all tabs |
| `queryKeys.chat.all()` | All chat data |

## Selector Pattern

Transform data at the query level, not in the component:

```javascript
// In the hook -- data is transformed before returning
const conversationsQuery = useQuery({
  queryKey: ['chat', 'conversations'],
  queryFn: () => chatService.getConversations(),
  select: (response) => {
    if (!response?.ok) return [];
    return (response.data?.data?.results || []).map(c => ({
      ...c,
      name: [c.participant?.first_name, c.participant?.last_name]
        .filter(Boolean).join(' '),
      avatar: c.participant?.avatar,
    }));
  },
});
```

**Why use select instead of transforming in the component?**
- Select runs only when data changes (memoized by TanStack Query)
- Component receives clean data, no transformation logic needed
- Structural sharing prevents unnecessary re-renders (same data shape = same reference)
- Testing is simpler -- test the select function separately

## Enabled Conditions

Wait for dependencies before fetching:

```javascript
const useProfileDetail = (profileId, isActive) => {
  return useQuery({
    queryKey: ['profileDetail', profileId],
    queryFn: () => matchesService.getProfileDetail(profileId),
    enabled: !!profileId && !!isActive,
    // Both conditions must be truthy before the fetch runs
  });
};
```

**Common enabled conditions:**

| Condition | Use Case |
|-----------|----------|
| `!!id` | Entity detail page (wait for ID param) |
| `!!isAuthenticated` | Protected data (wait for login) |
| `isFocused` | Tab data (only fetch when tab is active) |
| `!!userId && !!isActive` | Multi-dependency (both needed) |
| `enabled = false` | Manual fetch only (trigger with refetch) |

## Cancellation with AbortSignal

TanStack Query passes an `AbortSignal` to every `queryFn`. Pass it to your API client:

```javascript
// In the hook
queryFn: ({ signal }) => apiClient.get('/api/data', { signal })

// In the API client
apiClient.get = (url, options = {}) => {
  return fetch(url, {
    ...options,
    signal: options.signal,  // Pass through to fetch
  });
};
```

**When cancellation happens automatically:**
- Component unmounts before API responds
- Query key changes (user navigates to different entity)
- New query with same key starts (cancels previous)
- Stale query refetch is abandoned

## Mutation Patterns

For write operations (create, update, delete):

```javascript
const useCreateEntity = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (data) => apiService.createEntity(data),
    onSuccess: () => {
      // Invalidate related queries to trigger refetch
      queryClient.invalidateQueries({ queryKey: ['entity', 'list'] });
    },
    onError: (error) => {
      // Handle error (show toast, etc.)
    },
  });
};
```

## Data Flow Summary

```mermaid
flowchart LR
    subgraph Component["Component"]
        Render["Renders data\nfrom hook"]
        Action["User action\ncalls mutation"]
    end

    subgraph Hook["Custom Hook"]
        Query["useQuery\nRead data"]
        Mutation["useMutation\nWrite data"]
    end

    subgraph Cache["TanStack Query Cache"]
        CacheStore["In-memory cache\nKey-value store"]
    end

    subgraph API["API Layer"]
        Fetch["Fetch request\nWith signal"]
    end

    Component --> Hook
    Query --> CacheStore
    CacheStore --> Fetch
    Mutation --> Fetch
    Fetch --> CacheStore
    CacheStore --> Component
```

## Common Mistakes

1. **Using staleTime: 0 everywhere** -- This refetches on every component mount, defeating caching. Set meaningful stale times (5-30 minutes) for data that changes rarely.

2. **Invalidating too broadly** -- `queryClient.invalidateQueries()` with no key invalidates EVERYTHING. Always specify a query key to limit the invalidation scope.

3. **Not handling loading vs fetching** -- `isLoading` (first time, no data) and `isFetching` (background refetch) are different. Show skeletons for `isLoading`, do nothing for `isFetching`.

4. **Forgetting gcTime** -- Old query data persists in memory until `gcTime` expires. For large datasets, set a reasonable gcTime (10-30 minutes) to avoid memory bloat.

## Where To Go Next

- [Form Handling Hooks](./03-form-handling-hooks.md) -- Form-specific data patterns
- [TanStack Query Cache Strategy](../03-state-management/01-react-query-cache-strategy.md) -- Deeper cache configuration
- [API Client Architecture](../04-api-services/01-api-client-architecture.md) -- The fetch layer under queries
