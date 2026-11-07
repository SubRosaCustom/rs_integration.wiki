# Scoped assets

Client scripts stay under `<clientRoot>/scripts`. Client assets belong to the active mode or an enabled client plugin:

```text
subrosacustom/
  scripts/
    main/init.lua
    plugins/shop.lua
    modes/race/init.lua
    config.yml
  assets/
    plugins/shop/
      data/model/crate.cmo
      texture/crate.png
      sound/alert.wav
    modes/race/
      data/model/finish.cmo
```

For example, `assets/plugins/shop/data/model/crate.cmo` becomes the logical client path `data/model/crate.cmo`. Pass that logical path to client loaders. Do not include `assets/plugins/shop/` in client API calls.

## Selection and migration

A plugin exists at `scripts/plugins/<name>.lua` or `scripts/plugins/<name>/init.lua`. Client plugins are enabled by default, minus `scripts/disabledPlugins.json`. Server-side plugin settings do not select client assets. Owner names use ASCII letters, digits, `_`, and `-`.

The server persistent mode selects the mode assets. When it is empty, integration resolves `defaultGameMode` from the captured client `config.yml` and sends that effective mode to core. A `.lua` mode suffix is removed for asset ownership selection.

Move loose assets into their owning mode/plugin directory before updating. The scanner has no general fallback to loose `assets/data`, `assets/texture`, or `assets/sound` trees. Missing selected roots contribute no files. Independent server `data/*.sbv` files and the selected map's `data/<level>/` sources have separate discovery paths; keep required native server files in place.

## Snapshot limits

Snapshot construction accepts at most 4,096 files and 256 MiB of source data across all bundles. Individual scripts are limited to 2 MiB, assets to 128 MiB, and logical paths to 1,024 bytes. These limits include files read during deduplication. A limit violation rejects the candidate and keeps the previous published snapshot; reduce the selected content before retrying.

## Collisions and refresh

Identical content at the same logical path is deduplicated. Different content at the same path, differently cased aliases, invalid configuration, and scan failures reject the replacement snapshot. Owner symlinks must stay within their roots. The previous complete snapshot remains available when discovery rejects an update.

`/srcenableplugin` and `/srcdisableplugin` refresh immediately. Scope membership is checked every 60 server ticks even when content watching is disabled. Content watching also observes create/delete/rename changes and rebuilds directory watches. Use `/srcrefresh` for an explicit scan.

A targeted plugin reload becomes a full replay when asset contents, scope membership, effective mode, or level change. Test mode switches and plugin disable/re-enable with a fresh client and during synchronization.

See the [source contract](https://github.com/SubRosaCustom/rs_integration/blob/28db978/docs/scoped_assets.md) and [Versions and compatibility](Versions-and-compatibility).
