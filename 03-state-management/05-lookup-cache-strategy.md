# Lookup Cache Strategy

## Problem Statement

The app needs reference data (countries, religions, occupations, languages, etc.) loaded on initial startup. These datasets are:

-   Large (11+ independent lists)
-   Static (rarely change, can be cached indefinitely)
-   Needed by multiple onboarding screens simultaneously

Loading all 11+ lists at once creates a network congestion spike. The solution is a priority-sequenced fetching strategy with persistent caching.

## Priority-Sequence Fetching

```typescript
const PRIORITY_ORDER = [
  'maritalStatuses',    // High priority: needed for registration
  'nationalities',      // Medium priority
  'spokenLanguages',    // Medium priority
  'religions',          // Medium priority
  'tribesEthnicities',  // Medium priority
  'countries',          // Medium priority
  'educationLevels',    // Low priority
  'incomeRanges',       // Low priority
  'employmentTypes',    // Low priority
  'occupations',        // Low priority
  'hobbies',            // Low priority (only needed in step 6/7)
];
```

Each request is fired sequentially with a 100ms delay between to prevent:

-   Server-side rate limiting
-   Client-side network queue buildup
-   Bandwidth contention with higher-priority requests

```typescript
const runSequence = async (index, bundle) => {
  if (index >= PRIORITY_ORDER.length) {
    // All done -- persist to AsyncStorage
    await AsyncStorage.setItem(CACHE_KEY, JSON.stringify({
      timestamp: Date.now(),
      data: bundle
    }));
    return bundle;
  }

  const key = PRIORITY_ORDER[index];
  await queryClient.ensureQueryData({
    queryKey: ['lookup', key],
    queryFn: () => fetchers[key](),
    staleTime: Infinity,  // Never refetch
  });

  await new Promise(resolve => setTimeout(resolve, 100)); // Throttle
  return runSequence(index + 1, bundle);
};
```

## Dual Cache Layers

### Layer 1: TanStack Query Cache (In-Memory)

```typescript
const useLookups = () => {
  const results = useQueries({
    queries: Object.keys(LOOKUP_KEYS).map(key => ({
      queryKey: ['lookup', key],
      queryFn: () => fetchers[key](),
      staleTime: Infinity,     // Never becomes stale
      retry: 3,
    }))
  });

  // Build a flat object with all lookups + aliases
  const lookups = useMemo(() => ({
    countries: results[0].data || [],
    religions: results[2].data || [],
    // ... with aliases:
    languages: spokenLanguages,
    tribes: tribesEthnicities,
    education: educationLevels,
    income: incomeRanges,
  }), [results]);
};
```

### Layer 2: AsyncStorage Persistence

On cold start, the cache is loaded from AsyncStorage first (instant) while the priority sequence runs in the background:

```typescript
const fetchAllBaseLookups = useCallback(() => {
  return AsyncStorage.getItem(CACHE_KEY).then(cached => {
    if (cached) {
      const parsed = JSON.parse(cached);
      if (Date.now() - parsed.timestamp < CACHE_EXPIRY) {
        // Restore from cache -- instant!
        Object.keys(LOOKUP_KEYS).forEach(key => {
          queryClient.setQueryData(['lookup', key], parsed.data[key]);
        });
        return parsed.data;
      }
    }
    // Cache miss or expired -- run priority sequence
    return runSequence(0, {});
  });
}, []);
```

## Dynamic Lookups

Some lookups are dynamic -- states depend on country, cities depend on state, traditions depend on religion. These are fetched on-demand:

```typescript
const getDynamic = (key, id, serviceCall) => {
  return queryClient.fetchQuery({
    queryKey: ['lookup', key, id],
    queryFn: () => serviceCall(id),
    staleTime: 24 * 60 * 60 * 1000,  // 24 hour cache
  });
};

const getStates = (id) => getDynamic('states', id, lookupService.getStates);
const getCities = (id) => getDynamic('cities', id, lookupService.getCities);
const getTraditions = (id) => getDynamic('traditions', id, lookupService.getTraditions);
```

## Related Documents

- [TanStack Query Cache Strategy](./01-react-query-cache-strategy.md)
- [Lookup Data Fetching](../04-api-services/06-lookup-data-fetching.md)
- [Context Providers](./02-context-providers.md)
