# Chat Real-time Sync

## Architecture Overview

The chat system uses a WebSocket-based real-time sync layer on top of TanStack Query's cached data. The architecture follows an event-driven pattern:

```mermaid
flowchart TD
    subgraph Client
        WS[SocketService]
        CS[ChatSync Hook]
        QC[QueryClient Cache]
        UI[Chat Screens]
    end
    subgraph Server
        WS_SRV[WebSocket Server]
        API[REST API]
    end

    WS_SRV -->|chat_message| WS
    WS_SRV -->|read_receipt| WS
    WS_SRV -->|user_online| WS
    WS_SRV -->|new_match| WS

    WS --> CS
    CS -->|invalidateQueries| QC
    CS -->|setQueryData| QC
    QC --> UI
    UI -->|sendMessage| WS
    UI -->|fetchMessages| API
```

## Event Handling

The `useChatSync()` hook subscribes to WebSocket events and updates the query cache accordingly:

### Message Events

```typescript
const isMsg = payload.type === 'chat_message' || payload.type === 'message_sent';

if (isMsg && payload.message) {
  const cid = String(payload.message.conversation || payload.message.conversation_id);

  // 1. Invalidate conversations list (to show new message preview)
  queryClient.invalidateQueries({ queryKey: queryKeys.chat.conversations() });

  // 2. Optimistically append to message cache
  queryClient.setQueryData(queryKeys.chat.messages(cid), (old) => {
    if (!old) return old;
    const serverMsgs = old.pages?.flatMap(page => page.data?.data?.results || []) || [];
    const exists = serverMsgs.some(m => String(m.id) === String(payload.message.id));

    if (exists) return old; // Deduplication

    // Append to first page
    const newPages = JSON.parse(JSON.stringify(old.pages));
    newPages[0].data.data.results = [payload.message, ...newPages[0].data.data.results];
    return { ...old, pages: newPages };
  });
}
```

### User Presence Events

```typescript
if (payload.type === 'user_online' || payload.type === 'user_offline') {
  const userId = payload.user_id || payload.profile_id;
  const isOnline = payload.is_online ?? (payload.type === 'user_online');

  queryClient.setQueryData(queryKeys.chat.userStatus(userId), {
    is_online: isOnline,
    last_seen: payload.last_seen,
  });
}
```

## App State Lifecycle

WebSocket connection is managed based on app foreground/background state:

```typescript
useEffect(() => {
  const sub = AppState.addEventListener('change', nextState => {
    if (nextState === 'background') {
      socketService.disconnect();
    } else if (nextState === 'active') {
      socketService.connect();
      // Refresh user statuses on return
      queryClient.invalidateQueries({
        predicate: query => query.queryKey[0] === 'chat' && query.queryKey[1] === 'userStatus'
      });
    }
  });
  return () => sub?.remove?.();
}, [queryClient]);
```

## Read Receipt Optimization

When a read receipt arrives, only the message read status is updated (not a full refetch):

```typescript
if (payload.type === 'message_read' || payload.type === 'read_receipt') {
  queryClient.setQueryData(queryKeys.chat.messages(cid), (old) => {
    if (!old?.pages) return old;
    const newPages = old.pages.map(page => ({
      ...page,
      data: {
        ...page.data,
        data: {
          ...page.data.data,
          results: page.data.data.results.map(m => {
            if (m.status !== 'read' && m.is_read !== true) {
              return { ...m, status: 'read', is_read: true };
            }
            return m;
          })
        }
      }
    }));
    return { ...old, pages: newPages };
  });
}
```

## Related Documents

- [WebSocket Service](../04-api-services/04-websocket-service.md)
- [Chat Feature Overview](../06-features/02-chat/01-overview.md)
- [Message Sync Mechanism](../06-features/02-chat/03-message-sync-mechanism.md)
