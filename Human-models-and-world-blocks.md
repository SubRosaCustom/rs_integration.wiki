# Human models and world blocks

## Register a human model

A human model uses one male CMC file and one female CMC file:

```lua
src.registerHumanModel(20, {
	male = "worker_m",
	female = "worker_f",
})
```

Human model indexes use `0` through `29`.

Put the CMC files under a selected asset owner. This example requires an enabled client entry at `scripts/plugins/wardrobe.lua` or `scripts/plugins/wardrobe/init.lua`; see [Scoped assets](Scoped-assets):

```text
assets/plugins/wardrobe/data/model/worker_m.cmc
assets/plugins/wardrobe/data/model/worker_f.cmc
```

The names in Lua do not need the `.cmc` suffix.

## Register a necktie

Custom necktie indexes use `11` through `15`:

```lua
src.registerHumanNecktie(11, {
	male = "bow_tie_m",
	female = "bow_tie_f",
})
```

## Register a necklace

Custom necklace indexes use `3` through `15`:

```lua
src.registerHumanNecklace(3, {
	male = "badge_m",
	female = "badge_f",
})
```

The registration functions return the normalized index. They also update connected SRC clients.

```lua
local model_index = src.registerHumanModel(20, definition)
print(model_index)
```

Use unique indexes when different server plugins register models. Two registrations at the same index replace the same client slot.

## Delete a world block

Delete a block on the server and clients with one call:

```lua
local deleted = src.deleteBlock(block_x, block_y, block_z)

if deleted then
	print("Block deleted")
end
```

The function returns `false` when the block is already empty.

Use integer block coordinates. Convert a world position with the normal `Vector:getBlockPos()` function when you already have a position:

```lua
local block_x, block_y, block_z = position:getBlockPos()
src.deleteBlock(block_x, block_y, block_z)
```

Do not delete blocks from client Lua. The server owns the level state and sends the deletion to SRC clients.

## Reset and joining clients

Integration records active-world deletions and replays them to joining clients. `ResetGame` suspends recording and replay while the map rebuilds; `PostResetGame` starts a new mutation generation. Deletions during that construction interval do not become persistent replay entries. Keep authoritative world changes on the server.
