# Cache Synchronization -- The Global State Sync Engine

## Why This Exists

When a user sends interest to a profile, that profile appears in:
-   The matches feed (all tabs)
-   The profile detail screen (if currently open)
-   The activity feed (interests sent tab)
-   The activity stats (engagement stats counter)
-   Potentially the shortlists or blocked lists

If each of these screens independently refetched from the server, the user would see multiple loading spinners, screen flickering, and inconsistent data (one screen says "interest sent" while another still shows the button). The `updateGlobalProfileState` function solves this by updating ALL caches in-memory simultaneously.

## The Architecture

```mermaid
flowchart TD
    UserAction["User sends interest\nor shortlists or blocks"]
    --> Mutate["useProfileInteractions.onMutate()"]
    --> Cancel["Cancel in-flight queries"]
    --> Sync["updateGlobalProfileState()"]
    --> Pattern{"For each cache pattern"}

    Pattern -->|matches list| UpdateList[Update matched profile in list]
    Pattern -->|profileDetail| UpdateDetail[Update profile detail]
    Pattern -->|activity lists| UpdateActivity[Update activity items]
    Pattern -->|interests lists| UpdateInterest[Update interest records]
    Pattern -->|shortlists| UpdateShortlist[Update shortlist records]
    Pattern -->|blocked lists| UpdateBlocked[Update blocked records]
    Pattern -->|profileViews| UpdateViews[Update profile views]

    UpdateList --> Invalidate["Invalidate queries\n(eventual reconciliation)"]
    UpdateDetail --> Invalidate
    UpdateActivity --> Invalidate
```

## The Core Function

```typescript
const updateGlobalProfileState = (targetId, newState, action, mutationType) => {
  const queryPatterns = [
    ['matches'], ['activity'], ['profileDetail'],
    ['interestsSent'], ['interestsReceived'],
    ['shortlistsSent'], ['profileViews'], ['blockedProfiles']
  ];

  queryPatterns.forEach(key => {
    queryClient.setQueriesData({ queryKey: key }, (oldCache) => {
      if (!oldCache) return oldCache;

      try {
        if (oldCache.pages) {
          return updatePages(oldCache, targetId, newState, shouldRemove);
        }
        if (isTargetProfile(oldCache, targetId)) {
          return shouldRemove ? null : mergeState(oldCache, newState);
        }
        if (Array.isArray(oldCache)) {
          return updateArray(oldCache, targetId, newState, shouldRemove);
        }
      } catch (e) {
        // Silently fail -- cache invalidation will fix it
      }
      return oldCache;
    });
  });
};
```

## The Data Shape Resolution Problem

Different caches store profiles in different shapes. The function must handle all of them:

```mermaid
flowchart TD
    subgraph CacheShapes["Cache Data Shapes"]
        Paginated["{ pages: [{ items: [...] }] }"]
        Array["[{ profile: {...}, candidate: {...} }]"]
        Single["{ data: { data: { profile: {...} } } }"]
    end

    subgraph ProfileWrappers["Profile Location Within Object"]
        Direct["item.profile"]
        Candidate["item.candidate"]
        Visitor["item.visitor"]
        Viewer["item.viewer"]
        VisitorProfile["item.visitor_profile"]
        ViewerProfile["item.viewer_profile"]
        Nested["item.profile.candidate"]
        User["item.user"]
    end

    subgraph IDFields["Possible ID Fields"]
        ID1["raw.candidate_id"]
        ID2["raw.profile_id"]
        ID3["raw.id"]
        ID4["item.interest_id"]
        ID5["item.shortlist_id"]
        ID6["item.blocked_id"]
    end
```

### The Find-and-Update Algorithm

```typescript
const findAndUpdate = (list, shouldRemove, targetId) => {
  if (!list) return list;
  let found = false;

  const updated = list.map(item => {
    // Try every possible profile wrapper
    const raw = item?.profile || item?.candidate || item?.visitor
              || item?.viewer || item?.visitor_profile
              || item?.viewer_profile || item?.visited_profile
              || item?.user || item;

    // Try every possible ID field
    const possibleIds = [
      String(raw?.candidate_id), String(raw?.profile_id), String(raw?.id),
      String(item?.id),
      String(item?.interest_id || raw?.interest_id),
      String(item?.shortlist_id || raw?.shortlist_id),
      String(item?.blocked_id || raw?.blocked_id)
    ].filter(Boolean);

    if (possibleIds.includes(String(targetId))) {
      found = true;
      if (shouldRemove) return null;                      // Remove from list
      return { ...item, ...newState,                      // Merge state into item
        profile: item.profile ? { ...item.profile, ...newState } : undefined,
        candidate: item.candidate ? { ...item.candidate, ...newState } : undefined,
      };
    }
    return item;
  }).filter(Boolean);

  return found ? updated : null;  // null = no change needed
};
```

**Important**: The function handles paginated (`.pages`), array, and single-object caches because different screens use different TanStack Query structures.

## Invalidation Schedule

After the optimistic update, a targeted invalidation ensures eventual consistency:

```typescript
const invalidate = useCallback((extraKeys = []) => {
  const baseKeys = [
    'engagementStats', 'matches', 'activity',
    'interestsSent', 'interestsReceived',
    'shortlistsSent', 'blockedProfiles', 'profileViews', 'connections'
  ];
  [...baseKeys, ...extraKeys].forEach(k =>
    queryClient.invalidateQueries({ queryKey: [k], exact: false })
  );
}, [queryClient]);
```

Note: `exact: false` means partial key matches are invalidated too. So invalidating `['matches']` also invalidates `['matches', 'all']` and `['matches', 'interest']`.

## Why Not Just Invalidate Everything?

A naive approach would invalidate ALL queries after every interaction. This is what happens without the global sync function:

1.  User sends interest
2.  `queryClient.invalidateQueries()` called
3.  Every query re-fetches from the server
4.  User sees loading spinners on ALL screens
5.  Network usage spikes for refetching data that hasn't changed

The `updateGlobalProfileState` function avoids this by updating caches in-memory. Invalidation is still called but as a light "eventual reconciliation" -- if the server response differs from the optimistic update, the refetch corrects it.

## The Rollback Pattern

If the API call fails, the optimistic update must be rolled back:

```typescript
onMutate: (variables) => {
  return op.then(() => {
    const previousData = targetQueryKey
      ? queryClient.getQueryData(targetQueryKey)
      : null;

    // Perform optimistic update
    updateGlobalProfileState(id, update, 'remove', toastKey);

    // Return previous data for rollback
    return { previousData, id };
  });
},

onError: (err, _vars, context) => {
  // Restore previous data (rollback)
  if (context?.previousData && targetQueryKey) {
    queryClient.setQueryData(targetQueryKey, context.previousData);
  }
  showToast(t('common:errors.something_went_wrong'), 'error');
},
```

The `targetQueryKey` parameter (passed when creating the mutation) tells the system which cache to roll back. Without it, the rollback would need to know which query to restore.

## Lessons Learned

1.  **String comparison for IDs prevents type mismatch bugs**: The API sometimes returns IDs as numbers, sometimes as strings. `String(targetId) === String(raw.id)` catches both.
2.  **Silent cache failures are intentional**: If a cache update throws (corrupted data, unexpected shape), the error is swallowed. The subsequent `invalidateQueries` call will fetch fresh data from the server, fixing any corruption.
3.  **`shouldRemove` flag prevents stale entries**: When a profile is blocked, it should be removed from the feed. Without the removal flag, the blocked profile remains visible until the next feed refresh.
4.  **Deep clone prevents mutation bugs**: The function uses `JSON.parse(JSON.stringify())` on paginated cache pages to avoid mutating the original cached data, which would bypass TanStack Query's immutability expectations.

## Where To Go Next

-   [Profile Interactions](./03-profile-interactions.md) -- The 10 interactions that trigger cache sync
-   [Interaction Engine](../../08-hooks-and-patterns/04-profile-interaction-engine.md) -- The mutation factory that calls this function
-   [TanStack Query Cache Strategy](../../03-state-management/01-react-query-cache-strategy.md) -- Foundational caching concepts
-   [Matches Feed Overview](./01-overview.md) -- The discovery engine
