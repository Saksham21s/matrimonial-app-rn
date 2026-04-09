# WebSocket Service

## Class Design

```typescript
class SocketService {
  socket: WebSocket | null = null;
  listeners: Set<SocketListener> = new Set();
  heartbeatId: ReturnType<typeof setInterval> | null = null;
  reconnectId: ReturnType<typeof setTimeout> | null = null;
  reconnectAttempts = 0;
  maxReconnectAttempts = 5;
  manualDisconnect = false;
}
```

## Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Connecting: connect()
    Connecting --> Connected: onopen
    Connected --> Disconnected: disconnect() / onclose
    Connected --> Connected: heartbeat (30s ping)
    Disconnected --> Connecting: reconnect (auto)
```

## Connection Setup

```typescript
connect() {
  if (this.socket?.readyState === WebSocket.OPEN) return;

  this.manualDisconnect = false;

  secureStorageService.getItem(STORAGE_KEYS.ACCESS_TOKEN)
    .then(res => {
      const token = res.data;
      if (!token) return; // No token -- wait for login

      this.token = token;
      this._establishConnection();
    });
}

_establishConnection() {
  let url = config.api.websocketUrl;
  if (this.token) {
    url += `${url.includes('?') ? '&' : '?'}token=${this.token}`;
  }

  this.socket = new WebSocket(url);

  this.socket.onopen = () => {
    this.reconnectAttempts = 0;
    this._dispatch('onOpen');

    // Heartbeat every 30 seconds
    this.heartbeatId = setInterval(() => {
      this.socket?.send(JSON.stringify({ type: 'ping' }));
    }, 30000);
  };

  this.socket.onmessage = (event) => {
    const payload = JSON.parse(event.data);
    if (payload.type === 'pong') return; // Ignore heartbeats
    this._dispatch('onMessage', payload);
  };

  this.socket.onclose = () => {
    clearInterval(this.heartbeatId);
    this._dispatch('onClose');

    // Auto-reconnect with cap
    if (!this.manualDisconnect && this.reconnectAttempts < this.maxReconnectAttempts) {
      this.reconnectId = setTimeout(() => {
        this.reconnectAttempts++;
        this.connect();
      }, 10000); // 10 second delay
    }
  };
}
```

## Listener Pattern

Uses a Set-based subscription model where each listener returns an unsubscribe function:

```typescript
addListener(listener: SocketListener): () => void {
  this.listeners.add(listener);
  return () => this.listeners.delete(listener);
}

_dispatch(event: string, data?: unknown) {
  this.listeners.forEach(listener => {
    if (listener[event]) listener[event](data);
  });
}
```

## Chat-Specific Operations

```typescript
// Subscribe to conversation messages
subscribeConversation(conversationId: string) {
  this.send({
    type: 'subscribe_conversation',
    conversation_id: String(conversationId),
  });
}

// Send message via WebSocket
sendMessage(conversationId, payload) {
  this.send({
    type: 'send_message',
    conversation_id: String(conversationId),
    content: payload.content || payload,
    message_type: payload.message_type || 'custom',
    meta_data: payload.meta_data || {},
  });
}
```

## Related Documents

- [Chat Real-time Sync](../03-state-management/04-chat-realtime-sync.md)
- [Chat Feature Overview](../06-features/02-chat/01-overview.md)
- [Socket Service Code](../services/socketService.md)
