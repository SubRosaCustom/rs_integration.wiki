# Versions and compatibility

These guides were checked on October 25, 2026 against [published `rs_integration` source `3053f88`](https://github.com/SubRosaCustom/rs_integration/tree/3053f88a4dcb31625c018ea6e143e3b4ac241ffe). A source revision identifies the implementation checked here; it does not prove which binaries a server or player runs.

## Published transport

Published integration uses control protocol 9. Use matching client and server protocol versions; the handshake rejects mismatches. Deploy and roll back compatible client/integration versions together. Core supplies the Lua event API, while the native client and integration implement transport.

## Local development, absent from the published baseline

Local development adds protocol 10 batching and latest-state events. These are not part of the published revisions checked above. Do not call these APIs on a protocol-9 deployment:

```lua
-- Local protocol-10 core only:
emitServerEventLatest("preview.position", x, y, z)

-- Local protocol-10 integration only:
src.emitClientEventLatest(player, "preview.position", x, y, z)
```

The existing event handlers receive latest-state values. Each peer allows 32 distinct latest-state names per session and an encoded argument block of at most 485 bytes. A newer unsent value replaces the queued value for the same name. There are no receipts, processing results, or retries; the final update can be lost. Keep purchases, permissions, lifecycle actions, and other required actions on ordinary reliable events.

Local changes must ship with matching client/integration support. Recheck limits and signatures against the development revision before deployment; this section is not a release announcement.
