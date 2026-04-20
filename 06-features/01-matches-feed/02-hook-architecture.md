# Matches Hook Architecture -- The Orchestrator Pattern

## Why This Architecture

The matches feature was originally written as a single 300+ line hook. It was:
-   Impossible to test (every test needed to mock the entire world)
-   Hard to reason about (data fetching mixed with state computation mixed with UI logic)
-   A merge conflict magnet (every change touched the same file)

The solution was to split it into four focused hooks, each with a single responsibility. This pattern became the template for all feature hooks in the app. See [Custom Hooks Overview](../../08-hooks-and-patterns/01-custom-hooks-overview.md) for the general philosophy.

## The Four Sub-Hooks

```mermaid
flowchart LR
    subgraph Orchestrator["useMatches Orchestrator"]
        direction TB
        SM["useState\nactiveTab, filterCount"]
    end

    subgraph Hooks["Sub-Hooks"]
        Q[useMatchesQuery\nTanStack Query + pagination]
        D[useMatchesData\nNormalization + dedup]
        A[useMatchesActions\nProfile interaction mutations]
        L[useMatchesLifecycle\nModals + mode logic + timers]
    end

    Orchestrator --> Q
    Orchestrator --> D
    Orchestrator --> A
    Orchestrator --> L

    Q --> D
    D --> Orchestrator
    A --> Orchestrator
    L --> Orchestrator
```

### 1. useMatchesQuery -- Pure Data Fetching

Sets up TanStack Query infrastructure with zero data transformation:

```typescript
const useMatchesQuery = (activeTab, matchesFilterQuery) => {
  const profilesQ = useInfiniteQuery({
    queryKey: ['matches', activeTab, matchesFilterQuery],
    queryFn: ({ pageParam = null, signal }) =>
      matchesService.getMatches(pageParam, PAGE_SIZE, matchesFilterQuery, signal),
    getNextPageParam: (lastPage) => lastPage.data?.data?.next_cursor || undefined,
    staleTime: 5 * 60 * 1000,
    gcTime: 24 * 60 * 60 * 1000,
  });

  const statsQuery = useQuery({
    queryKey: queryKeys.matches.stats(),
    queryFn: ({ signal }) => matchesService.getEngagementStats(signal),
    staleTime: 5 * 60 * 1000,
  });

  return { profilesQ, statsQuery };
};
```

Key decisions:
-   `staleTime: 5min` reduces API calls when users switch tabs. See [TanStack Query Strategy](../../03-state-management/01-react-query-cache-strategy.md).
-   Signal propagation enables TanStack Query to cancel in-flight requests on unmount. See [API Client Architecture](../../04-api-services/01-api-client-architecture.md).
-   Cursor-based pagination prevents duplicates. See [Scalability Considerations](../../01-architecture/06-scalability-considerations.md).

### 2. useMatchesData -- Pure Data Transformation

Normalizes raw API responses into consistent shapes:

```typescript
const useMatchesData = (profilesQ, activeTab, matchesFilterQuery) => {
  const matches = useMemo(() => {
    const allProfiles = profilesQ.data?.pages?.flatMap(page =>
      page.items || page.data?.data?.results || []
    ) || [];

    const seen = new Set();
    const unique = [];

    for (const item of allProfiles) {
      const raw = item.profile || item.candidate || item;
      const id = raw.id || raw.candidate_id;
      if (id && !seen.has(id)) {
        seen.add(id);
        unique.push(normalizeProfile(item, { activeTab }));
      }
    }
    return unique;
  }, [profilesQ.data?.pages, activeTab]);

  const filterResults = useMemo(() => {
    if (!matchesFilterQuery) return [];
    return matches.filter(m =>
      `${m.first_name} ${m.last_name}`.toLowerCase()
        .includes(matchesFilterQuery.toLowerCase())
    );
  }, [matches, matchesFilterQuery]);

  return { matches, filterResults };
};
```

See [Profile Interactions](./03-profile-interactions.md) for the `normalizeProfile` function that handles multiple API response shapes.

### 3. useMatchesActions -- User Interaction Mutations

Creates all mutation hooks using the shared [Interaction Engine](../../08-hooks-and-patterns/04-profile-interaction-engine.md):

```typescript
const useMatchesActions = ({ activeTab, matchesFilterQuery, matches }) => {
  const {
    interestMutation, shortlistMutation, blockMutation,
    unblockMutation, remindMutation, cancelInterestMutation,
    removeShortlistMutation, acceptInterestMutation, declineInterestMutation,
  } = useProfileInteractions({
    targetQueryKey: ['matches', activeTab, matchesFilterQuery],
  });

  return {
    interestMutation, shortlistMutation, blockMutation,
    unblockMutation, remindMutation, cancelInterestMutation,
    removeShortlistMutation, acceptInterestMutation, declineInterestMutation,
  };
};
```

### 4. useMatchesLifecycle -- Side Effects & Coordination

Handles everything that isn't data or actions -- modals, mode logic, timers:

```typescript
const useMatchesLifecycle = (profilesQ, queryClient, navigation, route, setters) => {
  const [showSuccessModal, setShowSuccessModal] = useState(false);
  const isMounted = useRef(true);

  const handleModeLogic = useCallback((modeFromApi) => {
    if (modeFromApi === 'A') {
      // Show setup banner, don't load matches yet
    } else {
      setters.setModeASatisfied(true);
    }
  }, []);

  // 1-second delay for success modal animation
  useEffect(() => {
    if (refreshTrigger > 0) {
      setters.setModeASatisfied(true);
      setShowSuccessModal(true);
      setTimeout(() => {
        if (isMounted.current) manualRefetch();
      }, 1000);
    }
  }, [refreshTrigger]);

  useEffect(() => { return () => { isMounted.current = false; }; }, []);

  return { showSuccessModal, setShowSuccessModal, manualRefetch, handleModeLogic, isMounted };
};
```

## Interaction States -- Per-Card Loading

Each profile card needs its own loading indicator. Without `interactionStates`, pressing "Send Interest" would show a spinner on ALL cards:

```typescript
interactionStates: {
  isInteracting: boolean;
  isInterestPending: (id: string) => boolean;
  isShortlistPending: (id: string) => boolean;
  isBlockPending: boolean;
  // ...
}
```

The key pattern: `isInterestPending` checks the mutation's `variables` to determine if this specific profile is the one being interacted with:

```typescript
isInterestPending: (id) => {
  if (!actions.interestMutation.isPending) return false;
  const vars = actions.interestMutation.variables;
  const targetId = typeof vars === 'object' ? (vars.candidate_id || vars.id) : vars;
  return String(targetId) === String(id);
}
```

## Complete Return Interface

```typescript
interface UseMatchesReturn {
  activeTab: string;
  setActiveTab: (tab: string) => void;
  data: {
    matches: NormalizedProfile[];
    filterResults: NormalizedProfile[];
    totalResults: number;
    filterCount: number;
    mode: 'A' | 'B';
    engagementStats: Record<string, unknown>;
  };
  status: {
    isLoading: boolean;
    isRefreshing: boolean;
    isFetchingNextPage: boolean;
    hasNextPage: boolean;
    isError: boolean;
    error: string;
    showSuccessModal: boolean;
    refetch: () => Promise<void>;
  };
  actions: {
    refetch: () => void;
    loadMoreMatches: () => void;
    handleInterestPress: (params) => void;
    handleShortlistPress: (params) => void;
    handleBlockProfile: (params) => Promise<void>;
    handleUnblock: (params) => void;
    handleCancelInterest: (id) => void;
    handleAcceptInterest: (id) => void;
    handleDeclineInterest: (id) => void;
    handleClearFilters: () => void;
  };
  interactionStates: {
    isInteracting: boolean;
    isInterestPending: (id: string) => boolean;
    isShortlistPending: (id: string) => boolean;
    isRemindPending: (id: string) => boolean;
    isAcceptPending: (id: string) => boolean;
    isDeclinePending: (id: string) => boolean;
    isBlockPending: boolean;
    isUnblockPending: boolean;
    unblockPendingId: string | null;
  };
}
```

## Lessons Learned

1.  **State colocation matters**: `activeTab` lives in `useMatches` (the orchestrator), not in a context. If it lived in context, every component would re-render when the tab changes.
2.  **Always deduplicate paginated data**: Server pages can overlap. A profile might appear on page 1 and page 2. Without Set-based dedup, users see duplicates.
3.  **Memoize action handlers**: Without `useMemo` on `combinedActions`, every render creates new function references, causing all MatchCard children to re-render.
4.  **isMounted ref prevents React warnings**: The 1000ms timeout can fire after navigation away. Without the ref guard, React logs "Can't perform a React state update on an unmounted component."

## Where To Go Next

-   [Matches Feed Overview](./01-overview.md) -- The big picture
-   [Profile Interactions](./03-profile-interactions.md) -- All 10 interaction types with state management
-   [Cache Synchronization](./04-cache-synchronization.md) -- Cross-screen cache updates
-   [Custom Hooks Overview](../../08-hooks-and-patterns/01-custom-hooks-overview.md) -- General hook philosophy
-   [Interaction Engine](../../08-hooks-and-patterns/04-profile-interaction-engine.md) -- The reusable mutation factory
