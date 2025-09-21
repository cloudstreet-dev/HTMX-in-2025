# Chapter 7: Real-time Features with WebSockets and SSE - Making Your App Feel Alive

## The Real-Time Revolution Without the Complexity

In 2025, users expect apps to update in real-time. Stock prices, chat messages, notifications—everything should just appear without refreshing. In the old days, this meant WebSocket libraries, state synchronization nightmares, and enough JavaScript to launch a space shuttle. With HTMX? It's just a few attributes.

## Server-Sent Events (SSE): The Underrated Hero

SSE is like WebSockets' responsible older sibling who doesn't get enough credit. Perfect for when your server needs to push updates but clients don't need to talk back much.

### Basic SSE Setup

```html
<!-- Include the SSE extension -->
<script src="https://unpkg.com/htmx.org/dist/ext/sse.js"></script>

<!-- Connect to SSE endpoint -->
<div hx-ext="sse" sse-connect="/api/events">
    <!-- This div is now connected to your SSE stream -->

    <div hx-trigger="sse:new-message"
         hx-get="/api/messages/latest"
         hx-swap="afterbegin"
         id="message-list">
        <!-- Messages appear here when SSE fires 'new-message' event -->
    </div>

    <div hx-trigger="sse:user-count"
         hx-swap="innerHTML"
         id="user-count">
        <!-- User count updates automatically -->
    </div>
</div>
```

### Server-Side SSE (Node.js Example)

```javascript
app.get('/api/events', (req, res) => {
    res.writeHead(200, {
        'Content-Type': 'text/event-stream',
        'Cache-Control': 'no-cache',
        'Connection': 'keep-alive',
        'Access-Control-Allow-Origin': '*'
    });

    // Send events
    const sendEvent = (eventName, data) => {
        res.write(`event: ${eventName}\n`);
        res.write(`data: ${JSON.stringify(data)}\n\n`);
    };

    // Send initial connection event
    sendEvent('connected', { status: 'Connected to real-time stream' });

    // Send periodic updates
    const interval = setInterval(() => {
        sendEvent('user-count', { count: getOnlineUsers() });
    }, 5000);

    // Send message notifications
    messageEmitter.on('new-message', (message) => {
        sendEvent('new-message', { id: message.id });
    });

    // Clean up on disconnect
    req.on('close', () => {
        clearInterval(interval);
        res.end();
    });
});
```

### Advanced SSE Patterns

```html
<!-- Multiple event types from single connection -->
<div hx-ext="sse" sse-connect="/api/dashboard-stream">
    <!-- Stock prices -->
    <div id="stocks">
        <div hx-trigger="sse:stock-update"
             hx-swap="innerHTML">
            Loading stocks...
        </div>
    </div>

    <!-- News feed -->
    <div id="news">
        <div hx-trigger="sse:breaking-news"
             hx-get="/api/news/latest"
             hx-swap="afterbegin">
            <!-- Breaking news appears here -->
        </div>
    </div>

    <!-- System notifications -->
    <div id="notifications"
         hx-trigger="sse:notification"
         hx-swap="afterbegin">
        <!-- Notifications stack here -->
    </div>

    <!-- Connection status -->
    <div hx-trigger="sse:error"
         hx-on::sse:error="this.innerHTML = '⚠️ Connection lost, reconnecting...'"
         id="connection-status">
        ✅ Connected
    </div>
</div>
```

### SSE with Direct HTML Updates

```html
<!-- SSE can send HTML directly -->
<div hx-ext="sse"
     sse-connect="/api/html-stream"
     sse-swap="message">
    <!-- Server sends HTML in SSE messages, HTMX swaps it directly -->
</div>

<!-- Server sends: -->
<!-- event: message -->
<!-- data: <div class="update">New content at 3:45 PM</div> -->
```

## WebSockets: Full Duplex Communication

When you need true bidirectional communication, WebSockets are your friend. HTMX makes them surprisingly simple.

### Basic WebSocket Setup

```html
<!-- Include the WebSocket extension -->
<script src="https://unpkg.com/htmx.org/dist/ext/ws.js"></script>

<!-- Connect to WebSocket -->
<div hx-ext="ws" ws-connect="/ws/chat">
    <!-- Send messages -->
    <form ws-send>
        <input name="message" placeholder="Type a message...">
        <button type="submit">Send</button>
    </form>

    <!-- Receive messages -->
    <div id="chat-messages">
        <!-- Messages from WebSocket appear here -->
    </div>
</div>
```

### Advanced WebSocket Chat Room

```html
<div id="chat-room" hx-ext="ws" ws-connect="/ws/room/general">
    <!-- User list -->
    <div id="users-online"
         hx-trigger="ws:users-update"
         hx-swap="innerHTML">
        <h3>Online Users</h3>
        <ul></ul>
    </div>

    <!-- Chat messages -->
    <div id="messages"
         hx-trigger="ws:new-message"
         hx-swap="beforeend"
         class="message-container">
        <!-- Messages appear here -->
    </div>

    <!-- Typing indicators -->
    <div id="typing-indicators"
         hx-trigger="ws:typing"
         hx-swap="innerHTML">
    </div>

    <!-- Message input -->
    <form ws-send
          hx-on::input="handleTyping()"
          hx-on::submit="this.reset()">
        <input name="message"
               placeholder="Type your message..."
               autocomplete="off">
        <button type="submit">Send</button>
    </form>
</div>

<script>
let typingTimer;
function handleTyping() {
    clearTimeout(typingTimer);
    // Send typing indicator
    const ws = document.querySelector('[ws-connect]').__ws;
    ws.send(JSON.stringify({ type: 'typing', user: currentUser }));

    typingTimer = setTimeout(() => {
        ws.send(JSON.stringify({ type: 'stopped-typing', user: currentUser }));
    }, 1000);
}
</script>
```

### WebSocket Server (Node.js with ws)

```javascript
const WebSocket = require('ws');
const wss = new WebSocket.Server({ path: '/ws/chat' });

wss.on('connection', (ws) => {
    // Send initial data
    ws.send(JSON.stringify({
        type: 'users-update',
        html: renderUserList(getOnlineUsers())
    }));

    ws.on('message', (data) => {
        const message = JSON.parse(data);

        if (message.type === 'typing') {
            // Broadcast typing indicator
            broadcast({
                type: 'typing',
                html: `<span>${message.user} is typing...</span>`
            }, ws);
        } else if (message.message) {
            // Broadcast chat message
            const html = `
                <div class="message">
                    <strong>${message.user}:</strong> ${message.message}
                    <time>${new Date().toLocaleTimeString()}</time>
                </div>
            `;
            broadcast({ type: 'new-message', html });
        }
    });

    ws.on('close', () => {
        // Update user list for remaining users
        broadcast({
            type: 'users-update',
            html: renderUserList(getOnlineUsers())
        });
    });
});

function broadcast(data, exclude) {
    wss.clients.forEach((client) => {
        if (client !== exclude && client.readyState === WebSocket.OPEN) {
            client.send(JSON.stringify(data));
        }
    });
}
```

## Real-Time Patterns and Use Cases

### Live Dashboard

```html
<div class="dashboard" hx-ext="sse" sse-connect="/api/metrics-stream">
    <!-- CPU Usage -->
    <div class="metric">
        <h3>CPU Usage</h3>
        <div class="chart"
             hx-trigger="sse:cpu-update"
             hx-swap="innerHTML">
            <div class="bar" style="width: 0%">0%</div>
        </div>
    </div>

    <!-- Active Users -->
    <div class="metric">
        <h3>Active Users</h3>
        <div class="count"
             hx-trigger="sse:users-update"
             hx-swap="innerHTML">
            0
        </div>
    </div>

    <!-- Recent Activity Feed -->
    <div class="activity-feed">
        <h3>Recent Activity</h3>
        <ul hx-trigger="sse:activity"
            hx-swap="afterbegin">
            <!-- Activities appear here -->
        </ul>
    </div>
</div>

<style>
    @keyframes pulse {
        0% { transform: scale(1); }
        50% { transform: scale(1.05); }
        100% { transform: scale(1); }
    }

    .htmx-swapping {
        animation: pulse 0.3s ease-in-out;
    }
</style>
```

### Collaborative Editing

```html
<div hx-ext="ws" ws-connect="/ws/document/123">
    <!-- Document editor -->
    <div id="editor"
         contenteditable="true"
         hx-on::input="sendUpdate(this)"
         hx-trigger="ws:content-update"
         hx-swap="innerHTML">
        <!-- Document content -->
    </div>

    <!-- Cursor positions of other users -->
    <div id="user-cursors"
         hx-trigger="ws:cursor-update">
        <!-- Other users' cursor positions -->
    </div>

    <!-- Active editors -->
    <div id="active-editors"
         hx-trigger="ws:editors-update"
         hx-swap="innerHTML">
        <!-- List of users currently editing -->
    </div>
</div>

<script>
let updateTimer;
function sendUpdate(editor) {
    clearTimeout(updateTimer);
    updateTimer = setTimeout(() => {
        const ws = document.querySelector('[ws-connect]').__ws;
        ws.send(JSON.stringify({
            type: 'content-update',
            content: editor.innerHTML,
            cursor: window.getSelection().getRangeAt(0).startOffset
        }));
    }, 300);
}
</script>
```

### Real-Time Notifications

```html
<!-- Notification center with SSE -->
<div class="notification-center">
    <button onclick="toggleNotifications()">
        🔔 <span id="notification-count">0</span>
    </button>

    <div id="notification-dropdown"
         hx-ext="sse"
         sse-connect="/api/notifications"
         style="display: none;">

        <!-- Notification list -->
        <div id="notifications"
             hx-trigger="sse:notification"
             hx-swap="afterbegin">
            <!-- Notifications appear here -->
        </div>

        <!-- Mark all as read -->
        <button hx-post="/api/notifications/read-all"
                hx-target="#notifications"
                hx-swap="innerHTML">
            Mark all as read
        </button>
    </div>
</div>

<!-- Toast notifications for important alerts -->
<div id="toast-container"
     hx-ext="sse"
     sse-connect="/api/alerts"
     hx-trigger="sse:alert"
     hx-swap="afterbegin">
</div>

<style>
    .notification {
        padding: 10px;
        border-bottom: 1px solid #eee;
        transition: background-color 0.3s;
    }

    .notification.unread {
        background-color: #f0f8ff;
    }

    .toast {
        position: fixed;
        bottom: 20px;
        right: 20px;
        background: #333;
        color: white;
        padding: 15px;
        border-radius: 5px;
        animation: slideIn 0.3s;
    }

    @keyframes slideIn {
        from { transform: translateX(400px); }
        to { transform: translateX(0); }
    }
</style>
```

### Live Search with WebSocket

```html
<div hx-ext="ws" ws-connect="/ws/search">
    <!-- Search input -->
    <input type="search"
           placeholder="Search users..."
           hx-on::input="searchUsers(this.value)">

    <!-- Results update via WebSocket -->
    <div id="search-results"
         hx-trigger="ws:search-results"
         hx-swap="innerHTML">
        <!-- Results appear here instantly -->
    </div>
</div>

<script>
let searchTimer;
function searchUsers(query) {
    clearTimeout(searchTimer);
    searchTimer = setTimeout(() => {
        const ws = document.querySelector('[ws-connect]').__ws;
        ws.send(JSON.stringify({
            type: 'search',
            query: query
        }));
    }, 200);
}
</script>
```

## Handling Connection Issues

### Reconnection Strategies

```html
<!-- Auto-reconnecting SSE -->
<div hx-ext="sse"
     sse-connect="/api/stream"
     hx-on::sse:error="handleSSEError(event)">

    <div id="connection-status">
        ✅ Connected
    </div>

    <!-- Your real-time content -->
</div>

<script>
let reconnectAttempts = 0;
const maxReconnectAttempts = 5;
const reconnectDelay = 1000;

function handleSSEError(event) {
    const statusEl = document.getElementById('connection-status');

    if (reconnectAttempts < maxReconnectAttempts) {
        reconnectAttempts++;
        statusEl.innerHTML = `⚠️ Reconnecting... (Attempt ${reconnectAttempts})`;

        setTimeout(() => {
            // HTMX will auto-reconnect SSE
            statusEl.innerHTML = '✅ Connected';
        }, reconnectDelay * reconnectAttempts);
    } else {
        statusEl.innerHTML = '❌ Connection failed. Please refresh page.';
    }
}

// Reset counter on successful connection
document.addEventListener('sse:connected', () => {
    reconnectAttempts = 0;
});
</script>
```

### Offline Detection

```html
<div id="app" hx-ext="sse" sse-connect="/api/stream">
    <!-- Offline indicator -->
    <div id="offline-banner" style="display: none;">
        📡 You're offline. Some features may be unavailable.
    </div>

    <!-- Content -->
    <div id="content">
        <!-- Real-time content here -->
    </div>
</div>

<script>
window.addEventListener('online', () => {
    document.getElementById('offline-banner').style.display = 'none';
    // Reconnect to SSE
    htmx.find('[sse-connect]').setAttribute('sse-connect', '/api/stream');
});

window.addEventListener('offline', () => {
    document.getElementById('offline-banner').style.display = 'block';
});
</script>
```

## Performance Optimization

### Message Batching

```html
<!-- Server batches multiple updates -->
<div hx-ext="sse"
     sse-connect="/api/batch-stream"
     hx-trigger="sse:batch-update"
     hx-swap="innerHTML"
     hx-on::before-swap="processBatch(event)">
</div>

<script>
function processBatch(event) {
    // Process multiple updates at once
    const updates = JSON.parse(event.detail.serverResponse);
    updates.forEach(update => {
        const element = document.getElementById(update.id);
        if (element) {
            element.innerHTML = update.html;
        }
    });
    event.preventDefault(); // Prevent default swap
}
</script>
```

### Selective Updates

```html
<!-- Only update changed elements -->
<div hx-ext="ws" ws-connect="/ws/data">
    <div class="data-grid">
        <div id="cell-1" data-version="1">Value 1</div>
        <div id="cell-2" data-version="1">Value 2</div>
        <div id="cell-3" data-version="1">Value 3</div>
    </div>
</div>

<script>
document.addEventListener('ws:update', function(event) {
    const update = JSON.parse(event.detail.message);
    const element = document.getElementById(update.id);

    // Only update if version changed
    if (element && element.dataset.version !== update.version) {
        element.innerHTML = update.html;
        element.dataset.version = update.version;
    }
});
</script>
```

## Security Considerations

### Authentication for Real-Time Connections

```html
<!-- Pass auth token to SSE -->
<div hx-ext="sse"
     sse-connect="/api/stream"
     hx-headers='{"Authorization": "Bearer YOUR_TOKEN"}'>
    <!-- Authenticated real-time content -->
</div>

<!-- WebSocket with auth -->
<script>
// Authenticate WebSocket connection
const ws = new WebSocket(`wss://example.com/ws?token=${authToken}`);
</script>
```

### Rate Limiting

```javascript
// Server-side rate limiting
const connections = new Map();

wss.on('connection', (ws, req) => {
    const clientId = req.socket.remoteAddress;

    // Limit connections per client
    if (connections.get(clientId)?.size > 5) {
        ws.close(1008, 'Too many connections');
        return;
    }

    // Limit messages per second
    let messageCount = 0;
    const resetInterval = setInterval(() => {
        messageCount = 0;
    }, 1000);

    ws.on('message', (data) => {
        if (++messageCount > 10) {
            ws.close(1008, 'Rate limit exceeded');
            return;
        }
        // Process message
    });

    ws.on('close', () => {
        clearInterval(resetInterval);
    });
});
```

## Testing Real-Time Features

```html
<!-- Debug panel for real-time events -->
<div id="debug-panel" style="position: fixed; bottom: 0; right: 0;">
    <h4>Real-Time Debug</h4>
    <ul id="event-log"></ul>
</div>

<script>
// Log all real-time events
['sse:', 'ws:'].forEach(prefix => {
    document.addEventListener(prefix + '*', function(event) {
        const log = document.getElementById('event-log');
        const entry = document.createElement('li');
        entry.textContent = `${event.type}: ${JSON.stringify(event.detail)}`;
        log.appendChild(entry);

        // Keep only last 10 entries
        while (log.children.length > 10) {
            log.removeChild(log.firstChild);
        }
    });
});
</script>
```

## Summary: Real-Time Made Real Simple

You've just learned how to add real-time features that would have required entire frameworks in the past. With HTMX and a sprinkle of SSE or WebSockets, you can now:

- Stream live updates without managing client-side state
- Build chat applications without a chat library
- Create collaborative features without operational transformation libraries
- Handle connection issues gracefully
- Keep your real-time features performant and secure

The best part? Your server still just sends HTML, and your client still just swaps it into the DOM. Real-time features have never been this simple.

---

*Next: Chapter 8 - HTMX with Modern Backend Frameworks (Where we show how HTMX plays nicely with everyone from Django to Rails to that new framework that launched yesterday)*