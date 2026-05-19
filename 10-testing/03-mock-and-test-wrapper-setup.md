# Mock and Test Wrapper Setup -- Test Infrastructure

## Why Test Infrastructure Matters

Every test in the app needs a consistent execution environment. Without a shared test wrapper, each test would need to set up QueryClient, AuthContext, ToastProvider, and other providers from scratch. This leads to:
- Duplicated setup code across tests
- Inconsistent configurations (one test uses retry, another doesn't)
- Hard-to-debug failures (was it my code or the setup?)

The TestWrapper standardizes the test environment so every test runs in the same context.

## The TestWrapper

```javascript
import React from 'react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { AuthContext } from '../src/context/AuthContext';
import { ToastProvider } from '../src/components/ToastProvider';
import { UserContext } from '../src/context/UserContext';

// Mock auth context with default values
const defaultAuth = {
  isAuthenticated: true,
  user: { id: 1, name: 'Test User' },
  isLoading: false,
  login: jest.fn(),
  logout: jest.fn(),
};

// Mock user context
const defaultUser = {
  registration: {},
  updateRegistrationBatch: jest.fn(),
  hydrateProfile: jest.fn(),
};

// Create a fresh QueryClient for each test
const createTestQueryClient = () => new QueryClient({
  defaultOptions: {
    queries: {
      retry: false,         // No retries in tests
      gcTime: 0,            // No garbage collection delay
    },
    mutations: {
      retry: false,
    },
  },
});

const TestWrapper = ({
  children,
  authContext = defaultAuth,
  userContext = defaultUser,
  queryClient = createTestQueryClient(),
}) => (
  <QueryClientProvider client={queryClient}>
    <AuthContext.Provider value={authContext}>
      <UserContext.Provider value={userContext}>
        <ToastProvider>
          {children}
        </ToastProvider>
      </UserContext.Provider>
    </AuthContext.Provider>
  </QueryClientProvider>
);
```

## What Each Provider Does in Tests

| Provider | Purpose in Tests | Why Needed |
|----------|-----------------|------------|
| QueryClientProvider | Provides TanStack Query context | Hooks using useQuery/useMutation need this |
| AuthContext.Provider | Provides auth state | Hooks checking isAuthenticated need this |
| UserContext.Provider | Provides user profile data | Form hooks and profile hooks need this |
| ToastProvider | Provides toast methods | Hooks showing feedback need this |

## Using the TestWrapper

```javascript
// Basic usage
const { result } = renderHook(() => useMatches('all'), {
  wrapper: TestWrapper,
});

// With custom context values
const customAuth = {
  isAuthenticated: false,  // Test unauthenticated flow
  user: null,
};

const { result } = renderHook(() => useProtectedHook(), {
  wrapper: ({ children }) => (
    <TestWrapper authContext={customAuth}>
      {children}
    </TestWrapper>
  ),
});
```

## Mocking API Services

API services are mocked at the module level:

```javascript
// __mocks__/matchesService.js
export const matchesService = {
  getMatches: jest.fn(),
  getProfileDetail: jest.fn(),
  sendInterest: jest.fn(),
  shortlistProfile: jest.fn(),
  blockProfile: jest.fn(),
};

// In the test
jest.mock('../src/services/matchesService', () => ({
  __esModule: true,
  ...jest.requireActual('../src/services/matchesService'),
  getMatches: jest.fn().mockResolvedValue(mockResponse),
}));
```

## Mocking Navigation

```javascript
const mockNavigation = {
  navigate: jest.fn(),
  goBack: jest.fn(),
  replace: jest.fn(),
  setOptions: jest.fn(),
};

// For hooks that use useNavigation()
jest.mock('@react-navigation/native', () => ({
  ...jest.requireActual('@react-navigation/native'),
  useNavigation: () => mockNavigation,
}));
```

## Mocking AsyncStorage

```javascript
// __mocks__/asyncStorage.js
const store = {};

export const AsyncStorageMock = {
  getItem: jest.fn(async (key) => store[key] || null),
  setItem: jest.fn(async (key, value) => { store[key] = value; }),
  removeItem: jest.fn(async (key) => { delete store[key]; }),
  clear: jest.fn(async () => { Object.keys(store).forEach(k => delete store[k]); }),
};
```

## React Native Mocks

React Native components and APIs need mocks:

```javascript
// __mocks__/react-native.js (override the default mock)
jest.mock('react-native', () => {
  const RN = jest.requireActual('react-native');
  RN.Dimensions.get = jest.fn().mockReturnValue({
    width: 375,
    height: 812,
  });
  RN.Platform.OS = 'ios';
  return RN;
});
```

## Test Setup File (jest-setup.js)

```javascript
// jest-setup.js
import './jest-setup'; // Imports all mocks

// Mock expo modules
jest.mock('expo-secure-store', () => ({
  setItemAsync: jest.fn(),
  getItemAsync: jest.fn().mockResolvedValue(null),
  deleteItemAsync: jest.fn(),
}));

jest.mock('expo-localization', () => ({
  getLocales: () => [{ languageCode: 'en' }],
}));

// Clear all mocks between tests
beforeEach(() => {
  jest.clearAllMocks();
});

// Silence specific console errors in tests
const originalError = console.error;
beforeAll(() => {
  console.error = (...args) => {
    if (/Warning.*not wrapped in act/.test(args[0])) return;
    if /Warning.*ReactDOM.render is no longer supported/.test(args[0])) return;
    originalError.call(console, ...args);
  };
});

afterAll(() => {
  console.error = originalError;
});
```

## Creating a Test Helper Library

```javascript
// test-utils.js
import { renderHook, render } from '@testing-library/react-native';
import { TestWrapper, createTestQueryClient } from './TestWrapper';

// Custom render function with TestWrapper
const renderWithProviders = (ui, options = {}) => {
  const wrapper = ({ children }) => (
    <TestWrapper {...options}>{children}</TestWrapper>
  );
  return render(ui, { wrapper, ...options });
};

// Custom renderHook with TestWrapper
const renderHookWithProviders = (hook, options = {}) => {
  const wrapper = ({ children }) => (
    <TestWrapper {...options}>{children}</TestWrapper>
  );
  return renderHook(hook, { wrapper, ...options });
};

export { renderWithProviders, renderHookWithProviders };
```

## Common Mistakes

1. **Not cleaning up between tests** -- Mock state and query cache persist. Use `jest.clearAllMocks()` in `beforeEach` and create a fresh QueryClient for each test.

2. **Overriding React Native mocks incorrectly** -- When using `jest.mock('react-native')`, it replaces everything. Use `jest.requireActual` to preserve the parts you do not need to override.

3. **Global mocks in setup file causing confusion** -- If a mock is too generic, tests may pass with incorrect assumptions. Mock specifically what each test needs.

4. **Mocking too much** -- If a test mocks 10 modules, it is testing nothing real. Mock only at the API boundary and use real implementations for everything else.

## Where To Go Next

- [Testing Strategy](./01-testing-strategy.md) -- Overall testing philosophy
- [Hook Testing Patterns](./02-hook-testing-patterns.md) -- How to test custom hooks
- [Jest Configuration](../../jest.config.js) -- Jest config file
