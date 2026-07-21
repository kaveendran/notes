# 02 — Project: Real-Time Chat with WebSockets

## Architecture

```
Browser Clients                  FastAPI Server              Redis
    |                                  |                       |
    |-- ws://localhost:8000/ws/{room} ->|                       |
    |                                  |-- SUBSCRIBE room:* -->|
    |-- {"type":"message","text":"hi"} |                       |
    |                                  |-- PUBLISH room:x ---> |
    |                                  |<-- message event ---- |
    |<- {"type":"message","from":"..."} |                       |
```

Single server for learning. Redis scaling added at the end.

---

## Dependencies

```bash
pip install fastapi uvicorn websockets redis asyncio-redis
```

---

## Project Structure

```
chat_app/
├── main.py              # FastAPI app + WebSocket endpoints
├── connection_manager.py # Tracks active connections per room
├── models.py            # Message type schemas
├── static/
│   └── index.html       # Browser client
└── test_client.py       # Python WS test client
```

---

## models.py — Message Types

```python
from pydantic import BaseModel
from typing import Literal, Optional
from datetime import datetime
import uuid


class ChatMessage(BaseModel):
    """All messages between client and server use this schema."""
    type: Literal["message", "join", "leave", "typing", "private", "user_list"]
    room: str
    sender: str
    text: Optional[str] = None
    to: Optional[str] = None          # for private messages
    users: Optional[list[str]] = None # for user_list broadcasts
    timestamp: str = ""
    message_id: str = ""

    def __init__(self, **data):
        super().__init__(**data)
        if not self.timestamp:
            self.timestamp = datetime.utcnow().isoformat()
        if not self.message_id:
            self.message_id = str(uuid.uuid4())
```

**Message type contract:**
| type | Sent by | Payload fields | Meaning |
|------|---------|---------------|---------|
| message | client | text | Normal chat message to room |
| join | server | sender, room | Broadcast when user joins |
| leave | server | sender, room | Broadcast when user leaves |
| typing | client | (none extra) | User is typing indicator |
| private | client | to, text | Private message to one user |
| user_list | server | users | Full list of online users in room |

---

## connection_manager.py

```python
from fastapi import WebSocket
from typing import dict, list, Optional
import asyncio
import json


class ConnectionManager:
    """
    Tracks all active WebSocket connections.

    Structure:
        rooms: {
            "room_name": {
                "username": WebSocket,
                ...
            }
        }
    """

    def __init__(self):
        # room_name -> {username -> WebSocket}
        self.rooms: dict[str, dict[str, WebSocket]] = {}

    async def connect(self, websocket: WebSocket, room: str, username: str):
        await websocket.accept()
        if room not in self.rooms:
            self.rooms[room] = {}
        self.rooms[room][username] = websocket

    def disconnect(self, room: str, username: str):
        if room in self.rooms:
            self.rooms[room].pop(username, None)
            # Clean up empty rooms
            if not self.rooms[room]:
                del self.rooms[room]

    def get_users_in_room(self, room: str) -> list[str]:
        return list(self.rooms.get(room, {}).keys())

    def get_websocket(self, room: str, username: str) -> Optional[WebSocket]:
        return self.rooms.get(room, {}).get(username)

    async def send_personal(self, message: dict, websocket: WebSocket):
        """Send to one specific connection."""
        await websocket.send_json(message)

    async def broadcast_to_room(self, message: dict, room: str, exclude: Optional[str] = None):
        """Send to all users in a room, optionally excluding the sender."""
        if room not in self.rooms:
            return

        disconnected = []
        for username, ws in self.rooms[room].items():
            if exclude and username == exclude:
                continue
            try:
                await ws.send_json(message)
            except Exception:
                # Connection died without clean close
                disconnected.append(username)

        # Clean up dead connections
        for username in disconnected:
            self.disconnect(room, username)

    async def send_to_user(self, message: dict, room: str, target_username: str) -> bool:
        """Send a private message to a specific user. Returns True if delivered."""
        ws = self.get_websocket(room, target_username)
        if ws:
            try:
                await ws.send_json(message)
                return True
            except Exception:
                self.disconnect(room, target_username)
        return False
```

---

## main.py — FastAPI + WebSocket Server

```python
from fastapi import FastAPI, WebSocket, WebSocketDisconnect, Query
from fastapi.staticfiles import StaticFiles
from fastapi.responses import HTMLResponse
import json
import logging
from datetime import datetime
import uuid

from connection_manager import ConnectionManager

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

app = FastAPI(title="Real-Time Chat")
manager = ConnectionManager()

# Serve static files (HTML client)
# app.mount("/static", StaticFiles(directory="static"), name="static")


@app.get("/")
async def get():
    """Serve the chat HTML page."""
    with open("static/index.html") as f:
        return HTMLResponse(f.read())


@app.get("/rooms")
async def list_rooms():
    """List all active rooms and user counts."""
    return {
        room: {
            "user_count": len(users),
            "users": list(users.keys())
        }
        for room, users in manager.rooms.items()
    }


@app.websocket("/ws/{room}")
async def websocket_endpoint(
    websocket: WebSocket,
    room: str,
    username: str = Query(..., description="Username for this session")
):
    """
    WebSocket endpoint for room-based chat.

    URL: ws://localhost:8000/ws/general?username=alice
    """
    # Reject duplicate username in same room
    if username in manager.get_users_in_room(room):
        await websocket.accept()
        await websocket.send_json({
            "type": "error",
            "text": f"Username '{username}' is already taken in room '{room}'"
        })
        await websocket.close(code=4001)
        return

    await manager.connect(websocket, room, username)
    logger.info(f"{username} joined room '{room}'")

    # Announce join to everyone else in the room
    join_msg = {
        "type": "join",
        "room": room,
        "sender": username,
        "text": f"{username} joined the room",
        "timestamp": datetime.utcnow().isoformat(),
        "message_id": str(uuid.uuid4())
    }
    await manager.broadcast_to_room(join_msg, room, exclude=username)

    # Send the current user list to the new joiner
    await manager.send_personal(
        {
            "type": "user_list",
            "room": room,
            "sender": "system",
            "users": manager.get_users_in_room(room),
            "timestamp": datetime.utcnow().isoformat(),
            "message_id": str(uuid.uuid4())
        },
        websocket
    )

    try:
        while True:
            # Wait for a message from this client
            raw = await websocket.receive_text()

            try:
                data = json.loads(raw)
            except json.JSONDecodeError:
                await manager.send_personal(
                    {"type": "error", "text": "Invalid JSON"},
                    websocket
                )
                continue

            msg_type = data.get("type", "message")

            if msg_type == "message":
                # Broadcast to entire room including sender
                broadcast = {
                    "type": "message",
                    "room": room,
                    "sender": username,
                    "text": data.get("text", ""),
                    "timestamp": datetime.utcnow().isoformat(),
                    "message_id": str(uuid.uuid4())
                }
                await manager.broadcast_to_room(broadcast, room)

            elif msg_type == "typing":
                # Broadcast typing indicator to everyone except sender
                typing_msg = {
                    "type": "typing",
                    "room": room,
                    "sender": username,
                    "timestamp": datetime.utcnow().isoformat(),
                    "message_id": str(uuid.uuid4())
                }
                await manager.broadcast_to_room(typing_msg, room, exclude=username)

            elif msg_type == "private":
                # Private message — only to target user
                target = data.get("to")
                if not target:
                    await manager.send_personal(
                        {"type": "error", "text": "Private message missing 'to' field"},
                        websocket
                    )
                    continue

                private_msg = {
                    "type": "private",
                    "room": room,
                    "sender": username,
                    "to": target,
                    "text": data.get("text", ""),
                    "timestamp": datetime.utcnow().isoformat(),
                    "message_id": str(uuid.uuid4())
                }

                delivered = await manager.send_to_user(private_msg, room, target)

                if not delivered:
                    await manager.send_personal(
                        {"type": "error", "text": f"User '{target}' not found in room"},
                        websocket
                    )
                else:
                    # Echo back to sender so they see their own private message
                    await manager.send_personal(private_msg, websocket)

            else:
                await manager.send_personal(
                    {"type": "error", "text": f"Unknown message type: {msg_type}"},
                    websocket
                )

    except WebSocketDisconnect:
        manager.disconnect(room, username)
        logger.info(f"{username} left room '{room}'")

        # Announce departure to remaining users
        leave_msg = {
            "type": "leave",
            "room": room,
            "sender": username,
            "text": f"{username} left the room",
            "users": manager.get_users_in_room(room),  # updated list
            "timestamp": datetime.utcnow().isoformat(),
            "message_id": str(uuid.uuid4())
        }
        await manager.broadcast_to_room(leave_msg, room)


if __name__ == "__main__":
    import uvicorn
    uvicorn.run("main:app", host="0.0.0.0", port=8000, reload=True)
```

---

## static/index.html — Browser Client

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>WebSocket Chat</title>
    <style>
        body { font-family: sans-serif; max-width: 800px; margin: 40px auto; padding: 0 20px; }
        #messages { border: 1px solid #ccc; height: 400px; overflow-y: auto; padding: 10px; margin-bottom: 10px; }
        .message { margin: 4px 0; }
        .join { color: green; font-style: italic; }
        .leave { color: red; font-style: italic; }
        .private { color: purple; font-weight: bold; }
        .typing { color: gray; font-style: italic; font-size: 0.85em; }
        .system { color: gray; }
        #users { border: 1px solid #ccc; padding: 10px; min-height: 50px; margin-bottom: 10px; }
        input, button { padding: 8px; margin: 2px; }
        #message-input { width: 60%; }
    </style>
</head>
<body>
    <h2>WebSocket Chat</h2>

    <div>
        <input id="room-input" placeholder="Room name" value="general">
        <input id="username-input" placeholder="Username" value="alice">
        <button onclick="connect()">Connect</button>
        <button onclick="disconnect()">Disconnect</button>
        <span id="status" style="color:red">Disconnected</span>
    </div>

    <p><strong>Online:</strong> <span id="users"></span></p>
    <div id="messages"></div>

    <div>
        <input id="message-input" placeholder="Type a message..." onkeydown="handleKey(event)">
        <button onclick="sendMessage()">Send</button>

        <input id="private-to" placeholder="Private to (username)">
        <button onclick="sendPrivate()">Send Private</button>
    </div>

    <script>
        let ws = null;
        let typingTimeout = null;

        function connect() {
            const room = document.getElementById('room-input').value;
            const username = document.getElementById('username-input').value;
            const url = `ws://localhost:8000/ws/${room}?username=${username}`;

            ws = new WebSocket(url);

            ws.onopen = () => {
                document.getElementById('status').textContent = 'Connected';
                document.getElementById('status').style.color = 'green';
                addMessage({ type: 'system', text: `Connected to room '${room}' as '${username}'` });
            };

            ws.onmessage = (event) => {
                const msg = JSON.parse(event.data);
                handleMessage(msg);
            };

            ws.onclose = (event) => {
                document.getElementById('status').textContent = `Disconnected (${event.code})`;
                document.getElementById('status').style.color = 'red';
            };

            ws.onerror = (error) => {
                addMessage({ type: 'system', text: 'WebSocket error' });
            };
        }

        function disconnect() {
            if (ws) ws.close(1000, "User disconnected");
        }

        function handleMessage(msg) {
            switch (msg.type) {
                case 'message':
                    addMessage(msg);
                    break;
                case 'join':
                    addMessage({ type: 'join', text: msg.text });
                    break;
                case 'leave':
                    addMessage({ type: 'leave', text: msg.text });
                    if (msg.users) updateUserList(msg.users);
                    break;
                case 'typing':
                    showTyping(msg.sender);
                    break;
                case 'private':
                    addMessage({ type: 'private', text: `[PM] ${msg.sender} → ${msg.to}: ${msg.text}` });
                    break;
                case 'user_list':
                    updateUserList(msg.users);
                    break;
                case 'error':
                    addMessage({ type: 'system', text: `ERROR: ${msg.text}` });
                    break;
            }
        }

        function addMessage(msg) {
            const div = document.getElementById('messages');
            const el = document.createElement('div');
            el.className = `message ${msg.type || ''}`;

            if (msg.type === 'message') {
                const time = new Date().toLocaleTimeString();
                el.textContent = `[${time}] ${msg.sender}: ${msg.text}`;
            } else {
                el.textContent = msg.text;
            }

            div.appendChild(el);
            div.scrollTop = div.scrollHeight;
        }

        function updateUserList(users) {
            document.getElementById('users').textContent = users.join(', ');
        }

        function showTyping(sender) {
            // Simple: just log it
            const existing = document.getElementById('typing-indicator');
            if (existing) existing.remove();

            const div = document.getElementById('messages');
            const el = document.createElement('div');
            el.id = 'typing-indicator';
            el.className = 'typing';
            el.textContent = `${sender} is typing...`;
            div.appendChild(el);

            setTimeout(() => el.remove(), 2000);
        }

        function sendMessage() {
            const input = document.getElementById('message-input');
            if (!ws || !input.value.trim()) return;

            ws.send(JSON.stringify({ type: 'message', text: input.value }));
            input.value = '';
        }

        function sendPrivate() {
            const to = document.getElementById('private-to').value;
            const text = document.getElementById('message-input').value;
            if (!ws || !to || !text) return;

            ws.send(JSON.stringify({ type: 'private', to: to, text: text }));
            document.getElementById('message-input').value = '';
        }

        function handleKey(event) {
            if (event.key === 'Enter') {
                sendMessage();
                return;
            }

            // Send typing indicator with debounce
            if (ws && ws.readyState === WebSocket.OPEN) {
                if (typingTimeout) clearTimeout(typingTimeout);
                typingTimeout = setTimeout(() => {
                    ws.send(JSON.stringify({ type: 'typing' }));
                }, 300);
            }
        }
    </script>
</body>
</html>
```

---

## test_client.py — Python WebSocket Test Script

```python
"""
Test the chat server programmatically.
Run the server first: uvicorn main:app --reload
Then: python test_client.py
"""
import asyncio
import websockets
import json
from datetime import datetime


SERVER = "ws://localhost:8000"


async def chat_client(room: str, username: str, messages: list[str], listen_duration: float = 3.0):
    """Connect as a user, send messages, listen for a bit, disconnect."""
    url = f"{SERVER}/ws/{room}?username={username}"

    async with websockets.connect(url) as ws:
        print(f"[{username}] Connected to room '{room}'")

        # Listener task — runs while we send messages
        async def listen():
            try:
                while True:
                    raw = await ws.recv()
                    msg = json.loads(raw)
                    print(f"[{username}] RECEIVED: {json.dumps(msg, indent=2)}")
            except websockets.exceptions.ConnectionClosed:
                print(f"[{username}] Connection closed")

        listener = asyncio.create_task(listen())

        # Send our messages
        await asyncio.sleep(0.5)  # Let join event arrive first

        for text in messages:
            payload = {"type": "message", "text": text}
            await ws.send(json.dumps(payload))
            print(f"[{username}] SENT: {text}")
            await asyncio.sleep(0.5)

        # Listen for incoming messages for a bit
        await asyncio.sleep(listen_duration)
        listener.cancel()

    print(f"[{username}] Disconnected")


async def test_private_message():
    """Test private messaging between two users."""
    async def alice():
        url = f"{SERVER}/ws/general?username=alice"
        async with websockets.connect(url) as ws:
            await asyncio.sleep(1)  # Wait for bob to connect

            # Send private message to bob
            await ws.send(json.dumps({
                "type": "private",
                "to": "bob",
                "text": "Hey Bob, this is private!"
            }))

            # Listen for reply
            await asyncio.sleep(2)
            raw = await ws.recv()
            print(f"[alice] Got: {json.loads(raw)}")

    async def bob():
        url = f"{SERVER}/ws/general?username=bob"
        async with websockets.connect(url) as ws:
            await asyncio.sleep(0.5)  # Connect after alice

            # Wait for private message
            raw = await ws.recv()
            msg = json.loads(raw)
            print(f"[bob] Got private message: {msg}")

            # Reply
            await ws.send(json.dumps({
                "type": "private",
                "to": "alice",
                "text": "Hey Alice! Got your message!"
            }))
            await asyncio.sleep(2)

    await asyncio.gather(alice(), bob())


async def main():
    print("=== Test 1: Multiple users in same room ===")
    await asyncio.gather(
        chat_client("general", "alice", ["Hello everyone!", "How's it going?"], 4.0),
        chat_client("general", "bob",   ["Hi Alice!", "Doing great!"],           4.0),
        chat_client("general", "carol", ["Hey all!"],                             4.0),
    )

    print("\n=== Test 2: Private messages ===")
    await test_private_message()


if __name__ == "__main__":
    asyncio.run(main())
```

---

## Running the Server

```bash
# Install dependencies
pip install fastapi uvicorn websockets

# Start server
uvicorn main:app --host 0.0.0.0 --port 8000 --reload

# Open browser
# http://localhost:8000

# Or test with Python client
python test_client.py
```

---

## Scaling to Multiple Servers: Redis Pub/Sub

When you run multiple server instances behind a load balancer, the `ConnectionManager` only knows about connections on its own process. Use Redis to bridge between servers.

```
Architecture:
  Client A ─── Server 1 ─── publishes ──► Redis ──► subscribes ─── Server 2 ─── Client B
```

```python
# redis_manager.py — drop-in replacement for ConnectionManager broadcast
import asyncio
import json
import redis.asyncio as aioredis
from fastapi import WebSocket


class RedisConnectionManager:
    def __init__(self, redis_url: str = "redis://localhost:6379"):
        self.redis = aioredis.from_url(redis_url)
        self.pubsub = self.redis.pubsub()
        # Local connections on THIS server instance only
        self.local_rooms: dict[str, dict[str, WebSocket]] = {}

    async def connect(self, websocket: WebSocket, room: str, username: str):
        await websocket.accept()
        if room not in self.local_rooms:
            self.local_rooms[room] = {}
            # Subscribe to this room's Redis channel
            await self.pubsub.subscribe(f"room:{room}")
            # Start listener task for this room
            asyncio.create_task(self._redis_listener(room))
        self.local_rooms[room][username] = websocket

    async def _redis_listener(self, room: str):
        """Listen to Redis channel and forward to local WebSocket clients."""
        async for message in self.pubsub.listen():
            if message["type"] == "message":
                data = json.loads(message["data"])
                # Deliver to all local clients in this room
                if room in self.local_rooms:
                    for username, ws in list(self.local_rooms[room].items()):
                        try:
                            await ws.send_json(data)
                        except Exception:
                            self.local_rooms[room].pop(username, None)

    async def broadcast_to_room(self, message: dict, room: str, exclude: str = None):
        """Publish to Redis — all servers will receive and forward to their clients."""
        if exclude:
            message["_exclude"] = exclude
        await self.redis.publish(f"room:{room}", json.dumps(message))

    def disconnect(self, room: str, username: str):
        if room in self.local_rooms:
            self.local_rooms[room].pop(username, None)
```

> This pattern is used in production by Discord, Slack, and most large-scale chat systems. Redis is the message bus; each server only manages its own WebSocket connections locally.

---

## Key Takeaways

> The `ConnectionManager` class is the heart of WebSocket room management — it maps rooms to usernames to WebSocket objects.

> Message types as structured JSON (not raw strings) make it trivial to add new event types without breaking the client.

> For single-server: in-memory manager is fine. For multi-server: Redis pub/sub replaces the broadcast layer.
