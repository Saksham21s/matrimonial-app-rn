# Dependency Injection & Inversion Patterns

## Pattern Overview

Instead of a formal DI container, the app uses three lightweight patterns for dependency management:

1.  Hook Composition (constructor injection equivalent)
2.  Context-based Service Injection
3.  Higher-Order Service Wrapping

## Pattern 1: Hook Composition

The most common pattern. Hooks accept dependencies as parameters, making them testable and configurable.

```typescript
// useProfileActions.ts -- Dependencies injected as parameters
const useProfileActions = ({
  profileId,
  candidate,
  invalidate,
  interestId,
  shortlistId,
  blockId
}: ProfileActionsParams) => {
  // ... uses injected dependencies
};
```

The orchestrator hook creates all dependencies:

```typescript
// useProfileDetails.ts
const useProfileDetails = (profileId: string) => {
  const queryClient = useQueryClient();

  // Invalidate is created here and passed down
  const invalidate = useCallback(() => {
    const keys = [
      ['profileDetail', profileId],
      ['matches'],
      ['engagementStats'],
      ['interestsSent'],
      ['interestsReceived'],
      ['shortlistsSent'],
      ['blockedProfiles'],
      ['profileViews']
    ];
    keys.forEach(k => queryClient.invalidateQueries({ queryKey: k }));
  }, [queryClient, profileId]);

  // Pass as dependency
  const actions = useProfileActions({ profileId, candidate, invalidate, ... });
};
```

## Pattern 2: Context-based Service Injection

Services are injected via React Context for global concerns like auth and chat.

```typescript
// AuthContext provides login/logout/hydrate functions
const useLogin = () => {
  const { login } = useAuth();  // Injected via Context
  const { showToast } = useToast();  // Injected via Context
  const { t } = useTranslation();  // Injected via i18next library

  const handleLogin = async (payload) => {
    const res = await authService.loginVerifyOtp(payload);
    if (res.ok) {
      await login(res.data);  // Uses injected auth context
      showToast(t('login.success'));
    }
  };
};
```

## Pattern 3: Service Factory

Services are singleton objects with method-based API. This works because:
-   They wrap apiClient which handles request-level concerns
-   They are stateless (no mutable instance state)
-   They can be fully tested by mocking apiClient

```typescript
// matchesService.ts -- Singleton service factory
const matchesService = {
  getMatches: (cursor, limit, filters, signal) => {
    const url = `${MATCHES_ROUTES.feed}?cursor=${cursor}&limit=${limit}${filters}`;
    return apiClient.get(url, { signal });
  },

  sendInterest: (receiverId) => {
    return apiClient.post(MATCHES_ROUTES.interests, { receiver_id: receiverId });
  },

  blockProfile: (blockedId) => {
    return apiClient.post(MATCHES_ROUTES.blocks, { blocked_id: blockedId });
  },
};
```

## The QueryKey Factory Pattern

Query keys are centralized in a factory, providing type safety and consistency:

```typescript
// queryKeys.ts -- Centralized query key factory
const queryKeys = {
  user: {
    all: ['user'],
    profile: () => [...queryKeys.user.all, 'profile'],
    preferences: () => [...queryKeys.user.all, 'preferences'],
  },
  matches: {
    all: ['matches'],
    list: (tab, filter) => [...queryKeys.matches.all, tab, filter],
    detail: (id) => ['profileDetail', id],
    stats: () => ['engagementStats'],
  },
  chat: {
    all: ['chat'],
    conversations: () => [...queryKeys.chat.all, 'conversations'],
    messages: (cid) => [...queryKeys.chat.all, 'messages', String(cid)],
  },
  notifications: {
    unreadCount: () => ['notifications', 'unreadCount'],
    list: () => ['notifications', 'list'],
  },
};
```

### Benefits:
-   No magic strings scattered across files
-   Hierarchical structure prevents key collisions
-   Autocomplete-friendly
-   Single source of truth for invalidation patterns

## Testing with Dependency Injection

The pattern makes testing easy -- inject mocks instead of real implementations:

```typescript
test('send interest updates cache', async () => {
  const mockInvalidate = jest.fn();
  const { result } = renderHook(() =>
    useProfileActions({
      profileId: '123',
      candidate: mockCandidate,
      invalidate: mockInvalidate,
      interestId: undefined,
      shortlistId: undefined,
      blockId: undefined
    })
  );

  // Trigger action
  await act(async () => {
    result.current.interestMut.mutateAsync('123');
  });

  expect(mockInvalidate).toHaveBeenCalled();
});
```

## Related Documents

- [Layer Architecture](./02-layer-architecture.md)
- [Feature Module Structure](./04-feature-module-structure.md)
- [Hook Architecture](../08-hooks-and-patterns/01-custom-hooks-overview.md)
- [Testing Strategy](../10-testing/01-testing-strategy.md)
