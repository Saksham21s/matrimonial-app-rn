# Activity Hooks Architecture -- Composable Query Engine

## Hook Composition

The activity feature uses a composable hook pattern similar to the matches feed. The `useActivity` hook orchestrates queries, stats, and actions into a unified API.

```mermaid
flowchart TD
    useActivity["useActivity(category, activeKey)
    Orchestrator"]
    useActivity --> Q["useActivityQueries(categories, isFocused)
    Enables relevant infinite queries"]
    useActivity --> Stats["useActivityStats()
    Engagement tab counts"]
    useActivity --> Actions["useActivityActions()
    Interaction mutations"]
    
    Q --> Inf["useActivityInf(queryKey, fn)
    Infinite query factory (standardized)"]
    Q --> Inf2["useActivityInf(...)
    10 instances (lazy)"]
    
    Stats --> StatsQ["useQuery
    staleTime: 60s"]
    
    Actions --> ProfileInteract["useProfileInteractions()
    Shared interaction engine"]
    
    useActivity --> Compute["Memo: activityData
    Flatten pages into arrays"]
    useActivity --> Priority["usePriority
    startPrimaryTask / endPrimaryTask"]
```

## useActivity (Orchestrator)

The orchestrator accepts a `category` (string or array) and an optional `activeKey` for focus-based control:

```typescript
// From useActivity.js -- orchestrator
export const useActivity = (category = null, activeKey = null) => {
    const isFocused = useIsFocused();
    const queryClient = useQueryClient();
    
    // Normalize to array
    const activeCategories = useMemo(() => {
        if (!category) return [];
        return Array.isArray(category) ? category : [category];
    }, [category]);
    
    // Priority for loading state coordination
    const { startPrimaryTask, endPrimaryTask } = usePriority();
    
    // 1. Data Fetching -- lazy, only for active categories
    const queries = useActivityQueries(activeCategories, isFocused, activeKey);
    
    // 2. Stats (independent of category)
    const stats = useActivityStats();
    
    // 3. Data Flattening
    const activityData = useMemo(() => {
        const map = (inf, key) => {
            if (!inf?.data?.pages) return [];
            try {
                return inf.data.pages.flatMap((p) => {
                    if (!p) return [];
                    return p.items || p.results || p.data?.results || [];
                });
            } catch { return []; }
        };
        return {
            blockedProfiles: map(queries.blockedProfiles),
            shortlistsReceived: map(queries.shortlistsReceived),
            shortlistsSent: map(queries.shortlistsSent),
            contactViewsReceived: map(queries.contactViewsReceived),
            contactViewsMe: map(queries.contactViewsMe),
            connections: map(queries.connections),
            interestsReceived: map(queries.interestsReceived),
            interestsSent: map(queries.interestsSent),
            profileVisitors: map(queries.profileVisitors),
            profileVisitsMe: map(queries.profileVisitsMe)
        };
    }, [queries]);
    
    // 4. Actions
    const actions = useActivityActions();
    
    // 5. Refetch All (with optional cache reset)
    const refetchAll = useCallback((reset = false) => {
        startPrimaryTask();
        if (reset) {
            activeCategories.forEach(cat => queryClient.removeQueries({ queryKey: [`activity:${cat}`] }));
        }
        return Promise.all([
            queryClient.invalidateQueries({ queryKey: ['engagementStats'] }),
            ...activeCategories.map(cat => 
                queryClient.invalidateQueries({ queryKey: [`activity:${cat}`] })
            )
        ]).finally(() => endPrimaryTask());
    }, [queryClient, activeCategories, startPrimaryTask, endPrimaryTask]);
    
    return {
        activityData,
        engagementStats: statsQuery?.data?.data?.data || {},
        isLoading, isRefreshing,
        refetchAll,
        loadMore: (k) => { /* trigger fetchNextPage for category */ },
        isTabLoading: (k) => { /* check if specific tab is loading */ },
        hasNextPage, isFetchingNextPage,
        ...actions, // Spread all interaction actions
    };
};
```

## useActivityQueries -- Lazy Query Engine

This hook creates 10 infinite query instances but only enables those matching the active categories:

```typescript
// From useActivityQueries.js
export const useActivityQueries = (activeCategories, isFocused, activeKey) => {
    const isEnabled = (key) => isFocused &&
        Array.isArray(activeCategories) && activeCategories.includes(key) &&
        (!activeKey || activeKey === key);

    return {
        blockedProfiles: useActivityInf(['activity', 'blockedProfiles'], activityService.getBlockedProfiles, isEnabled('blockedProfiles')),
        shortlistsReceived: useActivityInf(['activity', 'shortlistsReceived'], activityService.getShortlistsReceived, isEnabled('shortlistsReceived')),
        shortlistsSent: useActivityInf(['activity', 'shortlistsSent'], activityService.getShortlistsSent, isEnabled('shortlistsSent')),
        contactViewsReceived: useActivityInf(['activity', 'contactViewsReceived'], activityService.getContactViewsReceived, isEnabled('contactViewsReceived')),
        contactViewsMe: useActivityInf(['activity', 'contactViewsMe'], activityService.getContactViewsMe, isEnabled('contactViewsMe')),
        connections: useActivityInf(['activity', 'connections'], activityService.getConnections, isEnabled('connections')),
        interestsReceived: useActivityInf(['activity', 'interestsReceived'], activityService.getInterestsReceived, isEnabled('interestsReceived')),
        interestsSent: useActivityInf(['activity', 'interestsSent'], activityService.getInterestsSent, isEnabled('interestsSent')),
        profileVisitors: useActivityInf(['activity', 'profileVisitors'], activityService.getProfileVisitors, isEnabled('profileVisitors')),
        profileVisitsMe: useActivityInf(['activity', 'profileVisitsMe'], activityService.getProfileVisitsMe, isEnabled('profileVisitsMe'))
    };
};
```

## useActivityInf -- Infinite Query Factory

Each activity category uses the same infinite query pattern, extracted into a factory hook:

```typescript
// From useActivityInf.js
export const useActivityInf = (queryKey, fn, enabled = false) => useInfiniteQuery({
    queryKey,
    queryFn: ({ pageParam = 1 }) => {
        return fn(pageParam).then(res => {
            if (!res.ok) throw res;
            return res;
        });
    },
    retry: (failureCount, error) => {
        if (error?.status === 403) return false;
        return failureCount < 2;
    },
    getNextPageParam: (lastPage) => {
        if (!lastPage?.ok) return undefined;
        const res = lastPage.data?.data;
        const next = res?.next || res?.next_page_url;
        
        if (next) {
            const match = next.match(/[?&](?:page|cursor|offset)=(\d+)/);
            if (match) {
                const nextVal = parseInt(match[1], 10);
                return next.includes('offset=') ? Math.floor(nextVal / 10) + 1 : nextVal;
            }
            if (res.current_page) return res.current_page + 1;
        }
        if (res?.current_page < res?.last_page) return res.current_page + 1;
        return undefined;
    },
    initialPageParam: 1,
    enabled,
    staleTime: 60000,
    select: (data) => ({
        ...data,
        pages: data.pages.map(page => {
            const res = page.data?.data || {};
            const results = res.results || (Array.isArray(res) ? res : []);
            return { ...page, items: results };
        }),
    }),
});
```

## useActivityActions -- Interaction Wrapper

The activity feature reuses the shared `useProfileInteractions` hook from the interaction engine. This hook wraps it and adds pending-state helpers:

```typescript
// From useActivityActions.js
export const useActivityActions = (tabLabel) => {
    const queryKey = tabLabel ? ['activity', tabLabel] : null;
    
    const {
        unblockMutation, blockMutation, acceptMutation, declineMutation,
        remindMutation, cancelInterestMutation, removeConnectionMutation,
        shortlistMutation, removeShortlistMutation, interestMutation
    } = useProfileInteractions({ targetQueryKey: queryKey });

    // Helper: check if a mutation is pending for a specific profile ID
    const isPendingFor = (mutation, id) => {
        if (!mutation.isPending) return false;
        const vars = mutation.variables;
        if (!vars) return false;
        const targetId = typeof vars === 'object' ? (
            vars.candidate_id || vars.id || vars.profileId || 
            vars.interestId || vars.shortlist_id || vars.blocked_id || 
            vars.block_id || vars.profile?.id || vars.candidate?.id
        ) : vars;
        return String(targetId) === String(id);
    };

    return useMemo(() => ({
        unblockRequest: unblockMutation.mutate,
        blockRequest: blockMutation.mutate,
        acceptInterestRequest: acceptMutation.mutate,
        declineInterestRequest: declineMutation.mutate,
        remindInterestRequest: remindMutation.mutate,
        deleteInterestRequest: cancelInterestMutation.mutate,
        removeConnectionRequest: removeConnectionMutation.mutate,
        shortlistRequest: shortlistMutation.mutate,
        unshortlistRequest: removeShortlistMutation.mutate,
        sendInterestRequest: interestMutation.mutate,
        
        // Per-ID pending helpers for loading state UI
        isUnblocking: (id) => isPendingFor(unblockMutation, id),
        isAccepting: (id) => isPendingFor(acceptMutation, id),
        isDeclining: (id) => isPendingFor(declineMutation, id),
        isInterestPending: (id) => isPendingFor(interestMutation, id),
        // ... etc
    }), [/* deps */]);
};
```

## useActivityStats -- Engagement Counts

```typescript
// From useActivityStats.js -- complete stats hook
export const useActivityStats = () => {
    const statsQ = useQuery({
        queryKey: ['engagementStats'],
        queryFn: activityService.getEngagementStats,
        staleTime: 60000,
    });

    const counts = useMemo(() => { /* compute counts from API response */ }, [statsQ.data]);
    const totalCount = useMemo(() => Object.values(counts).reduce((a, b) => Number(a || 0) + Number(b || 0), 0), [counts]);

    return { activityCounts: counts, totalActivityCount: totalCount, statsQuery: statsQ, isStatsLoading: statsQ.isLoading, refetchStats: statsQ.refetch };
};
```

## Activity Tabs Component

```typescript
// From ActivityTabs.js -- tab bar with counts
const ActivityTabs = ({ activeCategory, setActiveCategory, stats }) => {
    const tabs = [
        { key: 'profileViews', label: 'Views', count: stats.profileViews },
        { key: 'interests', label: 'Interests', count: stats.interests },
        { key: 'shortlisted', label: 'Saved', count: stats.shortlisted },
        { key: 'connections', label: 'Matches', count: stats.connections },
        { key: 'blocked', label: 'Blocked', count: stats.blocked },
    ];
    
    return <ScrollableTabBar tabs={tabs} activeTab={activeCategory} onTabPress={setActiveCategory} />;
};
```

## Lessons Learned

### 1. The `select` Field Avoids Repetitive Flattening

Without the `select` function in `useActivityInf`, every consumer would need to flatten paginated data (`pages.map(p => p.data?.data?.results)`). By adding `select`, each query returns a clean structure where `page.items` contains the results array. This simplifies the `useActivity` orchestrator's `activityData` computation.

### 2. Per-ID Pending States Prevent Loading on All Items

The `isPendingFor` helper checks mutation variables against a specific ID. This means only the affected profile card shows a loading state, not all cards in the list. Without this, all "Accept" buttons in the Interests tab would show a spinner when one request is in flight.

### 3. Tab Badge Counts Need Careful Aggregation

The `useActivityStats` hook returns counts from the backend. Some counts must be combined (e.g., `shortlist_sent_count + shortlist_received_count` for the "Saved" tab badge). This aggregation logic must match what the tab component expects, or the counts will be misleading.

## Related Documents

- [Activity Overview](./01-overview.md) -- Feature overview and data sources
- [Profile Interactions](../01-matches-feed/03-profile-interactions.md) -- Shared interaction engine
- [Priority Task System](../../08-hooks-and-patterns/02-priority-task-system.md) -- Loading state coordination
- [Custom Hooks Overview](../../08-hooks-and-patterns/01-custom-hooks-overview.md) -- Composable hook pattern
