# Notification Sync -- Real-Time Updates & Unread Tracking

## Why This Exists

Push notifications from FCM handle the "delivery" side. But the app also needs to:
- **Sync unread counts** in real-time (badge on tab bar)
- **Mark notifications as read** optimistically (no loading spinner)
- **Display notification list** with pagination
- **Handle notification taps** (navigate to the relevant screen)
- **Sync across devices** (marking read on one device should reflect on another)

This is handled by a combination of WebSocket events, TanStack Query cache management, and the `NotificationContext` provider.

## Architecture

```mermaid
flowchart TD
    subgraph Providers["Providers"]
        NotifProvider["NotificationProvider"]
        FCM["FCM Setup (App.js)"]
    end
    
    subgraph Hooks["Hooks"]
        useNotifSync["useNotificationSync
        WebSocket listener"]
        useNotifs["useNotifications
        Query + actions"]
    end

    subgraph Queries["TanStack Queries"]
        UnreadQ["useQuery
        queryKeys.notifications.unreadCount
        staleTime: 0"]
        NotifListQ["useInfiniteQuery
        queryKeys.notifications.list
        Paginated notification history"]
    end

    subgraph WS["WebSocket Events"]
        Notif["notification"]
        NewMatch["new_match"]
        Interest["interest_received / accepted"]
    end

    FCM -->|Foreground message| NotifProvider
    WS --> NotifProvider
    NotifProvider --> useNotifSync
    NotifProvider --> useNotifs
    useNotifSync -->|invalidate| UnreadQ
    useNotifSync -->|invalidate| NotifListQ
    useNotifSync -->|invalidate| MatchesQ["Matches
    (on new_match/interest_accepted)"]
    useNotifs --> UnreadQ
    useNotifs --> NotifListQ
```

## WebSocket Notification Sync

The `useNotificationSync` hook listens for WebSocket events and invalidates relevant queries:

```typescript
// From NotificationContext.js -- real-time sync
export const useNotificationSync = () => {
    const { isAuthenticated } = useAuth();
    const queryClient = useQueryClient();

    useEffect(() => {
        if (!isAuthenticated) return;

        const removeListener = socketService.addListener({
            onMessage: payload => {
                const type = payload.type;

                const isNotif = [
                    'notification',
                    'new_match',
                    'like',
                    'interest_received',
                    'interest_accepted'
                ].includes(type);

                if (isNotif) {
                    // 1. Invalidate unread count (triggers badge update)
                    queryClient.invalidateQueries({
                        queryKey: queryKeys.notifications.unreadCount()
                    });

                    // 2. Invalidate notification list (show new notification)
                    queryClient.invalidateQueries({
                        queryKey: queryKeys.notifications.list()
                    });

                    // 3. If match-related, also invalidate matches queries
                    if (['new_match', 'interest_accepted', 'interest_received'].includes(type)) {
                        queryClient.invalidateQueries({ queryKey: queryKeys.matches.all });
                        queryClient.invalidateQueries({ queryKey: queryKeys.matches.stats() });
                    }
                }
            }
        });

        return () => removeListener();
    }, [isAuthenticated, queryClient]);
};
```

### Event-to-Query Mapping

| WebSocket Event | Invalidated Queries | UI Effect |
|----------------|-------------------|-----------|
| `notification` | `notifications.unreadCount`, `notifications.list` | Badge updates, new notification appears in list |
| `new_match` | `notifications.*`, `matches.all`, `matches.stats()` | Badge updates, new match appears in feed |
| `interest_received` | `notifications.*`, `matches.all`, `matches.stats()` | Badge updates, interest received tab updates |
| `interest_accepted` | `notifications.*`, `matches.all`, `matches.stats()` | Badge updates, new connection appears |
| `like` | `notifications.*` | Badge updates |

## Unread Count Query

The unread count is a standalone query with `staleTime: 0` (always considered stale, refetches on focus):

```typescript
// From NotificationContext.js -- unread count
const unreadQ = useQuery({
    queryKey: queryKeys.notifications.unreadCount(),
    queryFn: ({ signal }) => {
        return notificationService.getUnreadCount(signal).then(res => {
            const dataObj = res?.data?.data || res?.data;
            return res?.ok
                ? dataObj?.count !== undefined
                    ? dataObj.count
                    : dataObj?.unread_count !== undefined
                        ? dataObj.unread_count
                        : 0
                : 0;
        }).catch(() => 0);
    },
    enabled: !!isAuthenticated && !isPrimaryLoading,
    staleTime: 0,  // Always fresh
});
```

The fallback chain (`count` -> `unread_count` -> `0`) handles different API response shapes across endpoints.

## Mark As Read with Optimistic Updates

The `markAsRead` callback updates the query cache optimistically for instant UI feedback:

```typescript
// From NotificationContext.js -- mark as read
const markAsRead = useCallback(id => {
    // Step 1: Optimistic cache update (mark item as read)
    queryClient.setQueryData(queryKeys.notifications.list(), old => {
        if (!old) return old;
        
        if (old.pages) {
            return {
                ...old,
                pages: old.pages.map(page => {
                    // Update page.items (from select transform)
                    let updatedItems = page.items?.map(item =>
                        item.id === id ? { ...item, is_read: true } : item
                    );
                    // Update page.data.data.results (raw API response)
                    let updatedResults = page.data?.data?.results?.map(item =>
                        item.id === id ? { ...item, is_read: true } : item
                    );
                    
                    return {
                        ...page,
                        items: updatedItems,
                        data: updatedResults ? {
                            ...page.data,
                            data: { ...page.data.data, results: updatedResults }
                        } : page.data
                    };
                })
            };
        }
        return old;
    });

    // Step 2: Optimistically decrement unread count
    queryClient.setQueryData(queryKeys.notifications.unreadCount(), prev => 
        Math.max(0, (prev || 0) - 1)
    );

    // Step 3: API call (fire and forget, rollback on error)
    notificationService.markAsRead(id).catch(err => {
        logger.error('Failed to mark notification as read', err);
        // Rollback: invalidate all notification queries
        queryClient.invalidateQueries({ queryKey: queryKeys.notifications.all });
    });
}, [queryClient]);
```

### Mark All As Read

```typescript
const markAllAsRead = useCallback(() => {
    // Optimistic: mark all as read in cache
    queryClient.setQueryData(queryKeys.notifications.list(), old => {
        if (!old) return old;
        if (old.pages) {
            return {
                ...old,
                pages: old.pages.map(page => ({
                    ...page,
                    items: page.items?.map(item => ({ ...item, is_read: true })),
                    data: page.data?.data?.results ? {
                        ...page.data,
                        data: { ...page.data.data, results: page.data.data.results.map(r => ({ ...r, is_read: true })) }
                    } : page.data
                }))
            };
        }
        return old;
    });
    
    // Reset unread count to 0
    queryClient.setQueryData(queryKeys.notifications.unreadCount(), 0);
    
    // API call
    notificationService.markAllAsRead().catch(err => {
        logger.error('Mark all as read failed', err);
        queryClient.invalidateQueries({ queryKey: queryKeys.notifications.all });
    });
}, [queryClient]);
```

## Notification List with Pagination

```typescript
// From useNotifications.js -- infinite query
const notifQ = useInfiniteQuery({
    queryKey: queryKeys.notifications.list(),
    queryFn: ({ pageParam = 1 }) => {
        return notificationService.getNotifications({ page: pageParam }).then(res => {
            if (!res.ok) throw new Error(res.message);
            return { ...res, _pageParam: pageParam };
        });
    },
    getNextPageParam: (lastPage) => {
        if (!lastPage?.ok) return undefined;
        const res = lastPage.data?.data || {};
        const items = res.results || (Array.isArray(res) ? res : []);
        if (items.length === 0) return undefined;
        
        const next = res.next || res.next_page_url;
        if (next) {
            const match = next.match(/[?&](?:page|cursor|offset)=(\d+)/);
            if (match) return parseInt(match[1], 10);
        }
        if (res.current_page < res.last_page) return res.current_page + 1;
        return undefined;
    },
    initialPageParam: 1,
    staleTime: 30000,
    select: (data) => ({
        ...data,
        pages: data.pages.map(page => ({
            ...page,
            items: (page.data?.data?.results || (Array.isArray(page.data?.data) ? page.data.data : [])),
        })),
    }),
});
```

### Deduplication

Notifications from the server may include duplicates due to cache invalidation timing. The hook deduplicates by ID:

```typescript
// From useNotifications.js -- deduplication
const rawNotifications = notifQ.data?.pages?.flatMap(page => page.items) || [];
const notifications = [];
const seenIds = new Set();
rawNotifications.forEach(item => {
    if (item && item.id) {
        const idStr = String(item.id);
        if (!seenIds.has(idStr)) {
            seenIds.add(idStr);
            notifications.push(item);
        }
    }
});
```

## Notification Service API

```typescript
// From notificationService.js
export const notificationService = {
    getNotifications: (params = {}) => apiClient.get(NOTIFICATION_ROUTES.list, { params }),
    markAllAsRead: () => apiClient.post(NOTIFICATION_ROUTES.markAllRead),
    markAsRead: (id) => apiClient.post(NOTIFICATION_ROUTES.markRead(id)),
    getUnreadCount: (params = {}) => apiClient.get(NOTIFICATION_ROUTES.unreadCount, { params }),
};
```

## Integration with Tab Bar

The unread count is displayed as a badge on the Activity/Notifications tab:

```typescript
// In TabNavigator -- badge rendering
const { unreadCount } = useNotificationContext();
const { unreadCount: chatUnread } = useChat();

<Tab.Screen 
    name="ActivityTab"
    component={ActivityNavigator}
    options={{
        tabBarBadge: unreadCount > 0 ? unreadCount : undefined,
    }}
/>
```

## Lessons Learned

### 1. Optimistic Update Must Handle Both `items` and `results`

The cache structure after the `select` transform contains both `page.items` (transformed) and `page.data.data.results` (raw). The mark-as-read handler updates BOTH paths to ensure the UI reflects the change regardless of which structure is read.

### 2. Unread Count Can Be Negative

The `Math.max(0, (prev || 0) - 1)` guard prevents the unread count from going negative. This can happen when:
- Multiple WebSocket events arrive simultaneously
- The user marks a notification as read that was already decremented by a sync event
- Race conditions between optimistic and server state

### 3. Infinite Query for Notifications Needs Careful `getNextPageParam`

The notification pagination handler checks for multiple `next` URL patterns and falls back to `current_page + 1`. It also prevents infinite loading by checking `items.length === 0` and comparing `nextPage` against `lastPage._pageParam` to prevent duplicate page fetches.

### 4. WebSocket Events Trigger Cascade Invalidations

A single `new_match` WebSocket event triggers invalidation of:
- `notifications.unreadCount`
- `notifications.list`
- `matches.all`
- `matches.stats()`

This is intentional but can cause multiple simultaneous API calls. The `refetchType: 'none'` option is NOT used here because we want the refetch to happen immediately for real-time badge updates.

## Related Documents

- [FCM Integration](./01-fcm-integration.md) -- Push notification delivery setup
- [Chat Real-time Sync](../../03-state-management/04-chat-realtime-sync.md) -- WebSocket event handling patterns
- [WebSocket Service](../../04-api-services/04-websocket-service.md) -- Socket connection management
- [Tab Navigator Badge](../../02-navigation/03-tab-navigator.md) -- Badge display in tab bar
