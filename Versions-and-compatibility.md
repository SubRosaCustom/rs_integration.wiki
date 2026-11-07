# Versions and compatibility

These guides were checked on November 7, 2026 against [`rs_integration` release 0.9.9 at `28db978`](https://github.com/SubRosaCustom/rs_integration/tree/28db978) and the [client `v0.9.9`](https://github.com/SubRosaCustom/client/releases/tag/v0.9.9) source. A source revision identifies the implementation checked here; it does not prove which binaries a server or player runs.

## Transport

Release 0.9.9 uses control protocol 10, which adds batched reliable UDP sends and latest-state events. Use matching client and server versions; the handshake rejects mismatches. Deploy and roll back the client and `rs_integration` together. Core supplies the Lua event API, while the native client and integration implement transport.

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
