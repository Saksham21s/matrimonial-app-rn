# Provider Composition Pattern

## The Problem

React Native apps require multiple context providers wrapping the entire component tree. Nesting them manually creates deeply nested, unreadable JSX:

```typescript
// BAD -- Deeply nested, hard to read, hard to reorder
const App = () => (
  <GlobalErrorBoundary>
    <QueryClientProvider client={queryClient}>
      <SafeAreaProvider>
        <AuthProvider>
          <UserProvider>
            <AppInitializer>
              <ToastProvider>
                <RootNavigator />
              </ToastProvider>
            </AppInitializer>
          </UserProvider>
        </AuthProvider>
      </SafeAreaProvider>
    </QueryClientProvider>
  </GlobalErrorBoundary>
);
```

## The Solution: ProviderComposer

The `ProviderComposer` uses `reduceRight` to flatten this into a declarative array:

```typescript
interface ProviderComposerProps {
  providers: Array<
    React.ComponentType<{ children: React.ReactNode }> |
    [React.ComponentType<{ children: React.ReactNode }>, Record<string, unknown>]
  >;
  children: React.ReactNode;
}

const ProviderComposer: React.FC<ProviderComposerProps> = ({ providers, children }) => {
  return providers.reduceRight(
    (acc, Provider) => {
      if (Array.isArray(Provider)) {
        const [ActualProvider, props] = Provider;
        return <ActualProvider {...props}>{acc}</ActualProvider>;
      }
      return <Provider>{acc}</Provider>;
    },
    children
  );
};
```

### Why reduceRight?

`reduceRight` processes the array from right to left. This means the FIRST provider in the array becomes the OUTERMOST wrapper, which matches the intuitive reading order (first = outermost).

### Array Form for Props

Some providers (like QueryClientProvider) require props. The array form handles this:

```typescript
[QueryClientProvider, { client: queryClient }]
// is equivalent to:
// <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
```

## The Complete Provider Tree

```typescript
const providers = [
  [QueryClientProvider, { client: queryClient }],  // Level 1: Outermost
  SafeAreaProvider,                                 // Level 2
  AuthProvider,                                     // Level 3
  UserProvider,                                     // Level 4
  PriorityProvider,                                 // Level 5
  PartnerPreferencesProvider,                       // Level 6
  LookupProvider,                                   // Level 7
  ChatProvider,                                     // Level 8
  NotificationProvider,                             // Level 9
  AppInitializer,                                   // Level 10
  ToastProvider,                                    // Level 11: Innermost
];

return (
  <GlobalErrorBoundary>
    <ProviderComposer providers={providers}>
      <RootNavigator />
    </ProviderComposer>
  </GlobalErrorBoundary>
);
```

### Provider Dependency Chain

Each provider depends on providers above it:

| Level | Provider | Depends On | Why It Needs It |
|-------|----------|------------|-----------------|
| 1 | QueryClientProvider | Nothing | Foundation for all server state |
| 2 | SafeAreaProvider | Nothing | Safe area insets for all screens |
| 3 | AuthProvider | QueryClient | Uses queryClient.setQueryData for dual-state pattern |
| 4 | UserProvider | AuthContext | Needs isAuthenticated to fetch profile |
| 5 | PriorityProvider | QueryClient | Uses queryClient.setQueryData for counter |
| 6 | PartnerPreferencesProvider | Auth, User, QueryClient | Needs auth state + profile data |
| 7 | LookupProvider | QueryClient | Uses useQueries for parallel fetching |
| 8 | ChatProvider | Auth, QueryClient | Needs auth for WebSocket auth token |
| 9 | NotificationProvider | Auth, QueryClient | Needs auth for notification queries |
| 10 | AppInitializer | All above | Post-mount initialization tasks |
| 11 | ToastProvider | Nothing | Global toast display (innermost) |

## Thin Provider Pattern

Several providers use the "thin provider" pattern -- the Provider component renders children directly, and the actual logic lives in a consumer hook:

```typescript
// LookupProvider -- The component
const LookupProvider = ({ children }) => children;

// The actual logic
const useLookups = () => {
  // Uses TanStack Query internally, which is globally available
  return useQueries({...});
};
```

This works because:
-   TanStack Query is available globally via QueryClientProvider
-   Auth state is available via useAuth
-   No provider-level state needs to be shared -- only consumed

### Which Providers Are Thin?

| Provider | Thin? | Why |
|----------|-------|-----|
| AuthProvider | No | Shares login/logout functions via Context.Provider |
| UserProvider | Yes | All state comes from TanStack Query + AuthContext |
| ChatProvider | Partial | Has useChatSync() effect but no Context.Provider |
| NotificationProvider | Partial | Has useNotificationSync() effect but no Context.Provider |
| LookupProvider | Yes | All state comes from TanStack Query |
| PartnerPreferencesProvider | No | Shares save mutation + filter state via Context.Provider |
| PriorityProvider | Yes | All state comes from TanStack Query |

## Related Documents

- [System Architecture Overview](./01-overview.md) -- High-level system design
- [Layer Architecture](./02-layer-architecture.md) -- Three-layer separation
- [Context Providers](../03-state-management/02-context-providers.md) -- Detailed provider breakdown
- [Auth Context Deep Dive](../03-state-management/03-auth-context-deep-dive.md) -- Most complex provider explained
- [RootNavigator Structure](../02-navigation/01-routing-architecture.md) -- How navigation integrates with providers
