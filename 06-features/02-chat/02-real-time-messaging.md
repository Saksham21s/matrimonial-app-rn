# Real-Time Messaging -- WebSocket Lifecycle & Message Flow

## Connection Lifecycle

The WebSocket connection is managed by `useChatSync` inside `ChatProvider`. It follows a strict lifecycle tied to auth state and app foreground/background transitions.

```mermaid
sequenceDiagram
    participant App as App State
    participant ChatP as ChatProvider
    participant WS as WebSocket Service
    participant API as REST API
    participant Cache as TanStack Cache

    Note over App,Cache: App Launch (Authenticated)
    ChatP->>WS: connect()
    WS->>ChatP: onConnected
    ChatP->>WS: setHandlers({ onMessage })

    Note over App,Cache: App goes to Background
    App->>ChatP: AppState change 'background'
    ChatP->>WS: disconnect()

    Note over App,Cache: App returns to Foreground
    App->>ChatP: AppState change 'active'
    ChatP->>ChatP: Invalidate userStatus queries
    ChatP->>WS: connect()

    Note over App,Cache: User Logs Out
    ChatP->>WS: disconnect()

    Note over App,Cache: User Logs In
    ChatP->>WS: connect()
    ChatP->>WS: setHandlers({ onMessage })
```

### Auth-Based Lifecycle

```typescript
// From ChatContext.js -- useChatSync
useEffect(() => {
    if (!isAuthenticated) {
        socketService.disconnect();
        return;
    }
    const unsubscribe = socketService.setHandlers({
        onMessage: handleIncomingMessage,
    });
    socketService.connect();
    return () => {
        unsubscribe();
        socketService.disconnect();
    };
}, [isAuthenticated]);
```

The effect cleanup runs when:
- Auth state changes to unauthenticated
- Component unmounts (provider unmounting)
- Re-render with different dependencies

### AppState-Based Lifecycle

```typescript
// From ChatContext.js -- AppState transitions
useEffect(() => {
    const sub = AppState.addEventListener('change', nextState => {
        const prevState = appStateRef.current;
        appStateRef.current = nextState;

        if (prevState === 'active' && (nextState === 'background' || nextState === 'inactive')) {
            socketService.disconnect();
        } else if ((prevState === 'background' || prevState === 'inactive') && nextState === 'active') {
            socketService.connect();
            // Refresh online statuses since they may have changed while offline
            queryClient.invalidateQueries({
                predicate: query => Array.isArray(query.queryKey) 
                    && query.queryKey[0] === 'chat' 
                    && query.queryKey[1] === 'userStatus'
            });
        }
    });
    return () => sub?.remove?.();
}, [queryClient]);
```

## Sending Messages

The chat system supports two send paths:

### REST Path (Primary for custom messages)

All custom (free-text) messages go through REST API via TanStack Query mutation. This provides:
- Definitive success/failure response
- Optimistic UI updates with rollback on error
- Automatic retry on network failure

```typescript
// From useChatRoomActions.js -- send mutation with optimistic update
const sendMutation = useMutation({
    mutationFn: ({ cid, payload }) => chatService.sendMessage(cid, payload),
    onMutate: async ({ cid, payload, tempId, optimisticText }) => {
        // Save previous state for rollback
        const previousMessages = queryClient.getQueryData(queryKeys.chat.messages(String(cid)));
        const text = optimisticText || payload.content || "Predefined Message";

        // Optimistically add the message to the cache
        queryClient.setQueryData(queryKeys.chat.messages(String(cid)), (old) => {
            if (!old) return old;
            const optimisticMsg = {
                id: tempId,
                content: text,
                sender: user?.id || 'me',
                created_at: new Date().toISOString(),
                status: 'sending',
                predefined_message_id: payload.predefined_message_id
            };
            const newPages = JSON.parse(JSON.stringify(old.pages));
            if (newPages && newPages[0]?.data?.data?.results) {
                newPages[0].data.data.results = [optimisticMsg, ...newPages[0].data.data.results];
            }
            return { ...old, pages: newPages };
        });

        // Cancel background refetches
        queryClient.cancelQueries({ queryKey: queryKeys.chat.messages(String(cid)) }).catch(() => {});

        return { previousMessages, tempId };
    },
    onError: (err, { cid }, context) => {
        // Rollback to previous state
        if (context?.previousMessages) {
            queryClient.setQueryData(queryKeys.chat.messages(String(cid)), context.previousMessages);
        }
        showToast(t('chat:errors.send_failed'), 'error');
    },
    onSuccess: (res, { cid, tempId }) => {
        if (res.ok) {
            removeFailedMessage(String(cid), tempId);
            // Replace temp message with server-confirmed message
            queryClient.setQueryData(queryKeys.chat.messages(String(cid)), (old) => {
                if (!old) return old;
                const newPages = JSON.parse(JSON.stringify(old.pages));
                newPages.forEach(page => {
                    if (page.data?.data?.results) {
                        page.data.data.results = page.data.data.results.map(m =>
                            String(m.id) === String(tempId) ? res.data.data : m
                        );
                    }
                });
                return { ...old, pages: newPages };
            });
            queryClient.invalidateQueries({ queryKey: queryKeys.chat.conversations() });
        }
    }
});
```

### WebSocket Path (Preferred for predefined messages)

Predefined (template) messages are sent via WebSocket since they don't require the same level of error handling:

```typescript
// From useChatRoomActions.js onMutate -- sending predefined via WS
if (payload.message_type === 'predefined') {
    socketService.sendMessage(String(cid), payload);
}
```

### Conversation-Aware Sending

The `sendMessage` callback handles the case where a conversation doesn't exist yet:

```typescript
const sendMessage = useCallback((payload, tempId, optimisticText) => {
    if (!payload?.content && !payload?.predefined_message_id || isCreating) return;

    if (!conversationId) {
        if (!partnerId) return;
        setIsCreating(true);
        chatService.createConversation(partnerId)
            .then(res => {
                if (res.ok) {
                    socketService.subscribeConversation(String(res.data.data.id));
                    navigation.setParams({ conversation: res.data.data });
                    sendMutation.mutate({ cid: String(res.data.data.id), payload, tempId, optimisticText });
                }
            })
            .catch(() => showToast(t('common:toast.something_went_wrong'), 'error'))
            .finally(() => setIsCreating(false));
    } else {
        sendMutation.mutate({ cid: String(conversationId), payload, tempId, optimisticText });
    }
}, [conversationId, partnerId, navigation, socketService, sendMutation, isCreating]);
```

## Message Status Flow

```mermaid
sequenceDiagram
    participant S as Sender App
    participant API as REST API
    participant WS as WebSocket
    participant R as Receiver App
    participant Server as Backend Server

    Note over S,Server: User sends a message
    S->>S: Create optimistic msg (status: 'sending')
    S->>API: POST /messages/:cid/
    API->>Server: Save message
    Server-->>API: Message saved with ID
    API-->>S: Response { id, status: 'sent' }
    S->>S: Update cache (status: 'sent')

    Server->>WS: Broadcast to receiver
    WS-->>R: chat_message event
    R->>R: Append to cache
    R->>API: POST /messages/:mid/read/
    API-->>R: Read confirmed

    API-->>S: read_receipt event (via WS)
    S->>S: Update cache (status: 'read')
```

## Predefined Messages

The chat system supports template messages for initial contact. These are fetched once when the ChatRoom loads:

```typescript
// From useChatRoom.js -- loading predefined messages
useEffect(() => {
    setIsPredefinedLoading(true);
    chatService.getPredefinedMessages()
        .then(res => {
            if (res.ok && Array.isArray(res.data?.data)) {
                setPredefinedList(res.data.data);
            }
        })
        .catch(() => {})
        .finally(() => setIsPredefinedLoading(false));
}, []);
```

When a predefined message is sent, it uses `message_type: 'predefined'` and includes the `predefined_message_id`. The content is stored on the server using the template text, so the client only sends the ID.

## Conversation Creation

If no conversation exists with a user, the system creates one automatically. This happens in two places:

1. **useChatRoom useEffect** -- When the ChatRoom screen loads without a conversationId:
```typescript
useEffect(() => {
    if (!conversationId && partnerId) {
        chatService.createConversation(partnerId).then(res => {
            const d = res.data?.data;
            if (res.ok && d?.id) navigation.setParams({ conversation: d });
        });
    }
}, [conversationId, partnerId, navigation]);
```

2. **useChat (Messages screen)** -- When starting a new conversation from the inbox:
```typescript
const startNewConversation = useCallback((participant) => {
    if (!participant || isCreating) return;
    const pId = participant.id || participant.profile_uuid || participant.candidate_id;
    const existing = (rawConversations || []).find(c => c?.participant?.id === pId);
    if (existing) {
        navigateToRoom(existing);
    } else {
        setIsCreating(true);
        chatService.createConversation(pId)
            .then(res => {
                if (res.ok && res.data?.data) {
                    loadConversations();
                    navigateToRoom(res.data.data);
                }
            })
            .finally(() => setIsCreating(false));
    }
}, [rawConversations, navigateToRoom, loadConversations, isCreating]);
```

## WebSocket Event Handling

The `useChatSync` handler processes multiple event types:

| Event Type | Cache Action | Description |
|---|---|---|
| `chat_message` | Invalidate conversations, append to messages cache | New message from another user |
| `message_sent` | Same as chat_message | Confirmation of own message via WS |
| `message_read` / `read_receipt` | Update status to 'read' in messages cache | Recipient has read messages |
| `message_delivered` | Update status to 'delivered' | Message reached recipient's device |
| `user_online` / `user_offline` | Update userStatus query data | Presence indicator |
| `new_match` | Invalidate connections query | A new connection was created |
| `interest_accepted` | Invalidate connections + matches queries | Interest was accepted |

## Lessons Learned

### 1. WebSocket Messages Can Arrive Before REST Response

When a message is sent via REST, the server processes it and broadcasts to the conversation via WebSocket. Both the sender and receiver receive the `chat_message` event. For the sender, the WebSocket message can arrive BEFORE the REST response, creating a duplicate.

**Solution**: The `onMutate` handler adds the optimistic message. Then:
- The WebSocket handler checks if the message ID already exists before appending
- The REST `onSuccess` replaces the temp ID with the real message
- The `useChatRoomMessages` dedup removes any duplicates by ID

### 2. WebSocket Deep Clone Prevents Reference Mutation

The `useChatSync` handler uses `JSON.parse(JSON.stringify(old.pages))` before mutating paginated data. This is critical because TanStack Query cache objects are read-only references, and direct mutation causes stale UI issues.

### 3. Subscribe Before Send

When creating a new conversation, the WebSocket subscription must be established BEFORE sending the first message. Otherwise, the message confirmation event is missed:

```typescript
// CORRECT: Subscribe first, then send
socketService.subscribeConversation(String(res.data.data.id));
navigation.setParams({ conversation: res.data.data });
sendMutation.mutate({ cid: String(res.data.data.id), payload, tempId, optimisticText });
```

## Related Documents

- [Chat System Overview](./01-overview.md)
- [Message Sync Mechanism](./03-message-sync-mechanism.md) -- Deduplication, read receipts, optimistic updates
- [WebSocket Service](../../04-api-services/04-websocket-service.md) -- socket.io implementation details
- [Chat Real-time Sync](../../03-state-management/04-chat-realtime-sync.md) -- Cache update patterns for real-time events
