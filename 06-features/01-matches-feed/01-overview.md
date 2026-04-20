# Matches Feed -- Complete Discovery Engine

## Why This Feature Exists

The matches feed is the heart of the application. It is the first screen users see after authentication, and it drives all core engagement metrics: profile views, interest exchanges, shortlists, and ultimately connections. Poor performance here means users churn. Complex state here means bugs cascade everywhere.

The feed must handle:
-   Thousands of profiles rendered smoothly in an infinite-scrolling list
-   Real-time state changes (interest sent, shortlisted, blocked) reflected instantly across multiple screens
-   Two matching modes (Mode A with preferences, Mode B without)
-   Multiple data sources (API feed, engagement stats, interaction history)
-   Optimistic updates with rollback on failure
-   Pull-to-refresh and pagination without losing scroll position

Every architectural decision described below exists because simpler approaches failed at one or more of these requirements.

## Architecture Diagram

```mermaid
flowchart TD
    subgraph Screens["Screens (Presentation Layer)"]
        Matches["Matches Screen"]
        ProfileDetails["Profile Details\n<small>Separate hook, same pattern</small>"]
        Filter["Filter Screen"]
    end

    subgraph Orchestrator["Orchestrator Hook"]
        useMatches["useMatches()\n<small>Composes 4 sub-hooks</small>"]
    end

    subgraph SubHooks["Sub-Hooks (Business Logic)"]
        Q[useMatchesQuery\n<small>TanStack Query + pagination</small>]
        D[useMatchesData\n<small>Normalization + dedup</small>]
        A[useMatchesActions\n<small>Mutations + cache sync</small>]
        L[useMatchesLifecycle\n<small>Side effects + modals</small>]
    end

    subgraph Services["Services (Network Layer)"]
        MS[matchesService\n<small>API call wrappers</small>]
    end

    subgraph Caches["Cache Layer"]
        QC[QueryClient Cache\n<small>In-memory query cache</small>]
        GS[Global Cache Sync\n<small>Cross-screen state sync</small>]
    end

    Matches --> useMatches
    ProfileDetails --> useProfileDetails
    useMatches --> Q
    useMatches --> D
    useMatches --> A
    useMatches --> L
    Q --> MS
    A --> MS
    A --> GS
    GS --> QC
```

## Key Screens

| Screen | Route | What It Does | Key Hook |
|--------|-------|-------------|----------|
| Matches | `Matches` | Infinite-scrolling feed of profile cards with pull-to-refresh | `useMatches` |
| ProfileDetails | `ProfileDetails` | Full profile view with photo gallery, info sections, and interaction buttons | `useProfileDetails` |
| Filter | `Filter` | Inline filter/sort controls for narrowing the feed | `useFilter` |
| ActionSuccess | `ActionSuccess` | Post-interaction confirmation (e.g., "Interest Sent!") | None (static) |
| ReportReason | `ReportReason` | Form to submit a profile report with reason + description | `matchesService.reportProfile` |

## Data Flow -- End to End

### When the Matches Screen Mounts

1.  Screen calls `useMatches('all')`
2.  `useMatches` calls `useMatchesQuery` which creates a `useInfiniteQuery` with key `['matches', 'all', '']`
3.  TanStack Query checks its cache for this key
    -   If cached and fresh (< 5 min old): returns immediately
    -   If cached but stale: returns immediately, then refetches in background
    -   If not cached: fetches from API
4.  `useMatchesData` processes the raw API response:
    -   Normalizes each profile to a consistent shape (handles multiple API formats)
    -   Deduplicates profiles across pages (same profile in multiple pages)
    -   Computes interaction states (isInterestSent, isBlocked, isConnected)
5.  `useMatches` returns `{ data, status, actions }` to the screen
6.  Screen renders the `PaginatedFlashList` with normalized data
7.  When user scrolls to 70%, `onLoadMore` triggers `fetchNextPage`

### When User Sends Interest

1.  User taps "Send Interest" on a MatchCard
2.  `useMatchesActions.handleInterestPress` calls `interestMutation.mutate(candidate)`
3.  `createProfileMutation.onMutate` runs:
    -   Cancels in-flight queries for matches/activity (prevents race conditions)
    -   Calls `updateGlobalProfileState(candidateId, { interest_sent: true, interest_id: 'pending' })`
    -   This instantly updates ALL caches that contain this profile
    -   Shows optimistic toast "Interest sent to {name}"
4.  API call fires: `matchesService.sendInterest(receiverId)`
5.  On success:
    -   If the API returns an interest ID, replaces the optimistic `'pending'` ID
    -   Invalidates related queries (`engagementStats`, `matches`) for eventual reconciliation
    -   If action is `accept`, also loads active matches in chat
6.  On error:
    -   Rolls back the optimistic update (restores previous cache state)
    -   Shows error toast with the server error message

This entire sequence happens in under 100ms for the optimistic update, making the UI feel instant.

## The Composable Hook Pattern

The matches feature introduced a pattern used throughout the app: **the orchestrator hook**. Instead of one giant hook doing everything, `useMatches` composes four focused sub-hooks:

```typescript
const useMatches = (initialTab = 'all') => {
  // 1. Local UI state (not persisted, screen-only)
  const [activeTab, setActiveTab] = useState(initialTab);
  const [filterCount, setFilterCount] = useState(0);

  // 2. Data fetching (TanStack Query)
  const { profilesQ, statsQuery } = useMatchesQuery(activeTab, matchesFilterQuery);

  // 3. Data processing (pure transformations)
  const { matches, filterResults } = useMatchesData(profilesQ, activeTab, matchesFilterQuery);

  // 4. Side effects and lifecycle
  const { showSuccessModal, manualRefetch, handleModeLogic } =
    useMatchesLifecycle(profilesQ, ...);

  // 5. User actions (mutations with cache sync)
  const actions = useMatchesActions({ activeTab, matches });

  return { activeTab, data, status, actions, interactionStates };
};
```

### Why Four Hooks Instead of One?

| Concern | If One Hook | With Four Hooks |
|---------|-------------|-----------------|
| Testing | Must mock entire matches feature | Test each sub-hook independently |
| Reusability | Cannot reuse query logic elsewhere | `useMatchesQuery` pattern reused in activity |
| Readability | 200+ lines of mixed concerns | Each hook is ~50 lines with single concern |
| Team ownership | One developer owns the whole file | Separate hooks for query/data/actions/lifecycle |

## Performance Considerations

-   **FlashList** with `estimatedItemSize=300` and `drawDistance=3000` for smooth scrolling on modern devices. See [FlashList Optimization](../../11-performance-optimization/02-flash-list-optimization.md) for detailed configuration.
-   **React.memo** on MatchCard prevents re-rendering unchanged cards
-   **useCallback** on all action handlers passed to children
-   **Optimistic updates** prevent loading spinners during interactions
-   **Selective cache invalidation** invalidates only affected query keys, not everything

## Lessons Learned (Gotchas)

1.  **Race condition on fast tab switches**: When a user rapidly switches between tabs, multiple `infiniteQuery` instances fire. Solution: `cancelQueries` in `onMutate` cancels in-flight operations before optimistically updating.
2.  **Profile deduplication is critical**: The same profile can appear in multiple pages or even the same page. Without `Set`-based dedup in `useMatchesData`, users see duplicate cards.
3.  **Mode A to Mode B transition timing**: When preferences are saved, there is a 1-second delay before refetch to let the success modal animate in. If the refetch happens too fast, the modal never shows.
4.  **Cache invalidation cascade**: Invalidating `['matches']` triggers refetches across all tabs. Always use `['matches', specificTab, specificFilter]` for targeted invalidation.

## Where To Go Next

-   [Hook Architecture](./02-hook-architecture.md) -- Deep dive into the 4 sub-hook system
-   [Profile Interactions](./03-profile-interactions.md) -- All 10 interaction types with state management
-   [Cache Synchronization](./04-cache-synchronization.md) -- How `updateGlobalProfileState` keeps caches in sync
-   [Matching Modes](./05-matching-modes.md) -- Mode A/B logic with preference fulfillment flow
-   [Interaction Engine](../../08-hooks-and-patterns/04-profile-interaction-engine.md) -- The reusable mutation factory
-   [TanStack Query Cache Strategy](../../03-state-management/01-react-query-cache-strategy.md) -- Foundational caching concepts
