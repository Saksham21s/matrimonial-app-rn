# Message Sync Mechanism -- Deduplication, Read Receipts & Optimistic Updates

## Why This Exists

In a real-time chat system, messages arrive from multiple sources:
1. **REST API pagination** -- initial load and "load more" pagination
2. **WebSocket push** -- real-time incoming messages
3. **Failed message queue** -- locally queued messages that haven't been sent yet
4. **Optimistic UI** -- locally created messages shown before server confirmation

Without careful deduplication, users see duplicate messages. The sync mechanism handles this through a combination of ID-based deduplication, smart merge logic, and carefully scoped cache updates.

## Message Deduplication Algorithm

The `useChatRoomMessages` hook is responsible for merging all message sources into a single sorted, deduplicated array:

```mermaid
flowchart TD
    A["Server Pages (REST)"] --> B["Flatten all pages"]
    C["Failed Messages Queue"] --> D["Filter out any that
    now exist in server data"]
    B --> E["Combine arrays"]
    D --> E
    E --> F["ID-based Dedup
    keep first occurrence"]
    F --> G["Sort by created_at
    (newest first)"]
    G --> H["Return to ChatRoom"]
```

```typescript
// From useChatRoomMessages.js -- complete dedup logic
const messages = useMemo(() => {
    const rawData = messagesQ.data;
    
    // Step 1: Flatten paginated server messages
    const serverMsgs = Array.isArray(rawData)
        ? rawData
        : (rawData?.pages?.flatMap(page => 
            page.data?.data?.results || page.items || []) || []);
    
    // Step 2: Get failed messages for this conversation
    const failedForThisConvo = (failedMessages && failedMessages[conversationId]) || [];
    const serverMsgIds = new Set(serverMsgs.map(sm => String(sm.id)));
    
    // Step 3: Combine -- filter out failed msgs that have been confirmed by server
    const combined = failedForThisConvo.length === 0 ? serverMsgs : [
        ...failedForThisConvo.filter(m => !serverMsgIds.has(String(m.id))),
        ...serverMsgs
    ];
    
    // Step 4: Final ID-based deduplication
    const seenIds = new Set();
    const deduped = [];
    for (const msg of combined) {
        const msgId = String(msg?.id);
        if (msgId && msgId !== 'undefined' && !seenIds.has(msgId)) {
            seenIds.add(msgId);
            deduped.push(msg);
        } else if (!msgId || msgId === 'undefined') {
            deduped.push(msg); // Keep messages with no ID (rare edge case)
        }
    }
    
    // Step 5: Sort by timestamp, newest first
    return [...deduped].sort((a, b) => {
        const getMs = msg => {
            const val = msg.created_at || msg.createdAt || msg.timestamp || msg.created;
            if (!val) return Date.now();
            const parsed = new Date(val).getTime();
            return isNaN(parsed) ? Date.now() : parsed;
        };
        return getMs(b) - getMs(a);
    });
}, [messagesQ.data, failedMessages, conversationId]);
```

### Key Design Decisions

1. **Failed messages are checked against server IDs first**: If a failed message has the same ID as a server message (because the retry succeeded and the server returned the real message), the failed version is discarded. This prevents showing duplicates when `onSuccess` hasn't replaced the temp ID yet.

2. **`undefined` IDs are kept**: Some message sources might not include IDs. These are kept as-is rather than filtered out.

3. **Newest first sort**: The chat UI uses an inverted FlatList (newest at the top) so that messages appear at the bottom naturally. This is more performant than scrolling to bottom.

## Read Receipt Flow

Read receipts happen automatically when messages from another user appear in the visible message list.

### Auto-Marking Logic

```typescript
// From useChatRoomMessages.js -- auto mark received messages as read
useEffect(() => {
    if (!messages || !messages.length || !user?.id) return;
    
    messages
        .filter(msg => {
            if (!msg) return false;
            const senderId = msg.sender?.id || msg.sender;
            const isMe = String(senderId) === String(user.id) || msg.sender === 'me';
            const isRead = msg.status === 'read' || msg.is_read 
                || (Array.isArray(msg.statuses) && msg.statuses.some(s => s.read_at));
            const mid = String(msg.id);
            
            // Skip: own messages, already read, temp IDs, or already sent
            return !isMe && !isRead && !mid.startsWith('temp-') && !markedRef.current.has(mid);
        })
        .forEach(msg => {
            const mid = String(msg.id);
            markedRef.current.add(mid); // Guard BEFORE async call
            markMessageAsRead(mid);
        });
}, [messages, user?.id, markMessageAsRead]);
```

### Important: `useRef` Guard Prevents Duplicate API Calls

The `markedRef` (`useRef(new Set())`) is critical. Without it, the effect could fire multiple times (due to re-renders) and send the same `POST /messages/:id/read/` request repeatedly. By tracking which message IDs have already been sent, we ensure each message is marked exactly once.

The guard is added **before** the async call to prevent race conditions where two renders both pass the filter before the first API call completes.

## Optimistic Conversation Updates

### Incoming WebSocket Message Handler

When a WebSocket `chat_message` event arrives, the `useChatSync` handler:

1. Invalidates the conversations list (to update last message and unread count)
2. Appends the new message to the paginated cache for that conversation

```typescript
// From ChatContext.js -- WebSocket message handler
if (isMsg && payload.message) {
    const cid = String(payload.message.conversation || payload.message.conversation_id || '');
    
    // 1. Update conversations list
    queryClient.invalidateQueries({ queryKey: queryKeys.chat.conversations() });
    
    // 2. Append to messages cache (with dedup check)
    if (cid) {
        queryClient.setQueryData(queryKeys.chat.messages(cid), (old) => {
            if (!old) return old;
            
            // Check for existing ID (prevents dedup race)
            const serverMsgs = old.pages?.flatMap(page => 
                page.data?.data?.results || page.items || []) || [];
            const exists = serverMsgs.some(m => 
                String(m.id) === String(payload.message.id) ||
                (payload.message.tempId && String(m.id) === String(payload.message.tempId))
            );
            if (exists) return old;
            
            // Deep clone and prepend
            const newPages = JSON.parse(JSON.stringify(old.pages));
            if (newPages?.[0]?.data?.data?.results) {
                newPages[0].data.data.results = [payload.message, ...newPages[0].data.data.results];
            }
            return { ...old, pages: newPages };
        });
    }
}
```

### Optimistic Read Receipt Handler

When a `read_receipt` event arrives, the handler updates the status of ALL messages in the conversation to `read`:

```typescript
// From ChatContext.js -- read receipt handler
queryClient.setQueryData(queryKeys.chat.messages(cid), old => {
    if (!old?.pages) return old;
    const newPages = old.pages.map(page => {
        const results = page.data?.data?.results;
        if (!results) return page;
        return {
            ...page,
            data: {
                ...page.data,
                data: {
                    ...page.data.data,
                    results: results.map(m => {
                        if (m.status !== 'read' && m.is_read !== true) {
                            return { ...m, status: 'read', is_read: true };
                        }
                        return m;
                    })
                }
            }
        };
    });
    return { ...old, pages: newPages };
});
```

### Optimistic Conversation Read (Mark as Read on Enter)

When a user enters a ChatRoom, the unread count is optimistically cleared:

```typescript
// From ChatContext.js -- markAsRead
const markAsRead = useCallback(cid => {
    // Optimistically clear unread badge
    queryClient.setQueryData(queryKeys.chat.conversations(), prev => {
        if (!Array.isArray(prev)) return prev;
        return prev.map(c => 
            String(c.id) === String(cid) ? { ...c, unread_count: 0, unread: 0 } : c
        );
    });
    // API call (fire and forget)
    chatService.markConversationAsRead(cid)
        .catch(err => logger.error('[markAsRead] Failed', err));
}, [queryClient]);
```

## Message Edit and Delete Optimistic Updates

### Edit Message

```typescript
// From useChatRoomActions.js -- edit mutation
const editMutation = useMutation({
    mutationFn: ({ mid, content }) => chatService.editMessage(mid, { content }),
    onMutate: ({ cid, mid, content }) => {
        return queryClient.cancelQueries({ queryKey: queryKeys.chat.messages(String(cid)) }).then(() => {
            const previousMessages = queryClient.getQueryData(queryKeys.chat.messages(String(cid)));
            queryClient.setQueryData(queryKeys.chat.messages(String(cid)), (old) => {
                if (!old) return old;
                const newPages = JSON.parse(JSON.stringify(old.pages));
                newPages.forEach(page => {
                    if (page.data?.data?.results) {
                        page.data.data.results = page.data.data.results.map(m => 
                            String(m.id) === String(mid) ? { ...m, content } : m
                        );
                    }
                });
                return { ...old, pages: newPages };
            });
            return { previousMessages };
        });
    },
    onError: (err, { cid }, context) => {
        queryClient.setQueryData(queryKeys.chat.messages(String(cid)), context.previousMessages);
        showToast(t('chat:errors.edit_failed'), 'error');
    }
});
```

### Delete Message

When a message is deleted, it's not removed from the UI. Instead, it shows "This message was deleted" with `is_deleted: true`:

```typescript
// From useChatRoomActions.js -- delete mutation (optimistic)
onMutate: ({ cid, mid }) => {
    return queryClient.cancelQueries({ queryKey: queryKeys.chat.messages(String(cid)) }).then(() => {
        const previousMessages = queryClient.getQueryData(queryKeys.chat.messages(String(cid)));
        queryClient.setQueryData(queryKeys.chat.messages(String(cid)), (old) => {
            if (!old) return old;
            const newPages = JSON.parse(JSON.stringify(old.pages));
            newPages.forEach(page => {
                if (page.data?.data?.results) {
                    page.data.data.results = page.data.data.results.map(m =>
                        String(m.id) === String(mid) 
                            ? { ...m, is_deleted: true, content: 'This message was deleted' } 
                            : m
                    );
                }
            });
            return { ...old, pages: newPages };
        });
        return { previousMessages };
    });
}
```

## Partner Profile Resolution in ChatRoom

The `chatPartner` computation in `useChatRoom` is a notable example of API response normalization. It merges data from three sources that may use different key names for the same field:

```typescript
// From useChatRoom.js -- partner data resolution
const chatPartner = useMemo(() => {
    const base = resolvedConversation || {};
    const part = base.participant || base.profile || base || {};
    const fetched = partnerQ.data?.profile || partnerQ.data || {};
    const status = statusQ?.data || {};
    
    const name = [fetched.first_name || part.first_name, fetched.last_name || part.last_name]
        .filter(Boolean).join(' ') || fetched.name || part.name || paramName || 'User';
    
    const avatar = fetched.avatar || (fetched.photos && fetched.photos[0]?.image) 
        || part.avatar || part.image;
    
    // Resolve block_id from 3 possible locations
    const blockIdVal = hasFetched
        ? (fetched.blocked_id ?? fetched.block_id ?? fetched.block?.id ?? null)
        : (part.blocked_id ?? part.block_id ?? part.block?.id ?? base.blocked_id ?? base.block_id ?? base.block?.id ?? null);
    
    // Similar resolution for interest_id, shortlist_id, is_reported, is_blocked...
    
    return { /* merged partner object */ };
}, [resolvedConversation, partnerQ.data, statusQ?.data, partnerId, paramName]);
```

## Lessons Learned

### 1. `JSON.parse(JSON.stringify())` Is Required for Cache Mutation

TanStack Query cache data is immutable by convention but not enforced. Direct mutation of nested objects (e.g., `old.pages[0].data.data.results.push(msg)`) will NOT trigger a re-render because React only sees the same object reference. Deep cloning with `JSON.parse(JSON.stringify())` creates a new reference chain, ensuring React detects the change.

### 2. Marking Messages as Read: `useRef` vs `useState`

Using `useRef` for the `markedRef` Set (instead of `useState`) is intentional:
- `useRef` mutations don't trigger re-renders, avoiding infinite loops
- The effect depends on `[messages, user?.id, markMessageAsRead]`, so it fires when new messages arrive
- The ref persists across renders without causing additional effects

### 3. Cancel Queries Before Optimistic Update

Always call `queryClient.cancelQueries()` before `setQueryData()` in `onMutate`. Otherwise, a concurrent background refetch could overwrite the optimistic update:

```typescript
// WRONG: Race condition
queryClient.setQueryData(key, optimisticData);  // Optimistic
// Background refetch completes and OVERWRITES our optimistic data!

// CORRECT: Cancel first
await queryClient.cancelQueries({ queryKey: key });
queryClient.setQueryData(key, optimisticData);  // Safe
```

### 4. The Read Receipt Handler Should NOT Mark Incoming Messages as Read

The WebSocket `read_receipt` handler in `useChatSync` updates the status of ALL messages in a conversation to `read`. However, this handler runs for both:
- Read receipts that YOU caused (by entering the chat room)
- Read receipts that OTHER participants caused (by reading your messages)

The handler correctly updates all messages because:
- If YOU have unread messages, entering the room calls `markMessageAsRead` via API
- The WebSocket `read_receipt` event that comes back confirms this
- The handler updates the cache, which is consistent

But this means the handler doesn't distinguish between "this user read my messages" and "I read this user's messages." The sender always sees their messages as `read` once the recipient has read them, which is the correct UX.

## Related Documents

- [Chat System Overview](./01-overview.md) -- Architecture and hooks
- [Failed Message Handling](./04-failed-message-handling.md) -- Offline queue
- [WebSocket Service](../../04-api-services/04-websocket-service.md) -- WebSocket implementation
- [Chat Real-time Sync](../../03-state-management/04-chat-realtime-sync.md) -- Cache update patterns
- [Optimistic Updates](../../08-hooks-and-patterns/03-optimistic-update-pattern.md) -- General optimistic update pattern
