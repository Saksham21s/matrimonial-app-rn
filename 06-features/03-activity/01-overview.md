# Activity Feature -- Aggregated Engagement Feed

## Why This Feature Exists

The activity feature is a centralized hub where users see all engagement with their profile. Unlike the matches feed (which shows suggested profiles), activity shows who has interacted with YOU:

- **Profile Views** -- Who looked at your profile
- **Interests** -- Who sent/requested interest and who you've shown interest in
- **Shortlists** -- Profiles you've bookmarked (or bookmarked you)
- **Connections** -- Mutual connections (accepted interests)
- **Blocked Profiles** -- Users you've blocked

Each category is a separate tab within the Activity screen, with its own infinite query, but all sharing the same interaction engine for actions (accept, decline, block, unblock, shortlist, message).

## Architecture

```mermaid
flowchart TD
    subgraph Screens["Screens"]
        Activity["Activity Screen
        Tab selector + list display"]
    end

    subgraph Components["Components"]
        ActivityTabs["ActivityTabs
        Scrollable tab bar with counts"]
        ActivityList["ActivityListBase
        PaginatedFlashList wrapper"]
        ActivityItem["ActivityItem
        Profile card with action buttons"]
        ActivityModals["ActivityModals
        Confirmation dialogs"]
    end

    subgraph Hooks["Hooks"]
        useActivity["useActivity
        Orchestrator"]
        useActivityQ["useActivityQueries
        10 infinite queries (lazy)"]
        useActivityInf["useActivityInf
        Infinite query factory"]
        useActivityStats["useActivityStats
        Engagement counts"]
        useActivityActions["useActivityActions
        Interaction mutations"]
    end

    subgraph Shared["Shared"]
        useProfileInteractions["useProfileInteractions
        Shared interaction engine"]
        PaginatedFlashList["PaginatedFlashList
        Reusable list component"]
        normalizeProfile["normalizeProfile
        Profile state normalization"]
    end

    Activity --> ActivityTabs
    Activity --> ActivityList
    Activity --> useActivity
    useActivity --> useActivityQ
    useActivity --> useActivityStats
    useActivity --> useActivityActions
    useActivityQ --> useActivityInf
    useActivityActions --> useProfileInteractions
    ActivityList --> PaginatedFlashList
    ActivityItem --> normalizeProfile
```

## Key Screens

| Screen | Route | Purpose |
|--------|-------|---------|
| Activity | `Activity` | Main tabbed activity screen |
| ProfileViews | `ProfileViews` | Who viewed my profile |
| Interest | `Interest` | Interests sent/received management |
| Connections | `Connections` | Mutual connections list |
| Shortlisted | `Shortlisted` | Bookmarked profiles |
| BlockedProfiles | `BlockedProfiles` | Blocked users list |
| ContactViews | `ContactViews` | Contact information views |

## Activity Categories & Data Sources

| Tab | Service Method | API Endpoint | Purpose |
|-----|---------------|--------------|---------|
| Profile Views | `activityService.getProfileVisitors` | `GET /profiles/visitors` | Who viewed my profile |
| Profile Views (Me) | `activityService.getProfileVisitsMe` | `GET /profiles/visits/me` | Who I viewed |
| Interests Received | `activityService.getInterestsReceived` | `GET /interests/received` | Interests from others |
| Interests Sent | `activityService.getInterestsSent` | `GET /interests/sent` | Interests I sent |
| Shortlists Received | `activityService.getShortlistsReceived` | `GET /shortlists/received` | Who bookmarked me |
| Shortlists Sent | `activityService.getShortlistsSent` | `GET /shortlists/sent` | Who I bookmarked |
| Connections | `activityService.getConnections` | `GET /connections` | Mutual connections |
| Blocked | `activityService.getBlockedProfiles` | `GET /blocks/` | Profiles I blocked |
| Contact Views (Me) | `activityService.getContactViewsMe` | `GET /contact-views/me/` | Contact views I made |
| Contact Views (Recv) | `activityService.getContactViewsReceived` | `GET /contact-views/received/` | Who viewed my contact |

## Data Flow -- End to End

### Loading Activity Screen

1. User navigates to Activity tab
2. `useActivity` mount initializes with no active categories
3. User selects a tab (e.g., "Profile Views")
4. `activeCategories` state updates to `['profileVisitors']`
5. `useActivityQueries` enables only the queries matching the active category
6. Each category uses `useActivityInf` -- an infinite query wrapper with standardized pagination
7. Paginated data is flattened into an array via `useMemo`
8. Each profile item runs through `normalizeProfile` for state computation
9. Engagement stats are fetched independently via `useActivityStats`
10. Tab badges display counts from stats

## Activity Service API

```typescript
// From activityService.js -- all activity endpoints
export const activityService = {
    // Blocks
    getBlockedProfiles: (page, limit, signal) => 
        apiClient.get(`${MATCHES_ROUTES.blocks}?page=${page}&page_size=${limit}`, { signal }),
    unblockProfile: (id) => apiClient.delete(MATCHES_ROUTES.blockById(id)),
    blockProfile: (blockedId) => apiClient.post(MATCHES_ROUTES.blocks, { blocked_id: blockedId }),

    // Shortlists
    getShortlistsReceived: (page, limit, signal) => 
        apiClient.get(`${MATCHES_ROUTES.shortlistsReceived}?page=${page}&page_size=${limit}`, { signal }),
    getShortlistsSent: (page, limit, signal) => 
        apiClient.get(`${MATCHES_ROUTES.shortlistsSent}?page=${page}&page_size=${limit}`, { signal }),
    unshortlistProfile: (id) => apiClient.delete(MATCHES_ROUTES.shortlistById(id)),

    // Contact Views
    getContactViewsMe: (page, limit, signal) => 
        apiClient.get(`${MATCHES_ROUTES.contactViewsMe}?page=${page}&page_size=${limit}`, { signal }),
    getContactViewsReceived: (page, limit, signal) => 
        apiClient.get(`${MATCHES_ROUTES.contactViewsReceived}?page=${page}&page_size=${limit}`, { signal }),

    // Connections
    getConnections: (page, limit, signal) => 
        apiClient.get(`${MATCHES_ROUTES.connections}?page=${page}&page_size=${limit}`, { signal }),
    removeConnection: (id) => apiClient.delete(MATCHES_ROUTES.connectionById(id)),

    // Interests
    getInterestsReceived: (page, limit, signal) => 
        apiClient.get(`${MATCHES_ROUTES.interestsReceived}?page=${page}&page_size=${limit}`, { signal }),
    getInterestsSent: (page, limit, signal) => 
        apiClient.get(`${MATCHES_ROUTES.interestsSent}?page=${page}&page_size=${limit}`, { signal }),
    handleInterestAction: (id, action) => apiClient.patch(MATCHES_ROUTES.interestAction(id), { action }),
    remindInterest: (id) => apiClient.post(MATCHES_ROUTES.interestRemind(id)),
    deleteInterest: (id) => apiClient.delete(MATCHES_ROUTES.interestAction(id)),

    // Profile Visits
    getProfileVisitors: (page, limit, signal) => 
        apiClient.get(`${MATCHES_ROUTES.profileVisitors}?page=${page}&page_size=${limit}`, { signal }),
    getProfileVisitsMe: (page, limit, signal) => 
        apiClient.get(`${MATCHES_ROUTES.profileVisitsMe}?page=${page}&page_size=${limit}`, { signal }),

    // Engagement Stats
    getEngagementStats: (signal) => apiClient.get(MATCHES_ROUTES.engagementStats, { signal })
};
```

## Engagement Stats

The stats query provides badge counts for each tab. It refreshes every 60 seconds:

```typescript
// From useActivityStats.js
export const useActivityStats = () => {
    const statsQ = useQuery({
        queryKey: ['engagementStats'],
        queryFn: activityService.getEngagementStats,
        staleTime: 60000,
    });

    const counts = useMemo(() => {
        const d = statsQ.data?.data?.data || statsQ.data?.data;
        if (d) {
            return {
                blocked: d.blocks_count || 0,
                shortlisted: (d.shortlist_sent_count || 0) + (d.shortlist_received_count || 0),
                profileViews: (d.profile_visitors_count || 0) + (d.profile_visits_count || 0),
                contactViews: (d.contact_views_received_count || 0) + (d.contact_views_me_count || 0),
                connections: d.connections_count || 0,
                interests: (d.interest_received_count || 0) + (d.interest_sent_count || 0),
            };
        }
        return { blocked: 0, shortlisted: 0, profileViews: 0, contactViews: 0, connections: 0, interests: 0 };
    }, [statsQ.data]);

    return { activityCounts: counts, totalActivityCount: ..., statsQuery: statsQ, ... };
};
```

## Lessons Learned

### 1. Lazy Query Initialization Prevents 10 Simultaneous API Calls

The original implementation fetched ALL 10 activity categories on mount, causing 10 simultaneous API requests. This overloaded the network and degraded performance.

**Solution**: `useActivityQueries` only enables queries matching the `activeCategories` array. The `isEnabled` function checks if the current category is in `activeCategories` AND matches the `activeKey` (for focused screens):

```typescript
const isEnabled = (key) => isFocused &&
    Array.isArray(activeCategories) && activeCategories.includes(key) &&
    (!activeKey || activeKey === key);
```

### 2. Infinite Query Pagination Parsing Is Fragile

Different API endpoints return pagination data in different formats. Some use `next` (URL), some use `next_page_url`, some use `current_page` + `last_page`. The `useActivityInf` hook handles all variations:

```typescript
getNextPageParam: (lastPage) => {
    if (!lastPage?.ok) return undefined;
    const res = lastPage.data?.data;
    const next = res?.next || res?.next_page_url;
    
    if (next) {
        const match = next.match(/[?&](?:page|cursor|offset)=(\d+)/);
        if (match) return parseInt(match[1], 10);
    }
    if (res?.current_page < res?.last_page) return res.current_page + 1;
    return undefined;
}
```

### 3. Error Boundary for 403 (Forbidden) Responses

Some activity endpoints return 403 if the user's profile is not complete or if they haven't accepted terms. The `useActivityInf` factory retries 2 times but skips retry on 403:

```typescript
retry: (failureCount, error) => {
    if (error?.status === 403) return false; // Don't retry forbidden
    return failureCount < 2;
}
```

### 4. Priority Context Prevents Conflict with Primary Loading

Activity can load data when the matches feed is also loading. The priority system prevents both from showing the loading spinner simultaneously:

```typescript
useEffect(() => {
    if (isAnyCategoryLoading) startPrimaryTask();
    else endPrimaryTask();
    return () => endPrimaryTask();
}, [isAnyCategoryLoading, startPrimaryTask, endPrimaryTask]);
```

## Related Documents

- [Activity Hooks Architecture](./02-activity-hooks-architecture.md) -- Detailed hook composition and query patterns
- [Matches Feed Overview](../01-matches-feed/01-overview.md) -- Shared interaction patterns
- [Profile Interactions](../01-matches-feed/03-profile-interactions.md) -- Shared interaction engine
- [Priority Task System](../../08-hooks-and-patterns/02-priority-task-system.md) -- Loading state coordination
- [PaginatedFlashList](../../05-component-library/02-flash-list-optimization.md) -- Paginated list component
