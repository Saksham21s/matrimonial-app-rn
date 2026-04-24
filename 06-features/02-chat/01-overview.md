# Chat System -- Real-Time Messaging Architecture

## Why This Feature Exists

Real-time chat is the communication backbone of a social discovery app. Unlike the matches feed (primarily read-only with occasional interactions), chat is bidirectional, real-time, and requires:

- **Instant delivery** via WebSocket with REST fallback
- **Reliable ordering** -- messages must appear in chronological order even when arriving from different sources (WebSocket push vs API pagination)
- **Offline resilience** -- failed messages are queued locally and retried
- **Read receipts** -- automatic marking when the recipient views messages
- **Presence indicators** -- online/offline status via WebSocket events
- **Conversation management** -- unread counts, conversation creation on first contact

The chat system handles all of this through a combination of REST API (for initial data loading) and WebSocket (for real-time updates), orchestrated by a composable hook architecture.

## Architecture

```mermaid
flowchart TD
    subgraph REST["REST API Layer"]
        Conv["GET /conversations/
        List with unread counts"]
        MSG["GET /messages/:cid/
        Paginated message history"]
        Create["POST /conversations/
        New conversation"]
        Send["POST /messages/:cid/
        Send message fallback"]
        MarkRead["POST /messages/:mid/read/
        Mark message as read"]
        Status["GET /chat/user-status/:uid/
        Online status"]
    end

    subgraph WS["WebSocket Layer"]
        WSConn["WebSocket Connection
        Auth via token in URL"]
        Sub["subscribe_conversation
        Listen for new messages"]
        SendWS["send_message
        Real-time message send"]
        Receipts["read_receipt / delivered
        Message status updates"]
        Presence["user_online / user_offline
        Online status events"]
    end

    subgraph Hooks["Hooks (ChatProvider)"]
        useChatSync["useChatSync
        WS lifecycle + handlers"]
        useChat["useChat
        Conversations + connections"]
    end

    subgraph RoomHooks["Hooks (ChatRoom)"]
        useChatRoom["useChatRoom
        Orchestrator"]
        useChatRoomQ["useChatRoomQuery
        3 queries: messages, partner, status"]
        useChatRoomMsg["useChatRoomMessages
        Dedup + read receipt marking"]
        useChatRoomActions["useChatRoomActions
        Send, edit, delete, block"]
        useChatRoomId["useChatRoomIdentity
        ID resolution from params"]
    end

    subgraph Cache["Cache & Persistence"]
        QC["QueryClient
        TanStack Query cache"]
        Failed["Failed Messages Queue
        AsyncStorage persistence"]
    end

    Conv --> QC
    MSG --> QC
    WSConn --> Sub
    Sub -->|chat_message| QC
    Receipts -->|read_receipt| QC
    Presence -->|user_online| QC
    Hooks --> QC
    RoomHooks --> QC
    RoomHooks --> Failed
    RoomHooks --> Send
    RoomHooks --> SendWS
```

## Key Screens

| Screen | Route | Purpose | Key Hook |
|--------|-------|---------|----------|
| Messages | `Messages` | Conversation list with unread badges + active matches row | `useChat` |
| ChatRoom | `ChatRoom` | Message thread with input, edit, actions, block/report | `useChatRoom` |

## Core Hooks

### ChatProvider Hooks (Global)

**`useChatSync`** -- WebSocket lifecycle manager. Lives in `ChatProvider`. Connects/disconnects socket based on auth state and app foreground/background transitions. Sets up handlers for `chat_message`, `message_sent`, `message_read`, `user_online`, `new_match`, and `interest_accepted` events. Each handler optimistically updates the TanStack Query cache.

Key behaviors:
- **AppState listener**: Disconnects WebSocket when app goes to background, reconnects on foreground. This preserves battery and prevents stale connections.
- **Message dedup in WS handler**: Before appending a new WebSocket message to the cache, checks if the message ID (or tempId) already exists in the paginated results to prevent duplicates.
- **Read receipt cache updates**: Optimistically marks ALL messages in a conversation as `status: 'read'` when a `read_receipt` event arrives for that conversation.
- **Online status updates**: Maintains a real-time cache (`queryKeys.chat.userStatus(userId)`) updated by `user_online`/`user_offline` events.

```typescript
// Simplified from ChatContext.js -- AppState management
useEffect(() => {
    const sub = AppState.addEventListener('change', nextState => {
        if (prevState === 'active' && nextState === 'background') {
            socketService.disconnect();
        } else if (nextState === 'active') {
            socketService.connect();
            // Refresh online statuses on return to foreground
            queryClient.invalidateQueries({
                predicate: query => query.queryKey[0] === 'chat' && query.queryKey[1] === 'userStatus'
            });
        }
    });
    return () => sub?.remove?.();
}, [queryClient]);
```

**`useChat`** -- Conversations and active matches data hook. Manages two TanStack Query instances:

1. **Conversations query**: `useQuery({ queryKey: queryKeys.chat.conversations() })` with `staleTime: 60000`. Select transforms raw conversation data to include `name` (computed from `participant.first_name + last_name`), `avatar`, and `isOnline` boolean.

2. **Connections query**: `useQuery({ queryKey: queryKeys.chat.connections() })` with `staleTime: 120000`. Fetches active matches (connections you can chat with).

3. **Unread count**: Computed via `useMemo` -- `conversations.reduce((acc, c) => acc + (c.unread_count || 0), 0)`.

4. **Failed messages**: Loaded from AsyncStorage on mount (`failed_messages` key), persisted on every change. Stored as `{ [conversationId]: FailedMessage[] }`.

```typescript
// From ChatContext.js -- conversation query with normalization
const convQ = useQuery({
    queryKey: queryKeys.chat.conversations(),
    queryFn: ({ signal }) => chatService.getConversations(signal),
    enabled: !!isAuthenticated && !!isFetchEnabled,
    staleTime: 60000,
    select: res => {
        if (!res || !res.ok) return [];
        return (res.data?.data?.results || []).map(c => {
            const p = c.participant || {};
            return {
                ...c,
                name: [p.first_name, p.last_name].filter(Boolean).join(' ') || p.name || 'User',
                avatar: p.avatar,
                isOnline: !!p.is_online
            };
        });
    }
});
```

### ChatRoom Hooks (Screen-Level)

**`useChatRoom`** -- Orchestrator that composes 5 sub-hooks:

1. **`useChatRoomIdentity`** -- Resolves `conversationId` and `partnerId` from route params. Checks if `paramConversation` has an `id` (existing conversation). If not, searches through the conversations list for a matching participant. Handles three ID types: `profile_uuid`, `candidate_id`, or plain `id`.

```typescript
// From useChatRoomIdentity.js -- multi-ID resolution
const resolvedConversation = useMemo(() => {
    if (paramConversation?.id) return paramConversation;
    const targetId = paramConversation?.participant?.id 
        || paramConversation?.participant?.profile_uuid 
        || paramProfileId;
    return (conversations || []).find(c => {
        const p = c?.participant || {};
        return String(p.id) === String(targetId)
            || String(p.profile_uuid) === String(targetId)
            || String(p.candidate_id) === String(targetId);
    }) || paramConversation;
}, [paramConversation, paramProfileId, conversations]);
```

2. **`useChatRoomQuery`** -- Manages 3 parallel queries:
   - **Messages**: `useInfiniteQuery` with cursor pagination (`getNextPageParam` parses `next` URL for `page` parameter). `staleTime: 30000`.
   - **Partner profile**: Fetches profile detail via `matchesService.getProfileDetail()`. `staleTime: 300000` (5 min).
   - **Online status**: Fetched once (`staleTime: Infinity`) and then updated in real-time via WebSocket.

3. **`useChatRoomMessages`** -- Deduplicates messages from server pagination + WebSocket push + failed queue. Auto-marks received messages as read when they appear in the viewport.

4. **`useChatRoomActions`** -- Handles send, resend, edit, delete, block/unblock. Each mutation uses optimistic updates with `onMutate` cache manipulation and `onError` rollback.

5. **Chat partner computation** -- Merges data from `resolvedConversation`, `partnerQ.data`, and `statusQ.data` into a unified `chatPartner` object. Resolves `block_id`, `interest_id`, `shortlist_id`, `is_blocked`, `is_reported` by checking multiple possible key locations (a common challenge when API responses have different shapes across endpoints).

## Data Models

```typescript
interface Conversation {
    id: number;
    participant: {
        id: number;
        first_name: string;
        last_name: string;
        avatar: string;
        is_online: boolean;
        profile_uuid?: string;    // UUID for profile detail API
        candidate_id?: string;    // Alternative ID for some endpoints
    };
    last_message: {
        content: string;
        created_at: string;
        sender: number;           // User ID of sender
    };
    unread_count: number;
    created_at: string;
}

interface Message {
    id: number | string;          // string for temp IDs (temp-{timestamp})
    conversation: number;
    sender: { id: number } | number | 'me';
    content: string;
    message_type: 'custom' | 'predefined' | 'system';
    status: 'sending' | 'sent' | 'delivered' | 'read' | 'failed';
    created_at: string;
    edited_at?: string;
    is_deleted?: boolean;
    predefined_message_id?: number;
}
```

## End-to-End Data Flow

### Loading Conversations (Messages Screen)

1. Tab `Messages` gains focus
2. `useFocusEffect` calls `loadConversations()` and `loadActiveMatches()`
3. Both set `isFetchEnabled = true`, enabling the TanStack Query instances
4. Conversations are fetched, normalized, and cached
5. `unreadCount` badge is displayed in tab bar
6. `useChatData` filters conversations by `searchQuery` (if any)

### Entering a Chat Room

1. User taps a conversation row (or a new match)
2. `navigateToRoom(conversation)` navigates to `ChatRoom` screen with conversation data
3. `useChatRoomIdentity` resolves `conversationId` from params
4. If **new match** (no conversation yet): `useEffect` creates one via `chatService.createConversation(partnerId)` and updates params with the new conversation
5. `useChatRoomQuery` starts 3 parallel queries:
   - Fetches message history (cursor pagination, 20 per page)
   - Fetches partner profile detail
   - Fetches partner online status
6. `useEffect` subscribes to conversation WebSocket channel
7. `markAsRead(conversationId)` is called
8. Messages are rendered in a FlatList (newest first, inverted)
9. Auto-scroll to bottom on new message

## ChatService API

```typescript
// From chatService.js -- complete API wrapper
const chatService = {
    getConversations: (signal) => apiClient.get(CHAT_ROUTES.conversations, { signal }),
    getConnections: (page, limit, signal) => 
        apiClient.get(MATCHES_ROUTES.connections, { params: { page, limit }, signal }),
    getMessages: (conversationId, params, signal) => 
        apiClient.get(CHAT_ROUTES.messages(conversationId), { params, signal }),
    sendMessage: (conversationId, payload) => 
        apiClient.post(CHAT_ROUTES.messages(conversationId), {
            message_type: 'custom', meta_data: {}, ...payload
        }),
    createConversation: (profileId) => 
        apiClient.post(CHAT_ROUTES.conversations, { participant_id: profileId, profile_uuid: profileId }),
    getPredefinedMessages: () => apiClient.get(CHAT_ROUTES.predefinedMessages),
    deleteMessage: (messageId) => apiClient.delete(CHAT_ROUTES.deleteMessage(messageId)),
    editMessage: (messageId, payload) => 
        apiClient.patch(CHAT_ROUTES.editMessage(messageId), { content: payload.content, message_type: 'text', meta_data: {} }),
    markConversationAsRead: (conversationId) => apiClient.post(CHAT_ROUTES.markConversationRead(conversationId)),
    markAsRead: (messageId) => apiClient.post(CHAT_ROUTES.markMessageRead(messageId)),
    markAsDelivered: (messageId) => apiClient.post(CHAT_ROUTES.markMessageDelivered(messageId)),
    getUserStatus: (userId, signal) => apiClient.get(CHAT_ROUTES.userStatus(userId), { signal })
};
```

## Lessons Learned

### 1. Dual Send Path (WebSocket + REST) Causes Race Conditions

The original implementation sent messages via WebSocket only. But WebSocket connections can fail silently (no `onError` for sent messages in some socket implementations). Messages would appear as "sent" but never arrive.

**Solution**: Use WebSocket as the primary path with REST fallback. The send mutation first tries REST (`chatService.sendMessage`), which gives a definitive success/failure response. For predefined messages (which are simpler), WebSocket is used directly in `onMutate`.

### 2. Temp ID Resolution on Server Acknowledgment

When a message is sent optimistically, it gets a `temp-{timestamp}` ID. When the server responds, the real ID comes back. The cache must replace the temp message with the real one atomically.

**Solution**: In `sendMutation.onSuccess`, iterate through all paginated pages and replace the message where `String(m.id) === String(tempId)` with the server response (`res.data.data`):

```typescript
onSuccess: (res, { cid, tempId }) => {
    if (res.ok) {
        removeFailedMessage(String(cid), tempId);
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
    }
}
```

### 3. Conversation Creation Race (Double Creation)

When a user taps a new match rapidly, two `createConversation` calls can fire simultaneously, creating duplicate conversations.

**Solution**: The `isCreating` ref flag prevents concurrent requests. Before creating, the code also checks if a conversation already exists in the current conversations list. Additionally, the `navigateToRoom` pattern is used so that after creation, the UI immediately navigates to the new room.

### 4. Optimistic Read Receipts Must Not Mark Own Messages

The WebSocket `read_receipt` handler updates the message cache to mark messages as read. But when YOU send a message, the server broadcasts a `read_receipt` back to YOU, which would incorrectly mark your own outgoing messages as read by you.

**Solution**: The read receipt handler only updates messages where `m.status !== 'read'`. Since outgoing messages start as `status: 'sending'` and get confirmed as `status: 'sent'`, they will be marked as read by this handler. This is actually the intended behavior (the server confirms the message has been received). But for incoming messages, the `useChatRoomMessages` hook handles marking them as read via `markMessageAsRead` API call.

### 5. BackHandler on Android Must Not Close the App

On Android, pressing the physical back button in ChatRoom should navigate to Messages screen, not close the app.

```typescript
useEffect(() => {
    const onBackPress = () => {
        navigation.navigate('Messages');
        return true; // Prevent default back behavior
    };
    const subscription = BackHandler.addEventListener('hardwareBackPress', onBackPress);
    return () => subscription.remove();
}, [navigation]);
```

## Where To Go Next

- [Real-time Messaging](./02-real-time-messaging.md) -- WebSocket message flow, predefined messages, conversation creation
- [Message Sync Mechanism](./03-message-sync-mechanism.md) -- Deduplication, read receipts, optimistic updates with rollback
- [Failed Message Handling](./04-failed-message-handling.md) -- Offline queue, AsyncStorage persistence, retry with backoff
- [WebSocket Service](../../04-api-services/04-websocket-service.md) -- The underlying socket.io implementation and reconnection strategy
- [Chat Real-time Sync](../../03-state-management/04-chat-realtime-sync.md) -- How WebSocket events update TanStack Query caches atomically
