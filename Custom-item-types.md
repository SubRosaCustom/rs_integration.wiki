# Custom item types

Register custom item types during `SRC_InitItemType`. This makes them available before the first client sync.

## Clone an item type

```lua
local custom_burger

hook.add("SRC_InitItemType", "custom_burger", function()
	custom_burger = itemTypes.clone("Burger", 46, {
		name = "Custom Burger",
		price = 35,
		mass = 0.4,
	})

	src.setItemTypeModel(custom_burger, "custom_burger")
	src.setItemTypeIcon(custom_burger, "texture/custom_burger.png")
end)
```

`itemTypes.clone` accepts an item type index, exact name, or `ItemType` value. The optional target index uses slots `46` through `254`.

If you omit the index, SRC finds an empty custom slot:

```lua
local custom_item = itemTypes.clone("Briefcase", {
	name = "Tool Case",
	price = 100,
})
```

## Spawn an item

Save the `ItemType` returned by `itemTypes.clone` or `itemTypes.new`. After the type has registered and the world is ready, pass that value to RosaServer's `items.create` from your server script.

```lua
local function spawn_custom_burger(position)
	local rotation = RotMatrix(1, 0, 0, 0, 1, 0, 0, 0, 1)
	return items.create(assert(custom_burger), position, rotation)
end
```

Call this function from your spawn logic with a world-space `Vector`. Keep `SRC_InitItemType` for defining the type and its client assets.

## Supported overrides

Common override fields include:

- `name`
- `price`
- `mass`
- `fireRate`
- `magazineAmmo`
- `bulletType`
- `bulletVelocity`
- `bulletSpread`
- `numHands`
- `isGun`
- `canMountTo`

Published source consumes a dense, one-based boolean array for `canMountTo`: entry `i` controls stock parent type index `i - 1`, up to stock index 45. String-keyed maps are ignored. The published metadata currently describes a different mapping contract; follow this implementation-specific form until source and metadata agree.

Create the array explicitly:

```lua
local rifle = assert(itemTypes.getByName("M-16"))
local mounting = {}
for index = 0, 45 do
	mounting[index + 1] = index == rifle.index
end

local magazine = itemTypes.clone("M-16 Magazine", {
	name = "Heavy Rifle Magazine",
	magazineAmmo = 40,
	canMountTo = mounting,
})
```

The array stops at stock slot 45 even if you supply more entries. For hand position overrides, the clone table accepts a plain Lua table such as `leftHandPos = { x = 0, y = -0.03, z = -0.15 }` wherever RosaServer exposes the vector field. You can also assign a `Vector` directly to the returned item type after cloning. A CMO can supply its own hand attachment markers, so check those if the rendered grip differs from the server values.

## Set a CMO model

Put the file under an enabled client plugin owner, for example `shop`; see [Scoped assets](Scoped-assets):

```text
assets/plugins/shop/data/model/custom_burger.cmo
```

Then use its model name. This server item-assignment API differs from client `renderer:loadCMO`, which requires the full logical synced path:

```lua
src.setItemTypeModel(custom_item, "custom_burger")
```

You can limit the immediate send to one player:

```lua
src.setItemTypeModel(custom_item, "custom_burger", player)
```

## Set an icon

```lua
src.setItemTypeIcon(custom_item, "texture/custom_burger.png")
```

Use the logical client asset path after the selected ownership prefix is stripped. For `assets/plugins/shop/texture/custom_burger.png`, pass `texture/custom_burger.png`; see [Scoped assets](Scoped-assets).

## Load an ITM or IT3 definition

These setters apply native server data and send the supplied path to clients. Use a logical manifest path, such as `data/model/custom_item.itm`, rather than a server ownership path:

```lua
src.setItemTypeITM(custom_item, "data/model/custom_item.itm")
src.setItemTypeIT3(custom_item, "data/model/custom_item.it3")
```

Published server lookup tries the supplied path first, then `<clientRoot>/assets/<path>`, then `<clientRoot>/<path>`. It does not translate a scoped owner path into a logical client path. To use the example with scoped assets, keep identical server-readable files at `data/model/custom_item.itm` and `.it3`, and client copies at `<clientRoot>/assets/plugins/shop/data/model/` with an enabled `shop` entry. Avoid a stale working-directory copy shadowing the intended source.

The transmitted path stays unchanged. Passing `assets/plugins/shop/...` may load on the server but does not match the stripped client manifest path. Confirm the logical entry in the manifest before calling a setter.

## Set a model texture

Use a synced PNG path:

```lua
src.setItemTypeTexture(custom_item, "texture/custom_item.png")
```

You can also use a supported built-in texture name, such as `gun_tex`, `grenade`, `soccerball`, `watermelon`, or `tex_2`.

## Set firing sounds

Export each sound as a **mono WAV with signed 16-bit PCM**. A stereo WAV can play in an audio player and still fail in SRC. Pass the logical path seen in the synced manifest, such as `sound/custom_fire.wav` for a file under `assets/modes/my_mode/sound/custom_fire.wav`.

Use one sound:

```lua
src.setItemTypeFireSounds(custom_gun, "sound/custom_fire.wav")
```

Use up to six variations:

```lua
src.setItemTypeFireSounds(custom_gun, {
	"sound/custom_fire_1.wav",
	"sound/custom_fire_2.wav",
	"sound/custom_fire_3.wav",
})
```

SRC picks among the supplied sounds while the item fires.

## Send the current item types again

The setter functions sync their changes. Call this after direct item type changes that did not use a setter:

```lua
custom_item.price = 50
src.syncCustomItemTypes()
```

Pass a player to send the current definitions only to that player:

```lua
src.syncCustomItemTypes(player)
```

`src.syncClientItemTypes` accepts an internal prepared payload. Normal server plugins should use `src.syncCustomItemTypes` instead.

## Assignment lifetime

The optional player argument limits the immediate send. Setters also update shared assignment state; later syncs can deliver it to other players. It is not a temporary per-player override. Clone overrides use native exposed fields and may ignore unsupported writes; verify the resulting values rather than treating the override table as validation.
