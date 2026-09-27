# WhatsApp-like Chat — HLD

## Requirements
1-to-1 messaging, groups, real-time delivery, offline users, sent/delivered/read states, presence, typing indicators, media, message history, and multi-device sync.

## Architecture
Clients → Load Balancer → WebSocket Gateway → Chat Service. Redis stores ephemeral connection routing/presence. Chat Service writes Message DB + Outbox. Outbox → Kafka → Delivery Workers → Redis → target WebSocket. Offline recipients use push notification and later sync.

## Why WebSockets?
HTTP polling repeatedly asks whether something changed. WebSockets provide a persistent bidirectional channel so the server can push immediately.

## Connection registry
The system needs to know which WebSocket server holds a user's connection. Example: user A → WS17. For multiple devices, one user can map to multiple WebSocket servers.

Redis is suitable for this ephemeral mapping.

## Message persistence
Messages must be durable before delivery is treated as reliable. Typical fields: message_id, conversation_id, sender_id, sequence_number, type, content/media reference, created_at.

## DB + Kafka
Avoid the dual-write gap where the DB succeeds but Kafka publish fails. Use a transactional outbox: one DB transaction writes the message and an outbox event.

## Ordering
Use conversationId as the Kafka key so events for one conversation go to one partition. Do not attempt global ordering across all conversations.

## Offline delivery
If the recipient has no active connection: persist the message, send push notification, reconnect, then synchronize after the last acknowledged sequence.

## Message ID vs sequence number
Message ID identifies the message. Sequence number orders messages inside a conversation. A client can say it has everything through sequence 102 and request later messages.

## Delivery states
SENT → DELIVERED → READ. A read receipt can acknowledge “read through sequence N”.

## Typing indicators
Typing is transient. Send it as an ephemeral WebSocket event rather than writing every typing event to durable storage.

## Presence
Use heartbeat + Redis TTL. If heartbeats stop, the presence entry expires.

## Groups
Small groups can fan out to members. Very large groups need hybrid or fan-out-on-read strategies to avoid millions of delivery records.

## Media
Do not send multi-GB media through Kafka or the message DB. Upload directly to object storage and put only the object reference in the message.

## Exactly-once
Network failures make true exactly-once delivery difficult. Practical approach: at-least-once processing + message IDs + client deduplication.

## Multi-device sync
Each device maintains a synchronization position and requests events after that position when reconnecting.

## Delete/edit
Use durable tombstone/update events so offline clients learn about deletions and edits.

## Scaling
WebSocket layer scales horizontally. Kafka partitions scale asynchronous processing. Message storage partitions according to conversation workload. Redis handles ephemeral routing/presence. Object storage handles media.

## Failure handling
WS server dies → reconnect + sync. Redis dies → routing/presence degrade; durable messages remain safe. Kafka dies → outbox preserves events. Worker dies → Kafka redelivery + idempotency. User offline → push + later synchronization.

## Interview point
SEND → PERSIST → OUTBOX → KAFKA → DELIVERY → ONLINE WebSocket / OFFLINE Push + Sync.

## Quick revision
**WebSocket = real-time channel. DB = durable history. Redis = ephemeral routing/presence. Kafka = asynchronous delivery. Object storage = media bytes.**