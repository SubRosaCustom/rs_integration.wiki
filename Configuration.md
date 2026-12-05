# Configuration

Add SRC settings under `config.src` in the RosaServerCore `config.yml` file.

```yaml
src:
  enabled: true
  clientRoot: subrosacustom
  disallowNonSRCPlayers: false
  autoRefreshEnabled: false
```

You can leave the transfer and event limits at their defaults unless you have measured a problem.

## Main settings

| Setting | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Starts the SRC server runtime. |
| `clientRoot` | `subrosacustom` | Directory that contains `scripts` and `assets`. |
| `disallowNonSRCPlayers` | `false` | Removes players who do not bind an SRC client after the join grace period. |
| `autoRefreshEnabled` | `false` | Watches the client root and refreshes changed files. |
| `autoRefreshDebounceTicks` | `20` | Wait time before a watched change starts a refresh. |
| `disableClientTiremarks` | `false` | When `true`, disables SRC tire marks for connected clients and overrides their local preference. Clearing it restores each client's own preference; it does not force tire marks on. |

## Transfer limits

| Setting | Default |
| --- | ---: |
| `readSize` | `16384` |
| `fileChunkSize` | `65536` |
| `maxReadBytesPerTick` | `262144` |
| `maxSendBytesPerTick` | `1048576` |
| `maxFileChunksPerTick` | `16` |
| `maxQueuedSendFrames` | `64` |

Large values can make a busy server stall. Small values make synchronization take longer. Keep the defaults until you have logs or measurements that show which limit causes the problem.

## Event settings

| Setting | Default |
| --- | ---: |
| `eventRetryBaseTicks` | `20` |
| `eventRetryMaxAttempts` | `5` |
| `maxEventBytes` | `262144` |
| `eventProcessTimeoutTicks` | `180` |
| `eventDebugLogSuccess` | `false` |

`eventDebugLogSuccess` can produce a lot of output. Enable it only while you test event delivery.

## Client content layout

Scripts use paths relative to `<clientRoot>/scripts`. Assets come from selected mode/plugin roots; see [Scoped assets](Scoped-assets). Ownership prefixes are stripped from client-visible paths.

For example:

```text
subrosacustom/scripts/main/init.lua
subrosacustom/scripts/plugins/shop.lua
subrosacustom/assets/plugins/shop/data/model/truck.cmo
subrosacustom/assets/plugins/shop/texture/truck.png
subrosacustom/assets/plugins/shop/sound/truck.wav
```

The client sees these paths:

```text
main/init.lua
plugins/shop.lua
data/model/truck.cmo
texture/truck.png
sound/truck.wav
```

Client loaders use logical script or asset paths without `scripts/` or ownership prefixes. Native server loaders take server filesystem paths. ITM/IT3 integration setters also transmit their supplied path unchanged; follow the two-copy example in [Custom item types](Custom-item-types).

## Browser information and local resource policy

`motd` defaults to an empty string and is truncated to 160 bytes. The client renders it with the base game's single-byte font atlas when an SRC server is hovered.

`motdIcon` defaults to an empty path. It accepts an exact 32×32 PNG smaller than 5 KiB. Relative paths use the server working directory. Invalid or missing files produce no icon. `motdIconData` is derived from the file; configure `motdIcon` instead.

`disallowedPaths` defaults to an empty list. See [Resource pack policy](Resource-pack-policy) for validation and precedence.

The event byte limit counts the complete encoded argument block, including its header and value tags. `maxEventBytes` is clamped to 1024–262144 bytes. Queue acceptance does not confirm delivery or processing; see [Events and binary data](Events-and-binary-data).

## Discord server policy

Both options default to `false`.

- `disableDiscordJoin: true` prevents updated clients from advertising a Discord join button or invite for this server session.
- `hideDiscordDetails: true` hides the server name, mode, map, and player count from Discord presence. Set both flags if you want both restrictions.

These settings are sent during hello, index sync, and refresh. Run a client version that understands the policy.

## Tire mark restriction

Set `config.src.disableClientTiremarks = true` in the server Lua config to disable SRC tire marks for connected clients. The setting is sent in `HELLO_ACK`, `INDEX_RES` and `REFRESH_NOTICE`. Reload the server configuration and use the normal sync refresh flow to apply a change to connected clients. The restriction survives a temporary sync reconnect and is cleared when the server session ends. Updated clients treat an absent field as `false`; older clients ignore the field and cannot enforce it. No protocol version bump is required.
