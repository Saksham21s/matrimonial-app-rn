# Layer Architecture -- Separation of Concerns

## Why Three Layers?

In a typical React Native app, there is a natural tendency for screens to import services directly, call APIs in components, and spread business logic across files. This creates:

-   **Tight coupling** -- Changing an API endpoint means finding all files that call it
-   **Untestable code** -- Components that call APIs cannot be unit tested without network
-   **Duplicate logic** -- The same data transformation appears in multiple screens
-   **Unclear ownership** -- No one knows where a particular piece of logic belongs

The three-layer architecture solves these problems with strict dependency rules.

## Dependency Rules

```mermaid
flowchart LR
    subgraph UI["Presentation Layer"]
        direction TB
        S[Screens]
        C[Components]
        N[Navigators]
    end
    subgraph Logic["Business Logic Layer"]
        direction TB
        H[Hooks]
        CT[Contexts]
        U[Utils]
    end
    subgraph SVC["Service Layer"]
        direction TB
        API[apiClient]
        WS[SocketService]
        ST[Storage]
        FCM[FCM Service]
    end
    subgraph EXT["External"]
        REST["REST API"]
        WSS["WebSocket"]
        FB["Firebase"]
        PG["Payment Gateway"]
    end

    UI -->|"calls"| Logic
    Logic -->|"calls"| SVC
    SVC -->|"communicates with"| EXT
```

**The Golden Rule**: A layer can only communicate with the layer directly below it. Screens never call services. Services never import hooks. Utils never import from any layer.

## Layer 1: Presentation Layer

### What Belongs Here

-   JSX rendering and layout
-   User gesture handling (onPress, onChangeText)
-   Component-local state (useState for UI state)
-   Navigation state and screen parameters
-   Style definitions

### What Does NOT Belong Here

-   API calls of any kind
-   Data transformation logic
-   Business rules or validation beyond basic form validation
-   Direct storage access
-   WebSocket message handling

### Concrete Example: ProfileDetailsScreen

```typescript
// GOOD: Screen only calls hooks, which handle everything else
const ProfileDetailsScreen = ({ route }) => {
  const { profileId } = route.params;

  // Hook handles all data fetching, caching, and actions
  const {
    candidate,
    photos,
    isInterestSent,
    isConnected,
    isBlocked,
    sendInterest,
    block,
    isLoading
  } = useProfileDetails(profileId);

  // Hook handles all navigation logic
  const { goBack, goToChat } = useProfileNavigation();

  if (isLoading) return <ProfileDetailSkeleton />;
  if (!candidate) return <EmptyState />;

  return (
    <ProfileDetailView
      candidate={candidate}
      photos={photos}
      isInterestSent={isInterestSent}
      isConnected={isConnected}
      onInterestPress={sendInterest}
      onBlockPress={block}
      onBack={goBack}
      onChatPress={goToChat}
    />
  );
};

// BAD: Screen directly calling services
const ProfileDetailsScreen = ({ route }) => {
  const { profileId } = route.params;
  const [candidate, setCandidate] = useState(null);

  useEffect(() => {
    // NEVER call services directly in a component
    fetch(`/api/profiles/${profileId}`)
      .then(res => res.json())
      .then(setCandidate);
  }, [profileId]);

  // This logic lives in every screen that needs it
  const sendInterest = () => {
    fetch('/api/interests/', {
      method: 'POST',
      body: JSON.stringify({ receiver_id: profileId }),
    });
  };
  // ...
};
```

## Layer 2: Business Logic Layer (Hooks)

This is where the real application logic lives. Hooks orchestrate:

1.  **Data fetching** -- Setting up TanStack Query with correct keys, stale times, and selectors
2.  **Data transformation** -- Mapping API responses to UI-friendly shapes
3.  **Side effects** -- Navigation, toasts, analytics events
4.  **State coordination** -- Optimistic updates, rollbacks, cache synchronization

### Hook Categories

| Category | Location | Example | Purpose |
|----------|----------|---------|---------|
| Feature Orchestrators | `src/features/*/hooks/` | `useMatches` | Compose multiple sub-hooks into a single return value |
| Feature Sub-hooks | `src/features/*/hooks/` | `useMatchesQuery` | Focused sub-responsibility (query, data, actions) |
| Shared Business Hooks | `src/hooks/` | `useProfileForm` | Reusable across features |
| Utility Hooks | `src/hooks/` | `useScreenPrivacy` | Platform-specific functionality |

### Orchestrator Hook Pattern

```typescript
// The orchestrator pattern -- each sub-hook does one thing
const useProfileDetails = (profileId: string) => {
  // 1. Sub-hook for data fetching
  const { data, isLoading, error } = useProfileQuery(profileId);

  // 2. Sub-hook for computed/derived state
  const { photos, isConnected, isBlocked } = useProfileDerivedState(data);

  // 3. Sub-hook for actions
  const actions = useProfileActions({ profileId });

  // 4. Sub-hook for lifecycle
  useProfileLifecycle({ data, isLoading });

  // Return a flat, organized object
  return {
    candidate: data,
    photos,
    isConnected,
    isBlocked,
    isLoading,
    error,
    ...actions
  };
};
```

## Layer 3: Service Layer

### Design Principles

1.  **Stateless** -- Services are singleton objects with no mutable state (except SocketService)
2.  **Promise-based** -- All methods return Promises; no callbacks
3.  **Error-normalized** -- All errors are caught, normalized, and returned as consistent objects
4.  **Thin** -- Services just call APIs; they don't transform data or apply business logic

### Service Example

```typescript
// matchesService.ts -- Thin API wrapper
const matchesService = {
  getMatches: (cursor: string, limit: number, filters: string, signal?: AbortSignal) => {
    const url = `${MATCHES_ROUTES.feed}?cursor=${cursor}&limit=${limit}${filters ? `&${filters}` : ''}`;
    return apiClient.get(url, { signal });
  },

  sendInterest: (receiverId: string) => {
    return apiClient.post(MATCHES_ROUTES.interests, { receiver_id: receiverId });
  },

  blockProfile: (blockedId: string) => {
    return apiClient.post(MATCHES_ROUTES.blocks, { blocked_id: blockedId });
  },
  // No business logic -- just API calls
};
```

## Data Flow for a User Action

When a user taps "Send Interest":

```
User Tap
    |
    v
[Component] calls onInterestPress(profileId)
    |
    v
[Hook] useProfileDetails.sendInterest()
    |-- Start priority task (coordinate loading state)
    |-- Call service: matchesService.sendInterest(profileId)
    |       |
    |       v
    |   [Service] calls apiClient.post()
    |       |-- Add auth headers
    |       |-- Start timeout timer
    |       |-- Execute fetch
    |       |       |
    |       |       v
    |       |   [External] POST /api/matches/interests/
    |       |
    |       |-- Normalize response { ok, status, data, message, errors }
    |       v
    |   Returns normalized response
    |
    |-- On success:
    |   |-- Optimistic update: updateGlobalProfileState(candidate, { interest_sent: true })
    |   |-- Invalidate query caches (matches, activity, etc.)
    |   |-- Show success toast
    |   |-- End priority task
    |
    |-- On error:
    |   |-- Rollback optimistic update
    |   |-- Show error toast
    |   |-- End priority task
    v
[Component] re-renders with new state
```

## Related Documents

-   For the big picture: [System Architecture Overview](./01-overview.md)
-   For provider patterns: [Provider Composition](./03-provider-composition.md)
-   For hook architecture: [Custom Hooks Overview](../08-hooks-and-patterns/01-custom-hooks-overview.md)
-   For service architecture: [API Client Architecture](../04-api-services/01-api-client-architecture.md)
-   For the data flow of profile interactions: [Profile Interactions](../06-features/01-matches-feed/03-profile-interactions.md)
