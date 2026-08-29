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

Scripts use paths relative to `<clientRoot>/scripts`. Assets use paths relative to `<clientRoot>/assets`.

For example:

```text
subrosacustom/scripts/main/init.lua
subrosacustom/assets/data/model/truck.cmo
subrosacustom/assets/texture/truck.png
subrosacustom/assets/sound/truck.wav
```

The client sees these paths:

```text
main/init.lua
data/model/truck.cmo
texture/truck.png
sound/truck.wav
```

Do not add `scripts/` or `assets/` to a path that an SRC Lua API expects to be relative to one of those directories.
