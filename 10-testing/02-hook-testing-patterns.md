# Hook Testing Patterns -- Testing Stateful Logic

## Why Hook Testing Is Different

Custom hooks are the heart of the app. They orchestrate data fetching, state management, user interactions, and side effects. But hooks cannot be tested directly -- they need a React component to run in.

React Testing Library's `renderHook` solves this by creating a temporary component that runs the hook and exposes its return values for testing.

## Testing Setup

Every hook test needs:
1. A QueryClientProvider (for TanStack Query hooks)
2. Context providers (for hooks that use useAuth, useChat, etc.)
3. Mocked API services (to control what API returns)

```javascript
import { renderHook, waitFor, act } from '@testing-library/react-native';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

// Create a fresh QueryClient for each test
const createQueryClient = () => new QueryClient({
  defaultOptions: {
    queries: { retry: false }, // No retries in tests
  },
});

// Wrapper component
const wrapper = ({ children }) => (
  <QueryClientProvider client={queryClient}>
    <AuthContext.Provider value={mockAuthContext}>
      {children}
    </AuthContext.Provider>
  </QueryClientProvider>
);
```

## Testing Data Fetching Hooks

```javascript
import { useMatches } from '../src/features/matches/hooks';
import { matchesService } from '../src/services';

// Mock the API service
jest.mock('../src/services/matchesService', () => ({
  getMatches: jest.fn(),
  getEngagementStats: jest.fn(),
}));

test('returns loading state initially', () => {
  matchesService.getMatches.mockResolvedValue({ data: { results: [] } });

  const { result } = renderHook(() => useMatches('all'), { wrapper });

  expect(result.current.status.isLoading).toBe(true);
  expect(result.current.data.matches).toEqual([]);
});

test('returns profiles after successful fetch', async () => {
  const mockProfiles = [
    { id: 1, first_name: 'Priya', age: 28 },
    { id: 2, first_name: 'Ananya', age: 26 },
  ];

  matchesService.getMatches.mockResolvedValue({
    ok: true,
    data: { data: { results: mockProfiles } },
  });

  const { result } = renderHook(() => useMatches('all'), { wrapper });

  await waitFor(() => {
    expect(result.current.status.isLoading).toBe(false);
  });

  expect(result.current.data.matches).toHaveLength(2);
  expect(result.current.data.matches[0].first_name).toBe('Priya');
});
```

## Testing Mutation Hooks

Testing mutations requires triggering the mutation and waiting for it to complete:

```javascript
test('optimistically updates profile state on interest send', async () => {
  matchesService.sendInterest.mockResolvedValue({ ok: true });

  const { result } = renderHook(() => useProfileInteractions({
    targetQueryKey: ['matches', 'all'],
  }), { wrapper });

  // Trigger the mutation
  act(() => {
    result.current.interestMutation.mutate({ id: 1 });
  });

  // Verify optimistic update happened
  await waitFor(() => {
    expect(result.current.interestMutation.isPending).toBe(true);
  });

  // Wait for success
  await waitFor(() => {
    expect(result.current.interestMutation.isSuccess).toBe(true);
  });
});

test('rolls back on mutation error', async () => {
  matchesService.sendInterest.mockRejectedValue(new Error('Network error'));

  const { result } = renderHook(() => useProfileInteractions({
    targetQueryKey: ['matches', 'all'],
  }), { wrapper });

  act(() => {
    result.current.interestMutation.mutate({ id: 1 });
  });

  await waitFor(() => {
    expect(result.current.interestMutation.isError).toBe(true);
  });
});
```

## Testing Form Hooks

```javascript
test('validates form before saving', async () => {
  const validate = jest.fn().mockReturnValue(true);
  const saveFn = jest.fn().mockResolvedValue({ ok: true });

  const { result } = renderHook(() => useProfileForm({
    validate,
  }), {
    wrapper: TestWrapper,
    initialProps: {
      registration: { first_name: 'Test' },
    },
  });

  // Update a field
  act(() => {
    result.current.updateField('last_name', 'User');
  });

  // Save
  await act(async () => {
    await result.current.save(saveFn, 'Saved!');
  });

  expect(validate).toHaveBeenCalled();
  expect(saveFn).toHaveBeenCalledWith(
    expect.objectContaining({ first_name: 'Test', last_name: 'User' })
  );
});
```

## Mocking WebSocket Events

```javascript
test('handles incoming chat message via WebSocket', async () => {
  const { result } = renderHook(() => useChat(), { wrapper });

  // Simulate WebSocket event
  act(() => {
    socketService.simulateEvent('chat_message', {
      conversation_id: 1,
      content: 'Hello!',
      sender: { id: 2 },
    });
  });

  await waitFor(() => {
    const conversations = result.current.conversations;
    expect(conversations).toEqual(
      expect.arrayContaining([
        expect.objectContaining({
          last_message: expect.objectContaining({
            content: 'Hello!',
          }),
        }),
      ])
    );
  });
});
```

## Common Hook Testing Patterns

| Pattern | What to Test | Example |
|---------|-------------|---------|
| Initial state | Return values before any effect runs | isLoading is true, data is empty |
| Success state | Return values after API resolves | isLoading is false, data matches mock |
| Error state | Return values after API rejects | error is set, data is unchanged |
| State transitions | Calling a function changes state | updateField changes formState |
| Side effects | Calling a function triggers API call | save calls the saveFn parameter |
| Unmount | Hook cleans up on unmount | No warnings after unmount + async callback |
| Race conditions | Multiple state changes in sequence | Tab switch during fetch |

## Testing Async Behavior

```javascript
// Use fake timers for timeout-based hooks
jest.useFakeTimers();

test('delays refetch after preference save', async () => {
  const { result } = renderHook(() => useMatchesLifecycle(mockProfilesQ), { wrapper });

  // Trigger the effect
  act(() => {
    result.current.handleModeLogic('A');
  });

  // Fast-forward 1 second (the delay)
  act(() => {
    jest.advanceTimersByTime(1000);
  });

  // Verify refetch was called after delay
  expect(mockProfilesQ.refetch).toHaveBeenCalled();
});

jest.useRealTimers();
```

## Common Mistakes

1. **Not wrapping async updates in `act()`** -- React Testing Library requires `act()` around state changes. Forgetting it causes warnings and potentially missing assertions.

2. **Testing library internals instead of behavior** -- Testing that `useQuery` was called with certain arguments instead of testing what the hook returns.

3. **Missing cleanup between tests** -- Mocks and query caches persist between tests. Use `afterEach` to clear them.

4. **Testing too many things in one test** -- One test should verify one behavior. A 50-line test that checks 10 things is hard to debug when it fails.

```javascript
// BAD -- testing too much
test('hook works', () => { /* 50 lines, 10 assertions */ });

// GOOD -- one behavior per test
test('returns loading state initially', () => { });
test('returns profiles on success', () => { });
test('returns error on API failure', () => { });
```

## Where To Go Next

- [Testing Strategy](./01-testing-strategy.md) -- Overall testing philosophy
- [Mock and Test Wrapper Setup](./03-mock-and-test-wrapper-setup.md) -- Test infrastructure
- [Custom Hooks Overview](../08-hooks-and-patterns/01-custom-hooks-overview.md) -- Hook architecture
