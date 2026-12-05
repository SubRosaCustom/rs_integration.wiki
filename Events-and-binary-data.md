# Events and binary data

SRC events send small values between server Lua and client Lua. The server must check every client request.

## Supported values

Events support these values:

- `nil`
- booleans
- numbers
- strings
- binary values made with `src.blob()` or `blob()`

Events do not encode Lua tables or game userdata. Send separate values, JSON, or your own binary format.

## Receive a client event

The callback receives `connection` first. Your payload starts at argument two, including when you send a single value. If your callback starts with your first payload field, the values will appear shifted. Resolve the sender with `src.getClientPlayer(connection)` and validate each payload value on the server.

Register the handler once while the server plugin loads:

```lua
src.onClientEvent("garage.request", function(connection, vehicle_index)
	local player = src.getClientPlayer(connection)
	if not player then
		return
	end

	if type(vehicle_index) ~= "number" then
		return
	end

	local vehicle = vehicles[vehicle_index]
	if not vehicle or not vehicle.isActive then
		return
	end

	src.emitClientEvent(player, "garage.result", true, vehicle.index)
end)
```

`src.onClientEvent(name, function)` returns `false` when another event name has the same event hash. Treat this as a startup error.

```lua
assert(src.onClientEvent("garage.request", handle_garage_request))
```

## Send to one player

```lua
src.emitClientEvent(player, "notice.show", "Welcome to the server")
```

The function returns `true` when the event entered that player's queue. It returns `false` when the required connection/binding is unavailable, the encoded event exceeds the limit, transport budgets are full, or event IDs are exhausted. Queue admission requires an open connection with hello and player binding; it is not simply a `syncState == "ready"` test.

## Send to every SRC player

Pass `nil` as the player:

```lua
local sent_count = src.emitClientEvent(nil, "round.timer", round_timer)
print(string.format("Timer sent to %d SRC clients", sent_count))
```

The broadcast form returns the number of client queues that accepted the event.

## Client side pair

The matching SRCC code is:

```lua
onServerEvent("notice.show", function(message)
	print(message)
end)

emitServerEvent("garage.request", vehicle.index)
```

Use the exact same event name on both sides. Event names are case-sensitive.

## Binary data

Wrap raw bytes before you send them:

```lua
local payload = string.pack(">I2I2", score_a, score_b)
src.emitClientEvent(player, "score.binary", src.blob(payload))
```

Read the blob on the client:

```lua
onServerEvent("score.binary", function(data)
	local score_a = data:readUShort(1)
	local score_b = data:readUShort(3)
	print(score_a, score_b)
end)
```

Blob offsets start at one. Check `data:size()` before you read a value.

## JSON data

JSON is simpler for small named records:

```lua
local encoded = json.encode({
	name = player.name,
	team = player.team,
})

src.emitClientEvent(player, "player.summary", encoded)
```

On the client:

```lua
onServerEvent("player.summary", function(encoded)
	local summary = json.decode(encoded)
	print(summary.name, summary.team)
end)
```

Do not use events for models, textures, sounds, or large scripts. Put those files under `clientRoot` and use the normal sync system.

## Check the client state

```lua
local state = src.getClientState(player)

print(state.connected)
print(state.hello)
print(state.syncState)
print(state.ready)
```

`connected` means that an SRC TCP connection exists. `ready` means synchronization completed for the current generation.

## List synced scripts

```lua
for _, record in ipairs(src.listScripts()) do
	print(record.path, record.size, record.sha256)
end
```

Each record has `path`, `size`, `sha256`, `mtime`, `source_path`, and `kind`.

## Refresh and reload

Use a full scan after files change:

```lua
src.refreshSyncFiles()
```

Use the current in-memory index when you only need to resend it:

```lua
src.refresh()
```

Reload one client plugin by its file name:

```lua
src.reloadClientPlugin("shop")
```

## Delivery guarantees

Ordinary events use reliable fragmented UDP, with unordered delivery. A `true` return or broadcast count means queue acceptance, not remote receipt or successful handler execution. The default encoded argument limit is 256 KiB, including the argument header and value tags; the server can lower it.

Disconnect discards pending transfers without replay into a new session. If a connection drops after an action executes, the sender may not know whether it ran. Validate requests and give application operations identifiers when retrying them could duplicate a purchase or other action. Handler processing results are transport diagnostics, not an application transaction response.

Refresh pauses and preserves transport state; a new session resets it. See [Versions and compatibility](Versions-and-compatibility) for the latest-state lane.
