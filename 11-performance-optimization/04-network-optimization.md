# Network Optimization -- Making Every Request Count

## Why Network Optimization Matters

Mobile networks are unreliable. Users switch between WiFi and cellular, enter tunnels, travel in subways, and use metered data plans. A social app that ignores network conditions will:

- Crash when the network drops during an API call
- Show spinners forever when offline
- Waste data by re-fetching unchanged data
- Time out on slow connections without retrying

Network optimization is not just about speed -- it is about resilience. The app should work as well as possible under any network condition.

## The Network Strategy

```mermaid
flowchart TD
    subgraph Online["Online Behavior"]
        Fetch["Normal API calls\nwith caching"]
        BG["Background refetch\nwhen data is stale"]
        Reconnect["Reconnect WebSocket\nfor real-time updates"]
    end

    subgraph Offline["Offline Behavior"]
        Cache["Show cached data\nfrom AsyncStorage"]
        Queue["Queue mutations\nfor later replay"]
        Read["Read receipts deferred\nmark when online"]
    end

    subgraph Slow["Slow Connection Behavior"]
        CRetries["Exponential backoff\n1s, 2s, 4s, 8s"]
        Timeout["90s global timeout\n+ retry on timeout"]
        Compress["Request deduplication\nsame key = same request"]
    end

    Network{"Network\nStatus?"} -->|"Online"| Online
    Network -->|"Offline"| Offline
    Network -->|"Slow"| Slow
```

## Offline-First Mode

TanStack Query's `networkMode: 'offlineFirst'` is the foundation:

```javascript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      networkMode: 'offlineFirst',  // Show cache immediately, even offline
    },
    mutations: {
      networkMode: 'offlineFirst',
    },
  },
});
```

**How offline-first works:**

| State | Behavior |
|-------|----------|
| Fully online | Fetch normally, cache results |
| Slow/spotty | Return cached data (if any), refetch in background |
| Fully offline | Return cached data immediately, queue mutations |
| Reconnecting | Refetch stale queries, replay queued mutations |

## Exponential Backoff for Retries

When network requests fail, retry with increasing delays:

```javascript
const withRetry = (fn, maxAttempts = 4, baseDelay = 1000) => {
  const attempt = (n) =>
    fn().catch(err => {
      if (n < maxAttempts && isNetworkError(err)) {
        // Exponential delay: 1s, 2s, 4s, 8s
        const delay = baseDelay * Math.pow(2, n - 1);
        return new Promise(res => setTimeout(res, delay))
          .then(() => attempt(n + 1));
      }
      throw err;  // Give up after max attempts
    });
  return attempt(1);
};
```

**Why exponential backoff?**
- Avoids thundering herd (100 clients all retrying simultaneously)
- Gives the network time to recover
- Does not waste battery on constant retries

## Request Deduplication

TanStack Query deduplicates identical in-flight requests automatically:

```javascript
// Two components both mount and request the same data
// Result: only ONE network request is made
ComponentA: useQuery({ queryKey: ['matches', 'all'], queryFn: fetchMatches })
ComponentB: useQuery({ queryKey: ['matches', 'all'], queryFn: fetchMatches })
// Both share the same cache entry and response
```

**Manual deduplication for custom API calls:**

```javascript
const pendingRequests = new Map();

const deduplicatedFetch = async (url, options = {}) => {
  const key = url + JSON.stringify(options);

  // If a request for this URL is already in-flight, wait for it
  if (pendingRequests.has(key)) {
    return pendingRequests.get(key);
  }

  // Start new request and store the promise
  const promise = fetch(url, options).finally(() => {
    pendingRequests.delete(key);
  });
  pendingRequests.set(key, promise);

  return promise;
};
```

## Timeout Strategy

All API calls have a timeout to prevent hanging requests:

```javascript
const fetchWithTimeout = (url, options = {}, timeout = 30000) => {
  const controller = new AbortController();
  const timer = setTimeout(() => controller.abort(), timeout);

  return fetch(url, {
    ...options,
    signal: controller.signal,
  }).finally(() => clearTimeout(timer));
};
```

**Timeout values by request type:**

| Request Type | Timeout | Reasoning |
|-------------|---------|-----------|
| Simple GET (list) | 15 seconds | Most API calls complete in 2-5 seconds |
| POST mutation | 30 seconds | Write operations may take longer |
| Media upload | 120 seconds | Image uploads need more time |
| Payment | 60 seconds | Payment gateways can be slow |

## Network Error Handling

```javascript
const normalizeNetworkError = (error) => {
  if (error.message === 'Network request failed') {
    return {
      ok: false,
      message: 'Check your internet connection',
      type: 'NETWORK_ERROR',
    };
  }
  if (error.name === 'AbortError') {
    return {
      ok: false,
      message: 'Request timed out. Please try again.',
      type: 'TIMEOUT',
    };
  }
  return {
    ok: false,
    message: 'Something went wrong',
    type: 'UNKNOWN',
  };
};
```

## Connection Awareness with NetInfo

```javascript
import NetInfo from '@react-native-community/netinfo';

// Monitor connection state
useEffect(() => {
  const unsubscribe = NetInfo.addEventListener(state => {
    if (state.isConnected && !wasConnected) {
      // Just came back online -- refetch stale queries
      queryClient.refetchQueries({
        predicate: query => query.isStale(),
      });
      // Reconnect WebSocket
      socketService.connect();
    }
    if (!state.isConnected && wasConnected) {
      // Just went offline -- disconnect WebSocket
      socketService.disconnect();
    }
    wasConnected = state.isConnected;
  });

  return () => unsubscribe();
}, []);
```

## Network Request Lifecycle

```mermaid
flowchart LR
    Start["Request starts"] --> Dedup{"Same request\nin-flight?"}
    Dedup -->|"Yes"| Wait["Wait for existing\nrequest to complete"]
    Dedup -->|"No"| StartFetch["Fetch from API\nwith timeout"]
    
    StartFetch --> Timeout{"Timed out?"}
    Timeout -->|"Yes"| Retry["Retry with backoff\n(up to 4 attempts)"]
    Timeout -->|"No"| Success["Return response\nCache result"]
    
    Retry -->|"All failed"| Error["Show error\n'Check connection'"]
    Success --> Complete["Done"]
```

## Data Saver Mode

On metered connections, reduce data usage:

```javascript
const useDataSaver = () => {
  const [isDataSaver, setIsDataSaver] = useState(false);

  useEffect(() => {
    NetInfo.fetch().then(state => {
      // Check if user is on metered connection
      if (state.details?.isConnectionExpensive) {
        setIsDataSaver(true);
      }
    });
  }, []);

  return {
    isDataSaver,
    // In data saver mode:
    // - Load thumbnail images only, not full resolution
    // - Disable auto-play of animations
    // - Reduce prefetch distance for lists
    // - Skip background refetch
  };
};
```

## Common Mistakes

1. **No timeout on API calls** -- Without timeout, a request can hang indefinitely, blocking the UI forever.

2. **Retrying on 4xx errors** -- Retrying a 401 (unauthorized) or 403 (forbidden) will never succeed. Only retry 5xx and network errors.

3. **Not handling reconnection gracefully** -- When the network returns, the app should automatically reconnect WebSocket and refetch stale data. Not doing so leaves the app in a broken state.

4. **Fetching the same data multiple times** -- Without deduplication, every component that mounts triggers its own API call for the same data.

## Where To Go Next

- [Caching Strategy](./01-caching-strategy.md) -- Data caching for performance
- [API Client Architecture](../04-api-services/01-api-client-architecture.md) -- The API layer under the network
- [Retry and Timeout Strategy](../04-api-services/03-retry-and-timeout-strategy.md) -- Detailed retry configuration
