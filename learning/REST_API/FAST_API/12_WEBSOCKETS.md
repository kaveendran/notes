# 12 — FastAPI: WebSockets

## Basic WebSocket

```python
from fastapi import WebSocket, WebSocketDisconnect

@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    try:
        while True:
            data = await websocket.receive_text()
            await websocket.send_text(f"Echo: {data}")
    except WebSocketDisconnect:
        print("Client disconnected")
```

---

## Connection Manager (Multi-Client)

```python
from typing import Dict, Set
import json

class ConnectionManager:
    def __init__(self):
        # user_id -> Set of connections (one user may have multiple tabs)
        self.active_connections: Dict[int, Set[WebSocket]] = {}

    async def connect(self, websocket: WebSocket, user_id: int):
        await websocket.accept()
        if user_id not in self.active_connections:
            self.active_connections[user_id] = set()
        self.active_connections[user_id].add(websocket)

    def disconnect(self, websocket: WebSocket, user_id: int):
        if user_id in self.active_connections:
            self.active_connections[user_id].discard(websocket)
            if not self.active_connections[user_id]:
                del self.active_connections[user_id]

    async def send_to_user(self, user_id: int, message: dict):
        if user_id in self.active_connections:
            dead = set()
            for ws in self.active_connections[user_id]:
                try:
                    await ws.send_json(message)
                except Exception:
                    dead.add(ws)
            self.active_connections[user_id] -= dead

    async def broadcast(self, message: dict, exclude_user: int | None = None):
        for user_id, connections in list(self.active_connections.items()):
            if user_id != exclude_user:
                await self.send_to_user(user_id, message)


manager = ConnectionManager()
```

---

## Chat Room Implementation

```python
@app.websocket("/ws/chat/{room_id}")
async def chat_websocket(
    websocket: WebSocket,
    room_id: str,
    token: str,          # Pass token as query param
    db: DBSession = Depends(get_db),
):
    # Authenticate WebSocket connection
    try:
        payload = decode_token(token)
        user = await db.get(User, int(payload["sub"]))
        if not user:
            await websocket.close(code=4001, reason="Unauthorized")
            return
    except Exception:
        await websocket.close(code=4001, reason="Unauthorized")
        return

    await manager.connect(websocket, user.id)

    # Announce join
    await manager.broadcast({
        "type": "system",
        "message": f"{user.name} joined the room",
        "room_id": room_id,
    })

    try:
        while True:
            data = await websocket.receive_json()

            if data.get("type") == "message":
                # Save to DB
                message = await chat_service.save_message(
                    db, user.id, room_id, data["content"]
                )

                # Broadcast to all in room
                await manager.broadcast({
                    "type": "message",
                    "room_id": room_id,
                    "user": {"id": user.id, "name": user.name},
                    "content": data["content"],
                    "timestamp": message.created_at.isoformat(),
                })

            elif data.get("type") == "typing":
                await manager.broadcast({
                    "type": "typing",
                    "user_id": user.id,
                    "user_name": user.name,
                }, exclude_user=user.id)

    except WebSocketDisconnect:
        manager.disconnect(websocket, user.id)
        await manager.broadcast({
            "type": "system",
            "message": f"{user.name} left the room",
            "room_id": room_id,
        })
```

---

## Heartbeat / Keep-Alive

```python
import asyncio

@app.websocket("/ws/live")
async def live_websocket(websocket: WebSocket):
    await websocket.accept()

    async def ping():
        while True:
            await asyncio.sleep(30)
            try:
                await websocket.send_json({"type": "ping"})
            except Exception:
                break

    ping_task = asyncio.create_task(ping())

    try:
        while True:
            data = await websocket.receive_json()
            if data.get("type") == "pong":
                continue   # Client is alive
            # Handle other messages
    except WebSocketDisconnect:
        pass
    finally:
        ping_task.cancel()
```

---

## WebSocket with Redis Pub/Sub (Multi-Server)

```python
# Broadcast across multiple API instances using Redis
import redis.asyncio as aioredis

redis_client: aioredis.Redis = None


async def redis_listener():
    """Subscribe to Redis channel and broadcast to WebSocket clients."""
    pubsub = redis_client.pubsub()
    await pubsub.subscribe("chat:global")

    async for message in pubsub.listen():
        if message["type"] == "message":
            data = json.loads(message["data"])
            await manager.broadcast(data)


@asynccontextmanager
async def lifespan(app: FastAPI):
    global redis_client
    redis_client = aioredis.from_url("redis://localhost:6379")
    asyncio.create_task(redis_listener())
    yield
    await redis_client.close()


# In your route, publish to Redis instead of direct broadcast
async def send_message_to_all(message: dict):
    await redis_client.publish("chat:global", json.dumps(message))
```

---

## Frontend Client Example (JavaScript)

```javascript
const ws = new WebSocket(`wss://api.example.com/ws/chat/room1?token=${token}`);

ws.onopen = () => {
    console.log("Connected");
    ws.send(JSON.stringify({ type: "message", content: "Hello!" }));
};

ws.onmessage = (event) => {
    const data = JSON.parse(event.data);
    if (data.type === "ping") {
        ws.send(JSON.stringify({ type: "pong" }));
    } else {
        displayMessage(data);
    }
};

ws.onclose = (event) => {
    console.log(`Disconnected: ${event.code} - ${event.reason}`);
    // Reconnect after 3 seconds
    setTimeout(connect, 3000);
};

ws.onerror = (error) => console.error("WebSocket error:", error);
```

---

## Next Steps
→ `13_FILE_UPLOADS.md` — File handling and storage
