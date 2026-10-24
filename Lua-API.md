# Lua API

`rs_integration` adds the global `src` table to the RosaServer Lua runtime. It also adds functions to `itemTypes` and `vehicleTypes`.

The [Lua metadata](https://github.com/SubRosaCustom/rs_integration/tree/3053f88/.meta/template) describes the published API, with known mismatches called out in these guides (including `canMountTo`). Check [Versions and compatibility](Versions-and-compatibility) before using development-only functions.

Use these pages for full examples:

- [Events and binary data](Events-and-binary-data)
- [Custom item types](Custom-item-types)
- [Custom vehicle types](Custom-vehicle-types)
- [Human models and world blocks](Human-models-and-world-blocks)

## Refresh client files

```lua
src.refreshSyncFiles()
```

This scans scripts and the selected asset owners, then refreshes connected clients. See [Scoped assets](Scoped-assets).

`src.refresh()` only sends the file index that is already in memory. Use `src.refreshSyncFiles()` after files change.

## Send events to client Lua

```lua
src.emitClientEvent(player, "shop.open", shop_id)
```

Pass `nil` as the player to send the event to every connected SRC client.

The event arguments can contain `nil`, booleans, numbers, strings, and values returned by `src.blob(bytes)`.

## Receive events from client Lua

```lua
src.onClientEvent("shop.buy", function(connection, item_type_index)
	local player = src.getClientPlayer(connection)
	if not player then
		return
	end

	-- Check the request on the server before changing game state.
end)
```

The server stays authoritative. Treat every value from a client as untrusted input.

## Check a player's SRC state

```lua
local state = src.getClientState(player)

if state.ready then
	player:sendMessage("SRC synchronization is ready")
end
```

The result includes `connected`, `hello`, `syncState`, `ready`, file counts, the loaded level, the persistent mode, and the TCP port.

## Custom item types

Clone a stock item type into a custom slot:

```lua
local item_type = itemTypes.clone("Burger", {
	name = "Custom Burger",
	price = 25,
	mass = 0.4,
})

src.setItemTypeModel(item_type, "data/model/custom_burger.cmo")
src.setItemTypeIcon(item_type, "texture/custom_burger.png")
```

Custom item slots use indexes `46` through `254`. Other item functions can set `.itm`, `.it3`, texture, icon, and gunshot sound data.

Register custom item types in the `SRC_InitItemType` hook. This includes them in the first sync.

## Custom vehicle types

Use `vehicleTypes.clone` when a new vehicle starts from an existing type. Use `vehicleTypes.new` when you need a full definition.

Custom vehicle slots use indexes `17` through `127`.

```lua
local vehicle_type = vehicleTypes.clone("Town Car", {
	name = "Delivery Car",
	model = "delivery_car",
	mass = 1400,
})

src.setVehicleTypeAudio(vehicle_type, "delivery_car")
```

## Human models and accessories

```lua
src.registerHumanModel(20, {
	male = "worker_m",
	female = "worker_f",
})
```

Human model indexes use `0` through `29`. Custom neckties use `11` through `15`, and custom necklaces use `3` through `15`.

## Delete a world block

```lua
src.deleteBlock(x, y, z)
```

This deletes the block on the server and sends the same change to SRC clients. It returns `false` when the block is already empty.

## Function list

| Function | Use |
| --- | --- |
| `src.refresh()` | Send the current file index again. |
| `src.refreshSyncFiles()` | Scan client files, then send the new index. |
| `src.onClientEvent()` | Receive a named event from client Lua. |
| `src.emitClientEvent()` | Send a named event to client Lua. |
| `src.reloadClientPlugin()` | Reload one synced client plugin. |
| `src.syncClientItemTypes()` | Send a prepared item type payload. Most plugins should not call this. |
| `src.syncClientVehicleTypes()` | Send a prepared vehicle type payload. Most plugins should not call this. |
| `src.syncCustomItemTypes()` | Build and send all current custom item types. |
| `src.setItemTypeModel()` | Set the client CMO model for an item type. |
| `src.setItemTypeIcon()` | Set its inventory icon. |
| `src.setItemTypeITM()` | Load and send an `.itm` definition. |
| `src.setItemTypeIT3()` | Load and send an `.it3` definition. |
| `src.setItemTypeTexture()` | Set its model texture. |
| `src.setItemTypeFireSounds()` | Set one or more firing sounds. |
| `src.syncCustomVehicleTypes()` | Build and send all current custom vehicle types. |
| `src.setVehicleTypeModel()` | Set the client model for a vehicle type. |
| `src.setVehicleTypeAudio()` | Set its engine audio name. |
| `src.registerHumanModel()` | Register a male and female CMC pair. |
| `src.registerHumanNecktie()` | Register a necktie CMC pair. |
| `src.registerHumanNecklace()` | Register a necklace CMC pair. |
| `src.deleteBlock()` | Delete a server block and send the deletion to clients. |
| `src.getClientState()` | Read one player's SRC connection state. |
| `src.getClientPlayer()` | Resolve a player from an SRC connection. |
| `src.listScripts()` | Scan and return script file records. |
| `src.binary()` | Wrap bytes for event transport. |
| `src.blob()` | Alias of `src.binary()`. |
| `itemTypes.clone()` | Clone a stock or custom item type. |
| `vehicleTypes.new()` | Create a vehicle type from a full definition. |
| `vehicleTypes.clone()` | Clone a stock or custom vehicle type. |

Vehicle `model` values are bare SBV names. The example requires a server file at `data/delivery_car.sbv`; see [Custom vehicle types](Custom-vehicle-types) for the client copy and native setup requirements.
