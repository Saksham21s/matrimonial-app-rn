# React Context Providers

## Provider Overview

The app uses seven React Context providers for global state, each handling a specific domain:

| Context | Value Provided | Thin Provider? |
|---------|---------------|----------------|
| AuthContext | isAuthenticated, isLoading, isPremium, login, logout, restore | No |
| UserContext | profile, registration, onboardingRequired, hydrateProfile | Yes |
| ChatContext | conversations, messages, socket actions, unreadCount | Yes (only lifecycle) |
| NotificationContext | unreadCount, markAsRead, markAllAsRead | Yes (only lifecycle) |
| LookupContext | lookup data (countries, religions, etc.), fetch functions | Yes |
| PartnerPreferencesContext | partner preferences, save, filters | No |
| PriorityContext | isPrimaryLoading, startPrimaryTask, endPrimaryTask | Yes |

## AuthContext

The most complex provider. It manages:

-   Session restoration on app start
-   Token-based login/logout
-   Premium status tracking
-   Session inactivity detection (3 day threshold)
-   FCM token sync on login

### Key Pattern: Dual State Source

Auth state comes from two sources:
1.  React state (`setAuthState`) for immediate updates
2.  Query Client cache (`setQueryData`) for persistence and cross-component access

```typescript
const setIsAuthenticated = useCallback((val) => {
  setAuthState(val);                                         // Immediate React state
  queryClient.setQueryData(queryKeys.auth.session, val);    // Query cache (persisted)
}, [queryClient]);
```

## Thin Provider Pattern

Several providers are "thin" -- they render children directly without a Context.Provider wrapper:

```typescript
// LookupProvider -- renders children, logic lives in useLookups()
export const LookupProvider = ({ children }) => children;

// PriorityProvider -- same pattern
export const PriorityProvider = ({ children }) => children;
```

The actual data flows through TanStack Query which is globally available via QueryClientProvider. The hook itself (e.g., `useLookups()`) manages all state internally.

## ChatProvider Pattern

ChatProvider is a hybrid. It uses `useChatSync()` to manage WebSocket lifecycle but renders children directly. The actual chat data comes from `useChat()` which uses TanStack Query internally:

```typescript
export const ChatProvider = ({ children }) => {
  useChatSync();  // Sets up WebSocket listeners
  return children; // No provider needed
};
```

## Related Documents

- [Provider Composition](../01-architecture/03-provider-composition.md)
- [Auth Context Deep Dive](./03-auth-context-deep-dive.md)
- [Chat Real-time Sync](./04-chat-realtime-sync.md)
- [Lookup Cache Strategy](./05-lookup-cache-strategy.md)
