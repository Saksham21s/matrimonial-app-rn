# API Client Architecture

## Centralized HTTP Client

The `apiClient` is a singleton object that wraps the native `fetch` API with:

-   Automatic token injection
-   Language header injection
-   Request timeout with AbortController
-   Exponential backoff retry
-   Automatic 401 token refresh
-   Unified error handling and normalization

## Request Pipeline

```mermaid
sequenceDiagram
    participant S as Service
    participant AC as apiClient
    participant SS as SecureStore
    participant API as Backend API

    S->>AC: request(endpoint, options)
    AC->>AC: Normalize URL & endpoint
    AC->>SS: getItem(ACCESS_TOKEN)
    SS-->>AC: token

    alt Is Auth Route
        AC->>AC: Skip Authorization header
    else
        AC->>AC: Add Bearer token
    end

    AC->>AC: Add Accept-Language header
    AC->>AC: Set Content-Type (skip for FormData)

    AC->>AC: withRetry -> withTimeout -> fetch()

    alt HTTP 401 & Not Auth Route
        AC->>AC: handleRefreshToken()
        AC->>SS: getItem(REFRESH_TOKEN)
        AC->>API: POST /auth/token/refresh/
        API-->>AC: New access token
        AC->>SS: setItem(new token)
        AC->>AC: Retry original request
    end

    alt Network Error
        AC->>AC: Retry with backoff (max 4 attempts)
    end

    AC-->>S: Standardized response { ok, status, data, message, errors }
```

## Response Normalization

All responses return a consistent structure:

```typescript
interface ApiResponse {
  ok: boolean;
  status: number;
  data: Record<string, unknown> | null;
  message: string;
  errors: Record<string, string[]>;
  code: string | null;
  isAborted?: boolean;
}
```

## Timeout Management

```typescript
const withTimeout = (fetchCall, timeoutMs = 90000, externalSignal = null) => {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), timeoutMs);

  // Merge external signal (e.g., from TanStack Query's signal)
  if (externalSignal) {
    externalSignal.addEventListener('abort', () => controller.abort(), { once: true });
  }

  return fetchCall(controller.signal)
    .finally(() => clearTimeout(timeoutId));
};
```

Aborts are caught and returned as a friendly error, not a thrown exception:

```typescript
if (isAbort) {
  return {
    ok: false,
    status: 0,
    isAborted: true,
    message: 'Request timeout. Please try again.',
    code: 'ABORTED',
  };
}
```

## HTTP Methods

```typescript
const apiClient = {
  get: (endpoint, options) => apiClient.request(endpoint, { ...options, method: 'GET' }),
  post: (endpoint, body, options) => apiClient.request(endpoint, {
    ...options, method: 'POST',
    body: isFormData(body) ? body : JSON.stringify(body),
  }),
  put: (endpoint, body, options) => apiClient.request(endpoint, { ...options, method: 'PUT', body: JSON.stringify(body) }),
  patch: (endpoint, body, options) => apiClient.request(endpoint, { ...options, method: 'PATCH', body: JSON.stringify(body) }),
  delete: (endpoint, options) => apiClient.request(endpoint, { ...options, method: 'DELETE' }),
};
```

## FormData Support

FormData bodies are detected and handled specially -- Content-Type is deleted so fetch sets the correct multipart boundary automatically:

```typescript
const isFormData = (val) => !!(val && typeof val.append === 'function');

if (isFormDataBody) {
  delete headers['Content-Type']; // Let fetch set it automatically
}
```

## Related Documents

- [Token Refresh Mechanism](./02-token-refresh-mechanism.md)
- [Retry and Timeout Strategy](./03-retry-and-timeout-strategy.md)
- [Error Handling Utilities](../utils/errorUtils.md)
