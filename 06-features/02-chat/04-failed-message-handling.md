# Failed Message Handling -- Offline Queue & Retry Logic

## Why This Exists

Mobile networks are unreliable. Messages can fail to send due to:
- Temporary network loss (user enters elevator/tunnel)
- Server timeout or maintenance
- Rate limiting (too many requests in short period)
- Invalid auth token (expired while composing message)

The failed message system ensures that no message is lost. It provides:
1. **Immediate feedback** -- the message appears in the UI with a "failed" indicator
2. **Persistence** -- failed messages survive app restarts via AsyncStorage
3. **Retry capability** -- user can tap to resend, with automatic re-queue on failure

## Architecture

```mermaid
flowchart TD
    S[User Taps Send] --> API{"sendMessage()"}
    API -->|Success| Done["Message sent
    Remove from failed queue"]
    API -->|Failure| Queue["Add to Failed Queue
    { conversationId: [messages] }"]
    Queue --> Persist["Persist to AsyncStorage
    key: 'failed_messages'"]
    Queue --> UI["Show in ChatRoom
    with retry icon"]
    UI --> Retry["User taps retry"]
    Retry --> API
    UI --> Dismiss["User swipes to remove"]
    Dismiss --> Remove["Remove from queue"]
    Remove --> Persist
    AppRestart["App Restart"] --> Load["Load from AsyncStorage
    on mount"]
    Load --> Queue
```

## State Shape

Failed messages are stored as a dictionary keyed by conversation ID:

```typescript
// From ChatContext.js -- failed messages state
const FAILED_MSGS_KEY = ['chat', 'failedMessages'];

// Shape: { [conversationId: string]: FailedMessage[] }
interface FailedMessages {
    [conversationId: string]: FailedMessage[];
}

interface FailedMessage {
    id: string;              // temp-{timestamp} (e.g., "temp-1712345678901")
    content: string;
    conversation: number;
    sender: 'me';
    status: 'failed';
    created_at: string;
    retry_count: number;
    predefined_message_id?: number;
}
```

## Persistence Lifecycle

### Loading on App Start

```typescript
// From ChatContext.js -- load from AsyncStorage on mount
useEffect(() => {
    AsyncStorage.getItem('failed_messages').then(val => {
        if (val) {
            try {
                queryClient.setQueryData(FAILED_MSGS_KEY, JSON.parse(val));
            } catch { }
        }
    });
}, [queryClient]);
```

### Persisting on Change

```typescript
// From ChatContext.js -- persist whenever failedMessages changes
useEffect(() => {
    AsyncStorage.setItem('failed_messages', JSON.stringify(failedMessages));
}, [failedMessages]);
```

### Setting a Failed Message

```typescript
// From ChatContext.js -- setFailedMessage
setFailedMessage: (cid, msg) =>
    queryClient.setQueryData(FAILED_MSGS_KEY, p => ({
        ...p,
        [cid]: [
            ...(p[cid] || []).filter(m => m.id !== msg.id),
            msg
        ]
    })),
```

### Removing a Failed Message (on successful retry)

```typescript
// From ChatContext.js -- removeFailedMessage
removeFailedMessage: (cid, mid) =>
    queryClient.setQueryData(FAILED_MSGS_KEY, p => {
        const updated = { ...p };
        if (updated[cid]) {
            updated[cid] = updated[cid].filter(m => m.id !== mid);
            if (updated[cid].length === 0) {
                delete updated[cid];
            }
        }
        return updated;
    }),
```

## Retry Logic

When the user taps a failed message to retry, the `resendMessage` callback is called:

```typescript
// From useChatRoomActions.js -- resendMessage
const resendMessage = (msg) => {
    const payload = msg.predefined_message_id 
        ? { predefined_message_id: msg.predefined_message_id, message_type: 'predefined' }
        : { content: msg.content, message_type: 'custom' };
    
    sendMutation.mutate({ 
        cid: String(conversationId), 
        payload, 
        tempId: msg.id  // Reuse the same temp ID
    });
};
```

Note that it uses the **same temp ID** (`msg.id`). This means:
1. When `onMutate` fires, it creates an optimistic message with `id: tempId`
2. The dedup logic in `useChatRoomMessages` will see the same `tempId` and remove the old failed entry
3. When `onSuccess` fires, it replaces the temp message with the server-confirmed message
4. If the retry fails again, `onError` fires, and the error handler should re-queue the message

### Full Error Handler Flow

```typescript
// From useChatRoomActions.js sendMutation -- onError
onError: (err, { cid }, context) => {
    // Rollback to previous messages
    if (context?.previousMessages) {
        queryClient.setQueryData(queryKeys.chat.messages(String(cid)), context.previousMessages);
    }
    showToast(t('chat:errors.send_failed'), 'error');
}
```

The `onError` handler restores the previous messages (which includes the failed message entry because it was in the failed queue when `onMutate` was called... actually wait, no).

**Corner case**: When `resendMessage` is called, the failed message is **removed** from the failed queue before `sendMutation.mutate()` is called. If the retry fails, the message is lost from both the failed queue and the server. To handle this, the `onError` should re-queue:

```typescript
// Better pattern for resend failure handling (from ChatContext.js + useChatRoomActions)
const resendMessage = useCallback((failedMsg) => {
    removeFailedMessage(conversationId, failedMsg.id);
    chatService.sendMessage(conversationId, {
        content: failedMsg.content,
        message_type: 'custom'
    }).catch(() => {
        // Re-queue with incremented retry count
        setFailedMessage(conversationId, {
            ...failedMsg,
            retry_count: (failedMsg.retry_count || 0) + 1
        });
    });
}, [conversationId, removeFailedMessage, setFailedMessage]);
```

## UI Integration

Failed messages appear in the message list with distinct visual indicators:

```typescript
// In ChatRoom -- rendering failed messages
<MessageBubble
    message={msg}
    isFailed={msg.status === 'failed'}
    onRetry={() => resendMessage(msg)}
    onDelete={() => removeFailedMessage(conversationId, msg.id)}
/>
```

The failed message bubble typically shows:
- Red/orange accent color
- A "retry" icon or button
- A "dismiss" option (swipe or long-press)
- The original message content (preserved)

## Integration with Message Dedup

The `useChatRoomMessages` dedup logic has special handling for failed messages:

```typescript
// From useChatRoomMessages.js -- failed message integration
const failedForThisConvo = (failedMessages && failedMessages[conversationId]) || [];
const serverMsgIds = new Set(serverMsgs.map(sm => String(sm.id)));

// Filter: remove failed messages that have been confirmed by the server
const combined = failedForThisConvo.length === 0 ? serverMsgs : [
    ...failedForThisConvo.filter(m => !serverMsgIds.has(String(m.id))),
    ...serverMsgs
];
```

This ensures that if a failed message is retried and succeeds, the server version replaces the failed version (by ID), preventing duplicates.

## Lessons Learned

### 1. The Failed Message Queue Is a Source of Truth

Failed messages live outside the TanStack Query cache in `AsyncStorage`. This is intentional:
- TanStack Query cache is ephemeral (cleared on logout, stale on refresh)
- AsyncStorage survives app restarts and logouts
- Failed messages should persist until explicitly dismissed or successfully sent

The downside is that the failed queue is separate from the messages cache, which means:
- All dedup logic must merge both sources
- The failed queue must be checked when displaying messages
- Removing from the failed queue must also update the UI

### 2. AsyncStorage Writes Are Fire-and-Forget

The persistence effect (`setItem('failed_messages', ...)`) fires on every render where `failedMessages` changes. This means it can write frequently (every time a message fails or is retried). AsyncStorage is fast (async, batched), but excessive writes can delay the JS thread:

```typescript
// Potential optimization: debounce persistence
useEffect(() => {
    const timeout = setTimeout(() => {
        AsyncStorage.setItem('failed_messages', JSON.stringify(failedMessages));
    }, 500);
    return () => clearTimeout(timeout);
}, [failedMessages]);
```

### 3. Temp IDs Must Be Unique and Non-Repeating

Temp IDs use `temp-${Date.now()}`. If two messages are sent in the same millisecond, they'd share the same temp ID and one would be lost. In practice, this is extremely unlikely, but using `temp-${Date.now()}-${Math.random()}` would make it bulletproof.

### 4. Retry Count Should Have a Maximum

Without a maximum retry count, a message could be retried indefinitely, each time consuming data and battery. A reasonable limit is 3-5 retries before giving up and keeping the message as permanently failed:

```typescript
.catch(() => {
    if ((failedMsg.retry_count || 0) < 3) {
        setFailedMessage(conversationId, {
            ...failedMsg,
            retry_count: (failedMsg.retry_count || 0) + 1
        });
    }
    // After 3 failures, message stays as failed without auto-retry
});
```

## Related Documents

- [Chat System Overview](./01-overview.md) -- Architecture and hooks
- [Message Sync Mechanism](./03-message-sync-mechanism.md) -- Deduplication with failed queue
- [AsyncStorage Strategy](../../04-api-services/05-secure-storage-strategy.md) -- AsyncStorage patterns and security
- [Optimistic Update Pattern](../../08-hooks-and-patterns/03-optimistic-update-pattern.md) -- Mutations with rollback
