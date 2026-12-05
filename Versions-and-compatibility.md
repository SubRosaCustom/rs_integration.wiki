# Versions and compatibility

These guides were checked on November 16, 2026 against [`rs_integration` at `cbc56f1`](https://github.com/SubRosaCustom/rs_integration/tree/cbc56f1) and the matching client source. A source revision identifies the implementation checked here; it does not prove which binaries a server or player runs.

## Transport

Current source uses control protocol 11, which does not accept older clients; protocol 10 added batched reliable UDP sends and latest-state events. Use matching client and server versions; the handshake rejects mismatches. Deploy and roll back the client and `rs_integration` together. Core supplies the Lua event API, while the native client and integration implement transport.

## v1.1.0

The client and integration still use protocol 11. This release adds optional Discord server policy flags to the existing TCP messages. If the server omits a flag, the v1.1.0 client treats it as `false`. The server also reduces event-name hashing and reliable UDP bookkeeping overhead without changing the UDP frame layout.

## Latest-state events

```lua
-- Core, client to server:
emitServerEventLatest("preview.position", x, y, z)

-- rs_integration, server to client:
src.emitClientEventLatest(player, "preview.position", x, y, z)
```

The existing event handlers receive latest-state values. Each peer allows 32 distinct latest-state names per session and an encoded argument block of at most 485 bytes. A newer unsent value replaces the queued value for the same name. There are no receipts, processing results, or retries; the final update can be lost. Keep purchases, permissions, lifecycle actions, and other required actions on ordinary reliable events.

## Added in 0.9.9

- `config.src.disableClientTiremarks` disables SRC tire marks for connected clients: see [Configuration](Configuration).
- Sync snapshots are limited in size: see [Scoped assets](Scoped-assets).
- Event values that are truncated or malformed are rejected.
