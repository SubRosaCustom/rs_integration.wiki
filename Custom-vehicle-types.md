# Custom vehicle types

Custom vehicle slots use indexes `17` through `127`.

## Clone a vehicle type

Start with a stock vehicle when its handling is close to what you need:

```lua
local delivery_car = vehicleTypes.clone("Town Car", 17, {
	name = "Delivery Car",
	price = 2500,
	mass = 1400,
	acceleration = 1.0,
	model = "delivery_car",
	audio = "delivery_car",
})
```

You can omit the index and let SRC choose an empty custom slot:

```lua
local delivery_car = vehicleTypes.clone("Town Car", {
	name = "Delivery Car",
	model = "delivery_car",
})
```

The source can be an index, exact name, or `VehicleType` value.

## Spawn a vehicle

Keep the `VehicleType` returned by `vehicleTypes.clone` or `vehicleTypes.new` and pass it to RosaServer's `vehicles.create` once the world is ready.

```lua
local function spawn_delivery_car(position, color)
	local rotation = RotMatrix(1, 0, 0, 0, 1, 0, 0, 0, 1)
	return vehicles.create(assert(delivery_car), position, rotation, color)
end
```

Supply a world-space `Vector` and a vehicle color index. The example uses the `delivery_car` variable from the clone example above.

## Supported clone overrides

- `index`
- `name`
- `controllableState`
- `usesExternalModel`
- `price`
- `mass`
- `acceleration`
- `model`
- `numSeats`
- `seatPos`
- `audio`
- `wheelRadius`
- `wheelMass`

## Create a full vehicle type

Use `vehicleTypes.new` when you do not want to copy an existing type:

```lua
local seats = {
	{ x = -0.45, y = 0.5, z = 0.2 },
	{ x = 0.45, y = 0.5, z = 0.2 },
}

local vehicle_type = vehicleTypes.new(
	"Delivery Car",
	1,
	true,
	2500,
	1400,
	1.0,
	"delivery_car",
	2,
	seats,
	"delivery_car",
	0.32,
	20,
	17
)
```

`controllableState` uses `0` for no controls, `1` for a car, and `2` for a helicopter.

Each seat position needs `x`, `y`, and `z`. Supply one position for each seat.

## Set the client model

```lua
src.setVehicleTypeModel(vehicle_type, "delivery_car")
```

Use a bare SBV name without a directory or extension. Both creation and `src.setVehicleTypeModel` require the server file `data/<name>.sbv` relative to the server working directory. For `"delivery_car"`, install `data/delivery_car.sbv`. The server discovers independent `data/*.sbv` sources for client synchronization; inspect the manifest and verify the client receives the matching model. Do not move the server-native copy into `assets/data/model`.

Additional custom textures and sounds belong to a selected owner; see [Scoped assets](Scoped-assets).

Limit the immediate model send to one player:

```lua
src.setVehicleTypeModel(vehicle_type, "delivery_car_test", player)
```

## Set engine audio

```lua
src.setVehicleTypeAudio(vehicle_type, "delivery_car")
```

The audio name must match the client-side vehicle audio files sent through `assets`. Export the files as mono WAV with signed 16-bit PCM.

## Send vehicle types again

```lua
vehicle_type.price = 3000
src.syncCustomVehicleTypes()
```

Pass a player to update only one client:

```lua
src.syncCustomVehicleTypes(player)
```

`src.syncClientVehicleTypes` accepts an internal prepared payload. Normal plugins should use `src.syncCustomVehicleTypes`.

## Check the result

After the server starts:

1. Run `/srcstatus`.
2. Join with an SRC client.
3. Check that synchronization reaches `ready`.
4. Spawn the vehicle on the server.
5. Check its model, seats, wheels, mass, handling, and audio.

Test with a fresh reconnect. A vehicle can appear correct on a client that still has old local state.

The optional player argument limits the immediate send. Setters still update shared server assignment state, so later synchronization can send that assignment to other players. It is not an isolated per-player test override.
