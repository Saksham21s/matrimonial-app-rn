# Manual Refetch Pattern -- Coordinated Data Refresh

## Why Manual Refetch Is Needed

TanStack Query handles automatic background refetching. But some scenarios need explicit, coordinated manual refresh:

- **Pull-to-refresh** -- User drags down on a list to refresh all data
- **After mutation success** -- Save preferences, then refresh the matches feed
- **On screen focus** -- User returns from another screen, data should be fresh
- **Post-payment completion** -- After subscription payment, refresh premium status

The challenge is that refreshing multiple queries simultaneously can overload the network and cause UI jank. The manual refetch hook coordinates these refreshes with the priority system.

## Architecture

```mermaid
flowchart TD
    subgraph Trigger["Refresh Triggers"]
        Pull["Pull-to-refresh\nUser gesture"]
        Mutation["Post-mutation\nAfter save"]
        Focus["Screen focus\nTab switch"]
        Payment["Post-payment\nAfter success"]
    end

    subgraph Hook["useManualRefetch Hook"]
        Start["startPrimaryTask()\nNotify priority system"]
        Refresh["Execute all refetch functions\nPromise.all"]
        Done["endPrimaryTask()\nReset refreshing state"]
        Guard["isMounted ref\nPrevent state update after unmount"]
    end

    subgraph Queries["Queries Being Refreshed"]
        Q1["matchesProfileQ.refetch()"]
        Q2["queryClient.invalidateQueries()"]
        Q3["engagementStats.refetch()"]
    end

    subgraph Priority["Priority System Integration"]
        Block["Block lower-priority\nbackground tasks"]
        Release["Release block\nwhen done"]
    end

    Trigger --> Hook
    Hook --> Queries
    Hook --> Priority
```

## The Hook

```javascript
const useManualRefetch = (refetchFns = [], duration = 2000) => {
  const { startPrimaryTask, endPrimaryTask } = usePriority();
  const [isRefreshing, setIsRefreshing] = useState(false);
  const isMounted = useRef(true);
  const timerRef = useRef(null);

  // Cleanup on unmount
  useEffect(() => {
    isMounted.current = true;
    return () => {
      isMounted.current = false;
      if (timerRef.current) clearTimeout(timerRef.current);
    };
  }, []);

  const manualRefetch = useCallback(async () => {
    // 1. Notify priority system that a primary task is running
    startPrimaryTask();

    // 2. Set refreshing state (triggers spinner in UI)
    setIsRefreshing(true);

    try {
      // 3. Execute all refetch functions in parallel
      const tasks = Array.isArray(refetchFns) ? refetchFns : [refetchFns];
      await Promise.all(
        tasks.map(fn => typeof fn === 'function' ? fn() : Promise.resolve())
      );
    } catch (error) {
      // Error handling is done at the mutation level
      // This catch prevents unhandled promise rejections
    } finally {
      // 4. Only update state if component is still mounted
      if (isMounted.current) {
        setIsRefreshing(false);
      }

      // 5. Release priority block
      endPrimaryTask();
    }
  }, [refetchFns, startPrimaryTask, endPrimaryTask]);

  return { isRefreshing, manualRefetch };
};
```

## How It Works

```mermaid
flowchart LR
    Pull["User pulls to refresh"] --> Hook["manualRefetch() called"]
    Hook --> Priority["startPrimaryTask()\nOther queries pause"]
    Priority --> Refresh1["matchProfilesQ.refetch()"]
    Priority --> Refresh2["invalidateQueries(['matches'])"]
    Priority --> Refresh3["statsQuery.refetch()"]
    Refresh1 --> Done["All complete"]
    Refresh2 --> Done
    Refresh3 --> Done
    Done --> PriorityEnd["endPrimaryTask()\nOther queries resume"]
    PriorityEnd --> UI["setIsRefreshing(false)\nSpinner stops"]
```

## Usage in Screens

### Pull-to-Refresh in Matches Feed

```javascript
const useMatchesLifecycle = (profilesQ, queryClient) => {
  const { isRefreshing, manualRefetch } = useManualRefetch([
    () => profilesQ.refetch(),
    () => queryClient.invalidateQueries({ queryKey: ['engagementStats'] }),
    () => queryClient.invalidateQueries({ queryKey: ['user', 'profile'] }),
  ]);

  return {
    isManualRefetching: isRefreshing,
    manualRefetch,
  };
};
```

### Post-Mutation Refresh

```javascript
const handleSavePreferences = useCallback(async () => {
  await saveMutation.mutateAsync(currentPrefs);

  // After save completes, refresh everything that depends on preferences
  await manualRefetch();
}, [saveMutation, manualRefetch]);
```

## Priority System Integration

The priority system prevents conflicts between multiple data-loading operations:

```javascript
// In other hooks -- wait during priority tasks
const unreadCountQuery = useQuery({
  queryKey: ['notifications', 'unread'],
  enabled: !!isAuthenticated && !isPrimaryLoading,  // WAIT during refresh
});

const activityQuery = useQuery({
  queryKey: ['activity'],
  enabled: !!isAuthenticated && !isPrimaryLoading,  // Also waits
});
```

When a manual refetch is in progress, background queries are queued and resume after the refetch completes.

## When to Use Manual Refetch vs Automatic Refetch

| Situation | Use | Why |
|-----------|-----|-----|
| User pulls to refresh | Manual refetch | User explicitly asked for refresh |
| Screen mounts (tab switch) | Automatic (staleTime) | Background refetch is sufficient |
| After mutation (save, delete) | Manual refetch | Need fresh data NOW, not in 5 min |
| Background data sync | Automatic (staleTime) | No user waiting for it |
| Post-payment completion | Manual refetch | Must reflect premium status immediately |

## Common Mistakes

1. **Refetching everything unconditionally** -- Instead of `queryClient.invalidateQueries()` (invalidates ALL), specify specific query keys to avoid unnecessary API calls.

2. **Not using the mounted guard** -- If the component unmounts during refresh (user navigates away), `setIsRefreshing(false)` causes a React warning. The `isMounted` ref prevents this.

3. **Ignoring the priority system** -- Without priority coordination, a pull-to-refresh and a background query can both fire simultaneously, competing for bandwidth.

4. **Refetching queries that auto-refetch anyway** -- If a query has a 5-minute staleTime, it will refetch on its own soon. Only manually refetch what needs to be fresh immediately.

## Where To Go Next

- [Priority Task System](../03-state-management/06-priority-task-system.md) -- How priority coordination works
- [Data Fetching Hooks](./02-data-fetching-hooks.md) -- Query patterns
- [Custom Hooks Overview](./01-custom-hooks-overview.md) -- Hook philosophy
