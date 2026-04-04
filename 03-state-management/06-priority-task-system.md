# Priority Task System -- Coordinating Loading States

## Why a Priority Task System

In a social app with multiple data sources, multiple components can independently trigger loading operations simultaneously. Without coordination:

- The matches feed starts loading (spinner shows)
- The activity feed starts loading (another spinner shows)
- The notifications query starts loading (yet another spinner)
- The user sees a screen full of spinners flickering as each operation completes

This is not just a visual problem. Each loading operation competes for network bandwidth and API rate limits. Low-priority tasks (like fetching unread notification count) should wait while high-priority tasks (like loading profile details) complete.

The priority system solves this by providing a shared counter that all operations increment and decrement. Components can check the counter to decide whether to execute or wait.

## The Problem

```mermaid
flowchart TD
    subgraph WithoutPriority["Without Priority System"]
        A["Matches feed\nstarts loading"]
        B["Activity feed\nstarts loading"]
        C["Notifications\nstarts loading"]
        D["All 3 API calls\nfire simultaneously"]
        E["Network congestion\nUI flickering"]
    end

    subgraph WithPriority["With Priority System"]
        F["Matches feed\nstarts primary task"]
        G["Priority counter: 1\nOther queries WAIT"]
        H["Matches completes\nPriority counter: 0"]
        I["Notifications fires\n(only 1 request at a time)"]
    end

    A --> B --> C --> D --> E
    F --> G --> H --> I
```

## The Solution: PriorityContext

The priority system is implemented as a thin React Context that manages a shared counter:

```javascript
const PRIORITY_KEY = ['system', 'priority', 'activeTasks'];

const usePriority = () => {
  const queryClient = useQueryClient();

  // Read the current task count from the query cache
  const { data: activeTasks = 0 } = useQuery({
    queryKey: PRIORITY_KEY,
    initialData: 0,
    staleTime: Infinity,  // Never auto-refetch (this is a counter, not API data)
    gcTime: Infinity,
    queryFn: () => null,  // No API call needed
  });

  const isPrimaryLoading = activeTasks > 0;

  const startPrimaryTask = useCallback(() => {
    queryClient.setQueryData(PRIORITY_KEY, (prev) => (prev || 0) + 1);
  }, [queryClient]);

  const endPrimaryTask = useCallback(() => {
    queryClient.setQueryData(PRIORITY_KEY, (prev) => Math.max(0, (prev || 0) - 1));
  }, [queryClient]);

  return { isPrimaryLoading, startPrimaryTask, endPrimaryTask };
};
```

**Why use TanStack Query cache for the counter instead of React state?**

| Approach | Problem |
|----------|---------|
| React Context + useState | Every consumer re-renders when counter changes. Counter updates can be missed if hooks are not in the same component tree |
| Redux/global store | Over-engineering for a simple counter. Adds unnecessary dependency |
| TanStack Query cache | Already available app-wide. Structural sharing prevents unnecessary re-renders. Can be read by hooks outside React Context |

## How It Works

```mermaid
flowchart LR
    Task1["Profile Details loads\nstartPrimaryTask()\nCounter: 0 -> 1"]
    Task2["Manual refetch\nstartPrimaryTask()\nCounter: 1 -> 2"]
    Task1_Done["Profile Details done\nendPrimaryTask()\nCounter: 2 -> 1"]
    Task2_Done["Manual refetch done\nendPrimaryTask()\nCounter: 1 -> 0"]
    
    Notif["Notifications query\nChecks isPrimaryLoading\n... waits until 0"]
    
    Task1 --> Task2
    Task2 --> Task1_Done
    Task1_Done --> Task2_Done
    Notif -->|"isPrimaryLoading = false"| Go["Proceeds with fetch"]
```

## Usage Patterns

### Profile Details Loading

High-priority operation: blocks other queries during loading:

```javascript
const useProfileDetails = (profileId, isActive = true) => {
  const { startPrimaryTask, endPrimaryTask } = usePriority();

  // Signal that a high-priority task is running
  useEffect(() => {
    if (isActive) startPrimaryTask();
    return () => endPrimaryTask();
  }, [isActive]);

  // ... query code ...

  // End the task when data arrives
  useEffect(() => {
    if (!profileQ.isFetching && profileQ.data) {
      endPrimaryTask();
    }
  }, [profileQ.isFetching, profileQ.data]);
};
```

### Manual Refetch

Pull-to-refresh is also a high-priority task:

```javascript
const useManualRefetch = (refetchFns) => {
  const { startPrimaryTask, endPrimaryTask } = usePriority();

  const manualRefetch = useCallback(async () => {
    startPrimaryTask();
    setIsRefreshing(true);

    await Promise.all(refetchFns.map(fn => fn()));

    setIsRefreshing(false);
    endPrimaryTask();
  }, [refetchFns]);
};
```

### Low-Priority Queries That Wait

Queries like unread notification count check the priority flag and wait:

```javascript
const unreadCountQuery = useQuery({
  queryKey: ['notifications', 'unread'],
  queryFn: () => notificationService.getUnreadCount(),
  enabled: !!isAuthenticated && !isPrimaryLoading,  // WAIT during priority tasks
  staleTime: 0,
});
```

When `isPrimaryLoading` is true, this query is disabled. TanStack Query will automatically execute it when the condition becomes false (priority task completes).

## When to Use Priority

| Operation | Priority Level | Why |
|-----------|---------------|-----|
| Profile detail loading | High | User is waiting for profile to display |
| Pull-to-refresh | High | User explicitly requested refresh |
| Manual refetch after action | High | Must reflect new state immediately |
| Unread notification count | Low | Can wait a few seconds |
| Background activity feed | Low | User is not looking at it |
| Prefetching next page | Medium | Important for scroll experience |
| Lookup data loading | Medium | Needed for forms but can wait |

## Benefits

1. **No flickering** -- Multiple operations increment the same counter instead of each triggering its own spinner.

2. **Automatic coordination** -- Components do not need to know about each other. They just call start/end.

3. **Priority awareness** -- Low-priority components check the flag and wait. High-priority components get maximum bandwidth.

4. **Self-cleaning** -- If a component unmounts without calling `endPrimaryTask`, the cleanup function in `useEffect` automatically decrements.

## Common Mistakes

1. **Calling startPrimaryTask without endPrimaryTask** -- Each start must have a matching end. Missing an end causes the counter to stay positive, blocking all low-priority queries forever.

2. **Using the system for short synchronous operations** -- The priority system is for async operations that take 500ms+. For instant state updates, just use local state.

3. **Not checking isPrimaryLoading in low-priority queries** -- Without the check, low-priority queries fire during high-priority loads, defeating the purpose of the system.

4. **Over-prioritizing everything** -- If every operation is high-priority, the system provides no benefit. Reserve priority for user-facing operations.

## Where To Go Next

- [Manual Refetch Pattern](../08-hooks-and-patterns/07-manual-refetch-pattern.md) -- Using priority with pull-to-refresh
- [TanStack Query Cache Strategy](./01-react-query-cache-strategy.md) -- How the cache integrates with priority
- [Context Providers](./02-context-providers.md) -- How priority context is provided
