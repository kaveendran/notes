# Project 04 — Real-Time Chat API (WebSockets + Redis)

## Goal
Build a Slack-like chat system. Master WebSockets, Redis Pub/Sub for multi-server scaling, message persistence, and real-time presence.

## What You'll Practice
- WebSocket connection management
- Redis Pub/Sub for multi-instance broadcasting
- Message persistence + retrieval
- Read receipts and typing indicators
- Online presence tracking
- File sharing in chat
- Rate limiting WebSocket messages
- Load testing WebSocket endpoints

---

## Data Models

```
Workspace
└── channels (One-to-Many)
└── members (M2M via WorkspaceMember)

Channel
├── workspace (Workspace)
├── messages (One-to-Many)
├── members (M2M via ChannelMember)
└── type: public|private|direct

Message
├── channel (Channel)
├── author (User)
├── reply_to (self-ref — thread)
├── attachments (One-to-Many)
├── reactions (One-to-Many via Reaction)
└── edited_at, deleted_at

DirectMessage (alternative: DM channel)
├── participants (M2M)
└── messages (One-to-Many)
```

---

## WebSocket Architecture

```
Client A ──WS──► Server 1 ──publish──► Redis Pub/Sub
Client B ──WS──► Server 1             │
Client C ──WS──► Server 2 ◄subscribe─┘
                              │
              Server 2 broadcasts to Client C
```

---

## Core Implementation

### Connection Manager with Redis

```python
# app/chat/manager.py
import json
import asyncio
from redis.asyncio import Redis
from fastapi import WebSocket

class ChatManager:
    def __init__(self, redis: Redis):
        self.redis = redis
        self.connections: dict[str, set[WebSocket]] = {}
        # channel_id -> set of websockets on THIS server

    async def connect(self, websocket: WebSocket, channel_id: str, user_id: int):
        await websocket.accept()
        if channel_id not in self.connections:
            self.connections[channel_id] = set()
        self.connections[channel_id].add(websocket)

        # Track presence in Redis
        await self.redis.setex(f"online:{user_id}", 300, "1")
        await self.redis.sadd(f"channel:{channel_id}:online", user_id)

    async def disconnect(self, websocket: WebSocket, channel_id: str, user_id: int):
        if channel_id in self.connections:
            self.connections[channel_id].discard(websocket)
        await self.redis.delete(f"online:{user_id}")
        await self.redis.srem(f"channel:{channel_id}:online", user_id)

    async def publish(self, channel_id: str, event: dict):
        """Publish to Redis — reaches ALL server instances."""
        await self.redis.publish(
            f"channel:{channel_id}",
            json.dumps(event, default=str)
        )

    async def broadcast_local(self, channel_id: str, event: dict):
        """Broadcast to WebSockets on THIS server only."""
        if channel_id not in self.connections:
            return
        dead = set()
        for ws in self.connections[channel_id]:
            try:
                await ws.send_json(event)
            except Exception:
                dead.add(ws)
        self.connections[channel_id] -= dead

    async def listen(self):
        """Redis subscriber — runs in background task."""
        pubsub = self.redis.pubsub()
        await pubsub.psubscribe("channel:*")

        async for message in pubsub.listen():
            if message["type"] != "pmessage":
                continue
            channel_id = message["channel"].decode().split("channel:")[1]
            event = json.loads(message["data"])
            await self.broadcast_local(channel_id, event)
```

### WebSocket Endpoint

```python
@router.websocket("/ws/channels/{channel_id}")
async def channel_websocket(
    websocket: WebSocket,
    channel_id: int,
    token: str,
):
    user = await authenticate_ws(token)
    channel = await channel_repo.get(channel_id)

    if not await channel_repo.is_member(channel_id, user.id):
        await websocket.close(4003, "Not a member")
        return

    await manager.connect(websocket, str(channel_id), user.id)

    # Announce presence
    await manager.publish(str(channel_id), {
        "type": "presence",
        "user_id": user.id,
        "status": "online",
    })

    try:
        while True:
            data = await websocket.receive_json()
            event_type = data.get("type")

            if event_type == "message":
                # Persist to DB
                message = await message_repo.create({
                    "channel_id": channel_id,
                    "author_id": user.id,
                    "content": data["content"],
                    "reply_to_id": data.get("reply_to_id"),
                })

                # Publish to all instances
                await manager.publish(str(channel_id), {
                    "type": "message",
                    "message": MessageResponse.model_validate(message).model_dump(),
                })

            elif event_type == "typing":
                await manager.publish(str(channel_id), {
                    "type": "typing",
                    "user_id": user.id,
                    "user_name": user.name,
                    "is_typing": data.get("is_typing", True),
                })

            elif event_type == "read":
                await message_repo.mark_read(channel_id, user.id, data["last_message_id"])
                await manager.publish(str(channel_id), {
                    "type": "read_receipt",
                    "user_id": user.id,
                    "last_read_id": data["last_message_id"],
                })

    except WebSocketDisconnect:
        await manager.disconnect(websocket, str(channel_id), user.id)
        await manager.publish(str(channel_id), {
            "type": "presence",
            "user_id": user.id,
            "status": "offline",
        })
```

---

## Migrations Plan

```
001_create_workspaces
002_create_channels
003_create_workspace_members
004_create_channel_members
005_create_messages
006_create_message_reactions
007_create_message_attachments
008_add_messages_fts_index
009_add_message_thread_support    (reply_to_id column)
010_create_user_channel_reads     (read receipts)
```

---

## API Endpoints

```
Workspaces:
  POST   /workspaces
  GET    /workspaces
  POST   /workspaces/{id}/invite
  GET    /workspaces/{id}/members

Channels:
  GET    /workspaces/{id}/channels
  POST   /workspaces/{id}/channels
  POST   /channels/{id}/join
  POST   /channels/{id}/leave
  GET    /channels/{id}/members
  GET    /channels/{id}/online-count

Messages:
  GET    /channels/{id}/messages     ?before=cursor&limit=50
  POST   /channels/{id}/messages     (REST fallback)
  PATCH  /messages/{id}
  DELETE /messages/{id}
  POST   /messages/{id}/react
  POST   /messages/{id}/attachments
  GET    /channels/{id}/search       ?q=hello

WebSocket:
  WS /ws/channels/{id}?token=...
```

---

## Stretch Goals
- [ ] End-to-end encryption
- [ ] Message threading (Slack-style)
- [ ] Voice/video room signaling (WebRTC)
- [ ] Message scheduling
- [ ] Bots / integrations
- [ ] Push notifications (mobile)
- [ ] Message export
