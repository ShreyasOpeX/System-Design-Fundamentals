# WhatsApp-like Chat — HLD

[Module index](README.md) · [Handbook](../../README.md)

## Start here — problem, contracts, data and scale

### 1. Requirements and boundaries

- Send direct/group messages, acknowledge durable acceptance, push to connected devices, sync offline devices, and support delivery/read state.
- Per-conversation ordering matters more than global ordering. Presence and typing can be ephemeral; durable messages cannot.
- Security and end-to-end encryption are distinct from transport encryption and require explicit design.

### 2. API and protocol contracts (illustrative)

| Interface | Input | Result |
|---|---|---|
| POST /conversations | participants, optional group metadata | conversationId |
| WebSocket send | conversationId, clientMessageId, payload/ciphertext | accepted messageId and sequence after durable commit |
| WebSocket message | conversationId, messageId, sequence, payload/ciphertext | device ACK when received under delivery policy |
| GET /conversations/{id}/messages?afterSeq=42 | cursor, limit, authorized member | ordered history and next cursor |
| WebSocket receipt | conversationId, delivered/read sequence | idempotent cursor update |

### 3. Logical data model

- Conversation(conversation_id PK, type, metadata, created_at).
- Membership(conversation_id, user_id, role, joined_at); unique conversation/user.
- Message(conversation_id, sequence, message_id, sender_id, client_message_id, payload_or_ciphertext, created_at); unique conversation/sequence and stable sender/client retry identity.
- DeviceCursor(conversation_id, device_id, delivered_seq, read_seq); connection registry holds temporary gateway/device mapping and lease.

### 4. Capacity example

- 10M DAU × 20 messages/day = 200M/day, ~2,315 messages/s average, ~11,574/s at 5× peak.
- At 1 KB/message logical payload, ~200 GB/day; ~6 TB per 30 days before replication, indexes, receipts and media.
- Group fan-out multiplies push operations by recipient/device count; share durable message history and use per-device cursors. Media bytes belong separately in object storage.

---

## Original design and detailed working

The earlier architecture and design notes follow. Read the core flow before moving to the production engineering appendix.

## Architecture Diagram

```text
Sender
  │
  ▼
Load Balancer
  │
  ▼
┌────────┬────────┬────────┐
│  WS1   │  WS2   │  WS3   │
└───┬────┴───┬────┴───┬────┘
    │        │        │
    └────────┼────────┘
             ▼
       Chat Service
        │       │
        │       ├──────────────► Redis Connection Registry
        │
        ├──────────────► Database
        │                  │
        │                  ▼
        │                Outbox
        │                  │
        │                  ▼
        │                 Kafka
        │                  │
        │                  ▼
        │            Delivery Workers
        │                  │
        │                  ▼
        │                 Redis
        │                  │
        │                  ▼
        │             WebSocket
        │                  │
        │                  ▼
        │              Recipient
        │
        └──────────────► File Service
                              │
                              ▼
                         Signed URL
                              │
                              ▼
                        Object Storage
```


## Requirements
1-to-1 messaging, groups, real-time delivery, offline users, sent/delivered/read states, presence, typing indicators, media, message history, and multi-device sync.

## Architecture
- Clients → Load Balancer → WebSocket Gateway → Chat Service.
- Redis stores ephemeral connection routing/presence.
- Chat Service writes Message DB + Outbox.
- Outbox → Kafka → Delivery Workers → Redis → target WebSocket.
- Offline recipients use push notification and later sync.

## Why WebSockets?
- HTTP polling repeatedly asks whether something changed.
- WebSockets provide a persistent bidirectional channel so the server can push immediately.

## Connection registry
The system needs to know which WebSocket server holds a user's connection. Example: user A → WS17. For multiple devices, one user can map to multiple WebSocket servers.

Redis is suitable for this ephemeral mapping.

## Message persistence
- Messages must be durable before delivery is treated as reliable.
- Typical fields: message_id, conversation_id, sender_id, sequence_number, type, content/media reference, created_at.

## DB + Kafka
- Avoid the dual-write gap where the DB succeeds but Kafka publish fails.
- Use a transactional outbox: one DB transaction writes the message and an outbox event.

## Ordering
- Use conversationId as the Kafka key so events for one conversation go to one partition.
- Do not attempt global ordering across all conversations.

## Offline delivery
If the recipient has no active connection: persist the message, send push notification, reconnect, then synchronize after the last acknowledged sequence.

## Message ID vs sequence number
- Message ID identifies the message.
- Sequence number orders messages inside a conversation.
- A client can say it has everything through sequence 102 and request later messages.

## Delivery states
SENT → DELIVERED → READ. A read receipt can acknowledge “read through sequence N”.

## Typing indicators
Typing is transient. Send it as an ephemeral WebSocket event rather than writing every typing event to durable storage.

## Presence
Use heartbeat + Redis TTL. If heartbeats stop, the presence entry expires.

## Groups
- Small groups can fan out to members.
- Very large groups need hybrid or fan-out-on-read strategies to avoid millions of delivery records.

## Media
- Do not send multi-GB media through Kafka or the message DB.
- Upload directly to object storage and put only the object reference in the message.

## Exactly-once
- Network failures make true exactly-once delivery difficult.
- Practical approach: at-least-once processing + message IDs + client deduplication.

## Multi-device sync
Each device maintains a synchronization position and requests events after that position when reconnecting.

## Delete/edit
Use durable tombstone/update events so offline clients learn about deletions and edits.

## Scaling
- WebSocket layer scales horizontally.
- Kafka partitions scale asynchronous processing.
- Message storage partitions according to conversation workload.
- Redis handles ephemeral routing/presence.
- Object storage handles media.

## Failure handling
- WS server dies → reconnect + sync.
- Redis dies → routing/presence degrade; durable messages remain safe.
- Kafka dies → outbox preserves events.
- Worker dies → Kafka redelivery + idempotency.
- User offline → push + later synchronization.

## Interview point
SEND → PERSIST → OUTBOX → KAFKA → DELIVERY → ONLINE WebSocket / OFFLINE Push + Sync.

## Quick revision
**WebSocket = real-time channel. DB = durable history. Redis = ephemeral routing/presence. Kafka = asynchronous delivery. Object storage = media bytes.**

## End-to-end message flow

When Alice sends a message to Bob, the critical path should be understood as:

1. Alice sends the message over her WebSocket.
2. Chat Service authenticates Alice and validates conversation membership.
3. The message is assigned a durable message ID and conversation sequence.
4. Message state and an outbox event are committed.
5. The outbox publisher sends MESSAGE_CREATED to Kafka.
6. Delivery workers locate Bob's active device connections through Redis.
7. Online devices receive the message over WebSocket.
8. Offline devices receive a push notification and later synchronize from durable history.

The important separation is:

**Persistence makes the message safe. WebSocket makes delivery fast. Kafka decouples delivery work.**

## Why Redis is not message history

Redis is useful for connection routing and presence because those values are temporary.

Message history must survive Redis loss, so it belongs in durable storage.

If Redis disappears, the system should be able to rebuild connection mappings as users reconnect.

## Sequence numbers

A message ID answers “which message is this?”

A conversation sequence answers “where does this message belong in the conversation order?”

This allows clients to synchronize:

> I have conversation 123 through sequence 900. Send everything after 900.

That is much more reliable than assuming a client received every WebSocket packet.

## Large groups and fan-out

For a small group, writing a delivery record for every member may be acceptable.

For a group with millions of members, fan-out-on-write could create millions of writes for one message.

A hybrid strategy can persist the message once and let members pull/synchronize it when they read the group.

## Multi-device delivery

- A user may have a phone, laptop, and tablet connected simultaneously.
- Delivery should therefore target all authorized active devices or maintain a per-device synchronization position.

A device that was offline can recover by syncing durable messages rather than relying on missed WebSocket events.

## End-to-end encryption

- In an end-to-end encrypted design, clients encrypt message content before sending it to the server.
- The server primarily transports ciphertext.

This improves privacy but complicates:
- server-side search
- moderation
- previews
- backups
- multi-device key management

Encryption is therefore an architectural constraint, not simply a boolean feature.

## Failure reasoning

If a WebSocket server crashes, the client reconnects and synchronizes missed messages.

If Kafka is unavailable, the outbox preserves the event until publication succeeds.

- If a delivery worker crashes after sending a message, Kafka may redeliver it.
- Message IDs allow the consumer/device to deduplicate.

## Interview takeaway

> The durable message path and the real-time connection path are separate. WebSockets are not the source of truth.

---

## Part 2 — Advanced production engineering appendix: Chat delivery, ordering and reconnect operations

### What, why and where

- Chat system supports real-time online push with durable message history and offline recovery.
- Design distinguishes acceptance by server, delivery to device and read receipt.
- WebSocket is transport, not durable queue or database.
- Strong ordering across all chats is unnecessary; per-conversation ordering and duplicate suppression matter.

### Internal working and architecture

- Client keeps authenticated socket to gateway; connection registry maps user/device to gateway and epoch/TTL.
- Send message with client-generated stable ID; message service allocates conversation sequence and persists durable record + event/outbox before confirming accepted.
- Event consumers route to online device(s); offline users fetch history by cursor on reconnect.
- Message ACKs and read positions persisted where required.
- End-to-end encryption, if implemented, requires device key management and authenticated ciphertext; server delivery metadata remains separate.

```mermaid
sequenceDiagram
 participant S as Sender device
 participant G as Socket gateway
 participant M as Message service
 participant D as Message DB
 participant R as Recipient gateway
 participant U as Recipient device
 S->>G: Send client message ID
 G->>M: Persist request
 M->>D: Store ordered message + outbox
 D-->>M: Commit
 M-->>S: Accepted with sequence
 M-->>R: Durable event via routing pipeline
 R-->>U: Push if connected
 U-->>R: Delivery ACK
```

### Algorithms, design choices and worked example

- Order per conversation using partition/authoritative sequence service or DB counter with atomic append; assign sequence only under defined invariant, gaps may occur and should be recoverable.
- Dedupe unique(conversation, sender/device, client_message_id); compare payload if reused.
- Fan-out-on-write for small groups (per recipient pointers/receipts), fan-out-on-read for very large groups with shared message log and member cursors; choose hybrid based on group size.
- Example 10k msgs/s × 1 KiB ≈10 MiB/s payload before replication/metadata; group broadcast to 100 recipients amplifies delivery operations up to 100×.
- Presence and typing ephemeral TTL signals; don't require durable delivery of typing.
- Reconnect with exponential jitter, cursor(last delivered seq) and bounded page size, merge duplicates.

### Production failures and recovery

| Failure | Response |
|---|---|
| Gateway crash | Client reconnects via LB, registry lease expires/epoch updated; resume from durable cursor. |
| Message event duplicated | Dedupe by message ID/device sequence, idempotent receipts. |
| Event out of order | Buffer bounded gaps or fetch history by sequence; don't assume socket arrival globally ordered. |
| Recipient offline | Persist history and sync later; push notification hints, not message source of truth. |
| Redis presence down | Degrade presence/typing, avoid losing accepted message, fallback durable inbox sync. |
| Large group fan-out overwhelm | Shared log/cursor, async bounded batching, rate limits and partition-aware consumers. |

### Interview questions and answers

**Q: Why WebSocket plus Kafka?** Socket handles live duplex transport; durable event log decouples routing/workers and replay.

**Q: ACK lost?** Client retries same message ID; stored result prevents duplicate logical message.

**Q: Can Redis be sole chat history?** Not as disposable cache; use durable source appropriate for retention and recovery.

**Q: How handle multi-device?** Track device-specific delivery/read or user-level semantics explicitly; sync durable history.

### Related concepts and further reading

[Kafka](../05-messaging/kafka.md) · [Redis](../04-performance/redis.md) · [Idempotency](../06-reliability/idempotency.md)
