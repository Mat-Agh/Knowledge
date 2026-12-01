# Realtime gateways and WebSockets

**Status:** Active
**Last updated:** 2026-12-01

Horizontally scalable WebSocket architecture using single-use authentication tickets and Redis Pub/Sub fan-out.

## Authentication handshake

Never pass long-lived bearer JWTs in WebSocket query parameters (`?token=...`) where they leak into proxy access logs and browser history:
1. Client sends an authenticated HTTP `POST` over TLS to issue a **short-lived, single-use opaque ticket** (TTL e.g. 15–30 s) stored atomically in Redis with user/device bindings.
2. Client opens the WebSocket upgrade carrying only that short-lived ticket.
3. Server atomically consumes/deletes the ticket via Redis (`GETDEL`) during handshake validation before upgrading the socket.

## Multi-instance message fan-out

- Maintain an in-memory map of `userId/deviceId -> active WebSocketSession` per gateway pod.
- When any backend service emits a realtime notification or message event, publish to a sharded/user-scoped Redis Pub/Sub channel (and persist unread state in PostgreSQL/outbox for offline clients).
- Every gateway pod subscribes and pushes frames only to locally connected sessions; missed messages on reconnect are synchronized deterministically via incremental sequence/cursor pull (`>= lastAckSeq`).

## Backpressure & connection hygiene

- Bound inbound frame sizes and per-session outbound send buffers.
- Configure explicit ping/pong heartbeats and idle timeouts to reap half-open mobile sockets promptly.
- Disconnect and reject malformed JSON/binary control frames immediately with standardized WebSocket close codes.

## Navigation

- Up: [Spring Boot Kotlin](README.md)
- Shared: [Security & transport](../../../../shared/security/transport-and-identity.md)
