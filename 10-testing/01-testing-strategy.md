# Testing Strategy -- Building Confidence Through Automated Tests

## Why Testing Matters

A social discovery app with hundreds of screens, dozens of API endpoints, and complex state management cannot be manually tested after every change. Automated testing is not optional -- it is how you ship changes without breaking existing features.

The testing strategy answers three questions:

1. **What to test** -- Which parts of the app provide the most value when tested
2. **How to test** -- Which tools and patterns to use for each type of test
3. **When to test** -- When tests run (CI, pre-commit, on demand)

## The Testing Pyramid

```mermaid
flowchart TD
    subgraph E2E["E2E Tests (Few)"]
        E2E1["Full user flows\nLogin -> Browse -> Interact"]
        E2E2["Critical paths\nPayment flow, Registration"]
    end

    subgraph Integration["Integration Tests (Some)"]
        INT1["Hook + Component\nuseMatches renders correctly"]
        INT2["Context + Query\nAuthContext works with API"]
    end

    subgraph Unit["Unit Tests (Many)"]
        U1["Utility functions\nDate formatting, validation"]
        U2["Data mappers\nAPI response -> local state"]
        U3["Hooks (via renderHook)\nHook returns correct values"]
        U4["Components (shallow)\nRenders given props"]
    end

    Unit --> Integration --> E2E
    
    style Unit fill:#4CAF50
    style Integration fill:#FF9800
    style E2E fill:#f44336
```

## What We Test and What We Don't

### Test These

| Category | What to Test | Example |
|----------|-------------|---------|
| Utility functions | All pure functions | Date formatting, validation logic |
| Data mappers | API-to-local transformations | normalizeProfile, mapPartnerResponseToState |
| Custom hooks | Return values and state changes | useMatches returns correct data shape |
| Component rendering | Given props, renders correctly | MatchCard shows all required UI elements |
| Error states | Loading, empty, error, edge cases | EmptyState appears when data is empty |
| Interactions | User actions trigger correct callbacks | onInterest fires when button pressed |

### Do Not Test These

| Category | Why Not |
|----------|---------|
| TanStack Query internals | Library is tested by its authors |
| React Navigation internals | Library is tested by its authors |
| Design token values | Colors are visual, tested by reviewing |
| Third-party SDK wrappers | Trust the SDK, test your usage not the SDK |
| Layout/pixel perfect | Snapshot tests break on every design change |

## Testing Philosophy

### 1. Test Behavior, Not Implementation

```javascript
// BAD -- tests implementation details
test('calls setState with true', () => {
  expect(setStateMock).toHaveBeenCalledWith(true);
});

// GOOD -- tests behavior
test('shows loading indicator when fetching', () => {
  const { result } = renderHook(() => useMatches());
  expect(result.current.status.isLoading).toBe(true);
});
```

### 2. Mock at the Boundary

Mock the API service layer, not TanStack Query:

```javascript
// BAD -- mocking TanStack Query internals
jest.mock('@tanstack/react-query', () => ({
  useQuery: jest.fn().mockReturnValue({ data: mockData }),
}));

// GOOD -- mocking the service that tanstack calls
jest.mock('../services/matchesService', () => ({
  getMatches: jest.fn().mockResolvedValue(mockResponse),
}));
```

### 3. Test Real User Flows

```javascript
test('user can send interest and see optimistic update', async () => {
  // 1. Render matches feed with mock data
  // 2. Tap "Send Interest" on a profile
  // 3. Verify the profile shows as "interest sent" immediately
  // 4. Verify the API was called with correct params
});
```

## Test Organization

```javascript
project/
  src/
    __tests__/
      hooks/       # Hook tests (useMatches, useChat, etc.)
      unit/        # Utility tests (dateUtils, formatters, etc.)
      components/  # Component tests (MatchCard, etc.)
      integration/ # Integration tests
      mocks/       # Shared test mocks and wrappers
```

## Running Tests

| Command | What It Runs | When to Use |
|---------|-------------|-------------|
| `npm test` | All unit + integration tests | Before every commit |
| `npm test -- --watch` | Tests in watch mode | During development |
| `npm test -- --coverage` | Tests with coverage report | Before PR submission |
| `npm run test:ci` | Tests + linting | CI pipeline |

## Code Coverage Targets

| Metric | Target | What It Means |
|--------|--------|---------------|
| Line coverage | 80%+ | 80% of code lines are executed in tests |
| Branch coverage | 70%+ | 70% of if/else branches are tested |
| Function coverage | 80%+ | 80% of functions are called in tests |
| Statement coverage | 75%+ | 75% of statements are executed |

**Note:** Coverage is a metric, not a goal. 100% coverage does not mean bug-free code. Focus on testing critical paths, not hitting a number.

## The Test Wrapper

All tests need a consistent environment. The TestWrapper provides:

```javascript
<QueryClientProvider client={queryClient}>
  <AuthContext.Provider value={mockAuth}>
    <ToastProvider>
      {children}
    </ToastProvider>
  </AuthContext.Provider>
</QueryClientProvider>
```

See [Mock and Test Wrapper Setup](./03-mock-and-test-wrapper-setup.md) for the full implementation.

## Common Mistakes

1. **Testing only the happy path** -- The happy path (data loaded, no errors) is the easiest but least valuable test. Testing loading, error, and empty states catches real bugs.

2. **Over-mocking** -- Mocking everything makes tests pass but gives false confidence. Mock at the boundary (API layer), not at every intermediate layer.

3. **Flaky tests** -- Tests that depend on timing (setTimeout, animation) should use fake timers, not real waits.

4. **No CI integration** -- Tests that only run locally are not enforced. Every PR should run tests in CI.

## Where To Go Next

- [Hook Testing Patterns](./02-hook-testing-patterns.md) -- How to test custom hooks
- [Mock and Test Wrapper Setup](./03-mock-and-test-wrapper-setup.md) -- Test infrastructure setup
- [Testing Documentation](../../developer-doc/10-testing/) -- Full testing docs
