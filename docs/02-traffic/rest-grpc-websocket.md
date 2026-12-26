# REST, gRPC, WebSocket and SSE communication

[Module index](README.md) · [Handbook](../../README.md)

## Part 1 — Foundations

### Start here: intuition and terminology

- Fetching a product, calling an internal service, receiving chat messages, and displaying a live status feed are different communication patterns.
- **REST:** resource-oriented architectural style, often using HTTP.
- **RPC:** remote procedure call.
- **Protobuf:** typed message schema/encoding.
- **gRPC:** typed RPC framework.
- **WebSocket:** persistent bidirectional communication.
- **SSE:** server-to-client events over HTTP.
- **Broker:** durable async intermediary when configured for persistence.

### What, why and where

- Choose synchronous HTTP APIs for request/response, gRPC for typed RPC and supported streaming, WebSocket for persistent bidirectional real-time messages, SSE for server-to-client event streams, and durable broker for asynchronous work/replay.
- REST is an architectural style, not synonymous with JSON, and gRPC can carry unary or streaming calls.
- None inherently supplies distributed transaction or durable delivery.

---

## Part 2 — Engineering deep dive

### Internal working and architecture

- RESTful HTTP exposes resource-oriented endpoints, methods, status and representations. gRPC typically defines services/messages in protobuf and generated stubs, sends messages over HTTP/2, carries status and deadlines, and supports unary/client-stream/server-stream/bidirectional stream.
- WebSocket begins with an appropriate handshake and maintains a duplex connection; client/gateway should track heartbeat, reconnect and application cursor.
- SSE sends text/event-stream from server to client over HTTP; client can reconnect with Last-Event-ID if server implements replay.
- Keep transport and business-level acknowledgments separate.

```mermaid
flowchart LR
 C[Web or mobile client] -->|HTTP REST| G[API gateway]
 C <-->|WebSocket| W[Realtime gateway]
 C <-->|SSE over HTTP| E[Event endpoint]
 G -->|gRPC with deadline| A[Internal service]
 A -->|committed events| Q[(Durable broker)]
 Q --> W
 Q --> E
```

### Algorithms, design choices and worked example

**REST:** use HTTP status semantics, idempotency key for create, pagination and conditional requests. **gRPC:** define explicit deadline, status mapping, schema evolution (never reuse protobuf field numbers), max message sizes and bounded streaming flow control. For 100 parallel gRPC calls on one channel, HTTP/2 streams multiplex but server limits and TCP can bottleneck; watch stream concurrency. **WebSocket:** maintain user/device→connection mapping, heartbeat shorter than allowed idle period, reauthenticate/token policy, resume via last durable seq. **SSE:** event IDs and replay cursor, heartbeat comments to avoid idle timeouts, disable inappropriate buffering. Fan-out to 10k sockets with 2 updates/s =20k send operations/s; cap per-client buffers, disconnect slow consumers and resume from cursor. Don't use WebSocket as message history.

### Production failures and recovery

| Failure | Response |
|---|---|
| gRPC DEADLINE_EXCEEDED | Outcome may be unknown for mutation; reconcile idempotency, propagate remaining budget and cancel safely. |
| gRPC schema evolution breaks | Reserve removed fields, compatibility checks, deploy compatible clients/servers gradually. |
| WebSocket mass reconnect | Exponential jitter, LB readiness and connection capacity, restore cursor and dedupe. |
| Slow socket consumer | Bound outbound queue, drop ephemeral events or disconnect and durable replay. |
| SSE proxy buffering/timeout | Configure streaming flush/idle and heartbeats, resume from Last-Event-ID. |
| REST 502/504 | Inspect proxy/trace and backend timing; retry only safe operations under deadline. |

### Interview questions and answers

**Q: Why choose gRPC internally?** Typed contracts, multiplexing and streaming; browser/public compatibility and debugging may favor REST.

**Q: SSE vs WebSocket?** SSE primarily server→client events; WebSocket bidirectional interactive transport.

**Q: Why Kafka plus socket?** Broker supplies durable async log and consumer scale; socket live transport.

**Q: Does HTTP/2 multiplexing eliminate all head-of-line blocking?** No, TCP loss can affect multiple streams; app and connection limits remain.

### Related concepts and further reading

[DNS, TLS and HTTP](dns-tls-http.md) · [gRPC core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/) · [Chat HLD](../07-core-systems/whatsapp-chat.md) · [Kafka](../05-messaging/kafka.md)
