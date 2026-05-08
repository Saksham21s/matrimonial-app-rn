# Custom Hooks -- Building Reusable Stateful Logic

## Why Custom Hooks Matter

React hooks transformed how we write components. Before hooks, stateful logic was locked inside class components or required complex patterns like higher-order components and render props. Custom hooks freed that logic to be shared anywhere.

In a social discovery app, custom hooks are the backbone of every feature. They handle:
- Data fetching with caching, pagination, and background refetch
- Form state with validation, error handling, and save
- User interactions with optimistic updates and rollback
- Real-time sync via WebSocket events
- Screen lifecycle and privacy controls

The principle is simple: **if logic can be extracted from a component, it should be.** Every custom hook is a unit of reusable, testable, composable behavior.

## The Hook Architecture Pyramid

```mermaid
flowchart TD
    subgraph Level3["Level 3: Feature Orchestrators\n(One per screen)"]
        useMatches["useMatches\nComposes 4 sub-hooks"]
        useChatRoom["useChatRoom\nComposes 5 sub-hooks"]
        useActivity["useActivity\nComposes 3 sub-hooks"]
    end

    subgraph Level2["Level 2: Shared Business Hooks\n(Reusable across features)"]
        useProfileForm["useProfileForm\nForm state + validation"]
        useProfileInteractions["useProfileInteractions\nMutation factory"]
        useScreenPrivacy["useScreenPrivacy\nCapture prevention"]
        useManualRefetch["useManualRefetch\nCoordinated refresh"]
        useActionNotify["useActionNotify\nToast feedback"]
    end

    subgraph Level1["Level 1: Context Hooks\n(Global state access)"]
        useAuth["useAuth\nAuth state + methods"]
        useChat["useChat\nChat data + actions"]
        useNotifications["useNotifications\nUnread count + list"]
        useLookups["useLookups\nReference data cache"]
        usePriority["usePriority\nTask coordination"]
    end

    Level1 --> Level2
    Level2 --> Level3
```

## The Three Levels of Hooks

### Level 1: Context Hooks (Global State)

These hooks provide access to data that multiple screens need. They wrap React Context providers and expose a clean API:

```javascript
// Example: useAuth exposes only what screens need
const { isAuthenticated, user, login, logout, isLoading } = useAuth();
```

**Characteristics:**
- Wrapped in a Context Provider at the app root
- Data is available app-wide
- Changes in one screen reflect everywhere
- Usually combine React Context with TanStack Query

**When to use a context hook vs a regular hook:**
Use a context hook when the data is needed by 3+ unrelated screens. Use a regular hook when the data is only needed by one screen.

### Level 2: Shared Business Hooks (Reusable Logic)

These hooks encapsulate patterns used across multiple features but do not need app-wide state:

```javascript
// Example: useActionNotify wraps action + toast
const { execute, isLoading } = useActionNotify();
await execute(apiCall, { successMessage: 'Done!' });
```

**Characteristics:**
- Imported where needed, not provided at root
- Take configuration options
- Compose TanStack Query with UI state
- Return both data and functions

### Level 3: Feature Orchestrators (Screen-Level)

These are the feature entry points. They compose 3-5 sub-hooks into a single interface for a screen:

```javascript
// Example: useMatches composes everything for the matches feed
const { data, status, actions, interactionStates } = useMatches('all');
```

**Characteristics:**
- One orchestrator per screen (sometimes per major feature)
- Composes Level 1 and Level 2 hooks
- Returns a single, well-typed interface
- Handles screen-level side effects (navigation, timers)

## Hook Design Principles

### 1. Single Responsibility

Each hook does one thing well. If a hook has more than 5 exported values, split it:

```javascript
// BAD -- this hook does too much
const useMatches = () => {
  // Fetches data... plus manages tabs... plus handles actions... plus lifecycle
};

// GOOD -- one hook per concern
const useMatchesQuery = () => {};    // Data fetching only
const useMatchesData = () => {};      // Data transformation only
const useMatchesActions = () => {};   // Mutations only
const useMatchesLifecycle = () => {}; // Side effects only
```

### 2. Composable Architecture

Hooks call other hooks. This is the superpower of React hooks -- they compose naturally:

```javascript
const useMatchesActions = ({ activeTab, queryKey }) => {
  // Level 2 hook inside Level 3 hook
  const interactions = useProfileInteractions({ targetQueryKey: queryKey });
  return interactions;
};
```

### 3. Consistent Return Shapes

Similar hooks should return similar objects. If `useMatches` returns `{ data, status, actions }`, then `useActivity` should too:

```javascript
// Standard return interface for screen orchestrators
{
  data: { ... },      // The data to render
  status: { ... },    // Loading, error, refreshing states
  actions: { ... },   // Callbacks for user interactions
}
```

### 4. Memoization

All derived values use `useMemo`. All callbacks use `useCallback`:

```javascript
const matches = useMemo(() => {
  if (!data) return [];
  return data.map(normalizeProfile);
}, [data]);

const handlePress = useCallback((id) => {
  mutation.mutate(id);
}, [mutation]);
```

**Why this matters:** If callbacks are not memoized, child components wrapped in `React.memo` will re-render on every parent render. In a FlashList rendering 100 profile cards, this means 100 unnecessary re-renders.

### 5. No Side Effects in Render

All side effects (API calls, navigation, timers) go in `useEffect` or mutation handlers:

```javascript
// BAD -- side effect in render
const Component = () => {
  fetchData(); // No! This runs on every render
  return <View />;
};

// GOOD -- side effect in useEffect
const Component = () => {
  useEffect(() => { fetchData(); }, []);
  return <View />;
};
```

### 6. Mounted Guard

Prevents state updates after component unmounts:

```javascript
const useCustomHook = () => {
  const isMounted = useRef(true);

  useEffect(() => {
    isMounted.current = true;
    return () => { isMounted.current = false; };
  }, []);

  const asyncAction = useCallback(async () => {
    const result = await apiCall();
    if (isMounted.current) {
      setState(result);
    }
  }, []);
};
```

**Why the mounted guard matters:** React 18+ strict mode mounts and unmounts components in development. Without the guard, async callbacks can set state on unmounted components, causing memory leaks and React warnings.

## Hook Performance Comparison

| Pattern | Re-render Scope | Memoization Needed | Complexity |
|---------|----------------|-------------------|------------|
| useState + useEffect | Component + children | Manual (useCallback, useMemo) | Low |
| useReducer | Component + children | Manual | Medium |
| useContext + useState | All context consumers | Required | Medium |
| TanStack Query (useQuery) | Only data consumers | Automatic (structural sharing) | Low |
| Custom hook (composing above) | Depends on composition | Depends on internals | Variable |

## Testing Custom Hooks

Custom hooks cannot be tested directly -- they must be tested through a component or using `renderHook` from React Testing Library:

```javascript
// Standard hook test pattern
const { result } = renderHook(() => useMyHook());

// Test initial state
expect(result.current.data).toBeNull();

// Test after async update
await waitFor(() => {
  expect(result.current.isLoading).toBe(false);
});
```

## Common Mistakes

1. **Hooks inside conditions** -- React hooks must be called in the same order every render. No hooks inside `if`, `for`, or early returns.

2. **Missing dependencies in useCallback/useEffect** -- The exhaustive-deps ESLint rule exists for a reason. Missing a dependency causes stale closures.

3. **Too many useState calls** -- If a hook has 10+ `useState` calls, consider `useReducer` or splitting into smaller hooks.

4. **Hooks that return unstable references** -- Every render should return the same object reference if the values haven't changed. Use `useMemo` for stable objects.

## Where To Go Next

- [Data Fetching Hooks](./02-data-fetching-hooks.md) -- TanStack Query patterns, pagination, selectors
- [Form Handling Hooks](./03-form-handling-hooks.md) -- Form state, validation, save patterns
- [Profile Interaction Engine](./04-profile-interaction-engine.md) -- Mutation factory for user actions
- [Screen Privacy Hook](./05-screen-privacy-hook.md) -- Screen capture prevention
- [Action Notification Pattern](./06-action-notification-pattern.md) -- Action + toast feedback
- [Manual Refetch Pattern](./07-manual-refetch-pattern.md) -- Coordinated data refresh
