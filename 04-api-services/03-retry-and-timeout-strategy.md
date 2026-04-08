# Retry and Timeout Strategy

## Retry with Exponential Backoff

Network requests are retried with exponential backoff for transient failures only (not HTTP 4xx/5xx):

```typescript
const withRetry = (fn, maxAttempts = 4, baseDelay = 1000) => {
  const attempt = (n) =>
    fn().catch(err => {
      const isNetwork = isNetworkError(err);

      if (n < maxAttempts && isNetwork) {
        const delay = baseDelay * 2 ** (n - 1); // 1s, 2s, 4s, 8s
        return new Promise(res => setTimeout(res, delay))
          .then(() => attempt(n + 1));
      }
      throw err;
    });

  return attempt(1);
};
```

### What Triggers a Retry?

```typescript
const isNetworkError = (err) => {
  const msg = err?.message?.toLowerCase() || '';
  return err?.code === 'NETWORK_ERROR' ||
    msg.includes('network request failed') ||
    msg.includes('failed to connect') ||
    msg.includes('timeout') ||
    msg.includes('socket');
};
```

### Retry Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Backend API

    C->>API: Request (attempt 1)
    API-->>C: Network Error
    C->>C: Wait 1s

    C->>API: Request (attempt 2)
    API-->>C: Network Error
    C->>C: Wait 2s

    C->>API: Request (attempt 3)
    API-->>C: Network Error
    C->>C: Wait 4s

    C->>API: Request (attempt 4)
    API-->>C: Success
    Note over C: Max 4 attempts
```

## Timeout Strategy

### Default Timeout

All requests have a 90-second timeout:

```typescript
const REQUEST_TIMEOUT = config.api.timeout || 90000;
```

### AbortController-based Timeout

Uses AbortController for clean cancellation:

```typescript
const withTimeout = (fetchCall, timeoutMs, externalSignal = null) => {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), timeoutMs);

  // Merge with TanStack Query's signal for cancellation
  if (externalSignal) {
    if (externalSignal.aborted) controller.abort();
    else if (typeof externalSignal.addEventListener === 'function') {
      externalSignal.addEventListener('abort', () => controller.abort(), { once: true });
    }
  }

  return fetchCall(controller.signal)
    .finally(() => clearTimeout(timeoutId));
};
```

### Signal Propagation

TanStack Query passes its own AbortSignal to query functions. This signal is merged with the timeout signal, allowing:

-   **Component unmount**: Query is cancelled when component unmounts
-   **Screen navigation**: In-flight requests are aborted
-   **Timeout**: Long-running requests are terminated

```typescript
const profileQ = useQuery({
  queryKey: ['profileDetail', profileId],
  queryFn: ({ signal }) => matchesService.getProfileDetail(profileId, signal),
  // signal is passed down through apiClient
});
```

## TanStack Query Retry vs Network Retry

The app has two retry layers:

| Layer | Retries | What It Handles |
|-------|---------|-----------------|
| TanStack Query | 2 retries | Stale data, query refetches, background sync |
| apiClient withRetry | 4 retries | Critical user actions, priority data fetches |

This dual layer ensures that:
-   Background refetches (e.g., profile refresh on screen focus) use TanStack Query's retry
-   Critical user actions (interest send, message) use apiClient's more aggressive retry

## Related Documents

- [API Client Architecture](./01-api-client-architecture.md)
- [Network Optimization](../11-performance-optimization/04-network-optimization.md)
