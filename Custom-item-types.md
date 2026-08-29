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

## Supported overrides

The override table can set these fields:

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

Use exact item names in `canMountTo`:

```lua
local magazine = itemTypes.clone("M-16 Magazine", {
	name = "Heavy Rifle Magazine",
	magazineAmmo = 40,
	canMountTo = {
		["M-16"] = true,
	},
})
```

## Set a CMO model

Put the file under `<clientRoot>/assets/data/model`:

```text
assets/data/model/custom_burger.cmo
```

Then use its model name:

```lua
src.setItemTypeModel(custom_item, "custom_burger")
```

You can target one player during a test:

```lua
src.setItemTypeModel(custom_item, "custom_burger", player)
```

## Set an icon

```lua
src.setItemTypeIcon(custom_item, "texture/custom_burger.png")
```

The path is relative to `<clientRoot>/assets`.

## Load an ITM or IT3 definition

Use an `.itm` file:

```lua
src.setItemTypeITM(custom_item, "assets/data/model/custom_item.itm")
```

Use an `.it3` file:

```lua
src.setItemTypeIT3(custom_item, "assets/data/model/custom_item.it3")
```

These functions apply the definition on the server and send it to SRC clients. The path resolves against `clientRoot`, so include `assets/` when the file is under that directory.

## Set a model texture

Use a synced PNG path:

```lua
src.setItemTypeTexture(custom_item, "texture/custom_item.png")
```

You can also use a supported built-in texture name, such as `gun_tex`, `grenade`, `soccerball`, `watermelon`, or `tex_2`.

## Set firing sounds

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
