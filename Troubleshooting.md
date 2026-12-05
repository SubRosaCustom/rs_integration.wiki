# Troubleshooting

## `require` cannot find a native library

Check that `librosaserver_src_integration.so` and `libminiz.so` are beside `librosaserver.so`.

The start command must preload both files. Lua must also load them through `require`. The SRC runtime loads `librosaserver_src_integration`. The ZIP module must also be available to the server runtime.

Use the [`rs_utils` installation guide](https://github.com/SubRosaCustom/rs_utils/wiki/Installation) and compare every file name.

## The server says the game version is unsupported

The current `rs_utils` native layout supports Sub Rosa `38e`. Do not force it to load on another version. Wrong native offsets can crash the server or corrupt game state.

Install a matching release or wait until `rs_utils` adds support for that game version.

## The server says SRC is required

Clients without SRC are rejected with a message that includes `subrosacustom.github.io`. Install the current SRC client from that address before joining again.

## `/srcstatus` says `runtimeActive=false`

Check these items:

1. `config.src.enabled` is `true`.
2. The `srcutils` plugin is enabled.
3. `main/src/init.lua` exists in the RosaServerCore tree.
4. The native helper loaded without an error.
5. The configured TCP port is free.

## Scripts or assets are missing

Run `/srcrefresh`, then check `/srcstatus` again.

Scripts must be under `<clientRoot>/scripts`. Assets must be under `<clientRoot>/assets`. Check the spelling and capitalization of `clientRoot`, because Linux paths are case-sensitive.

## A local player can join but an external player cannot

Allow and forward TCP and UDP on the Sub Rosa server port. Many existing Sub Rosa setups only forward UDP.

Test from outside the server's local network. Testing through the public address from inside the same network can fail when the router does not support NAT loopback.

## Synchronization does not finish

Run `/srcclients`. The player should show `hello=yes` and `bound=yes`.

Then run `/srcdumpstate`. Check for pending files, queued send bytes, and pending events that keep increasing.

Do not raise every transfer limit at once. Change one measured limit, restart the test, and compare the result.

## A client plugin does not reload

Use the plugin file name with `/srcreloadplugin`. Do not use `plugin.name` from inside the Lua file.

For a single-file plugin at `plugins/noclip.lua`, use `noclip`. For a directory plugin at `plugins/shop/init.lua`, use `shop`.

## A client script fails without a RosaServer Lua error

Check the SRC client's Lua errors and fix the first error in the synced script. A mode that starts with `local mode = ...` should use `mode:addHook(...)`. A plugin that starts with `local plugin = ...` should use `plugin:addHook(...)`. An error while loading the file can stop later hooks from registering.

## The editor cannot find an SRC API

Check which Lua runtime owns the API. For server-side functions such as `src.setItemTypeModel`, include this repo's `.meta/template` in the server workspace's Lua language server library and check `.meta/template/globals.lua`. Client APIs such as `renderer` use the SRC Core metadata in your client-script workspace. Use metadata from the same revision as the code you're running.

## Files exist but never enter the manifest

Check [Scoped assets](Scoped-assets). Loose `assets/data/model`, `assets/texture`, and `assets/sound` directories are not general scan roots. Confirm the owning client plugin exists and is enabled, or that its mode is selected. A logical-path collision or invalid client configuration rejects the replacement snapshot; inspect the first discovery error before changing transfer limits.

## Local development peers fail to join published servers

Check [Versions and compatibility](Versions-and-compatibility). Client and integration must use the same protocol (currently 11); update them together.
