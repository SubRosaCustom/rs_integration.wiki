# Server commands

The `srcutils` plugin adds commands for server owners and admins.

## Status and inspection

`/srcstatus` shows the runtime state, port, file counts, client counts, loaded level, and persistent client mode.

`/srcclients` lists each connected SRC TCP client. Check `hello` and `bound` when a player cannot finish joining.

`/srcdumpstate` prints queue sizes, pending files, pending events, the sync generation, and watcher state. Use it when `/srcstatus` does not show enough detail.

## Refreshing client content

`/srcrefresh` scans `clientRoot` again and sends the new file index to connected SRC clients.

`/srcwatch` turns automatic file watching on or off for the current server process. Only the server console can run it. `srcwatch` without the slash is also accepted.

The watcher setting changed by `/srcwatch` does not edit `config.yml`. Set `autoRefreshEnabled` in the config if you want it enabled after every restart.

## Client plugins

`/srcenableplugin <plugin>` removes the plugin from `scripts/disabledPlugins.json` and refreshes clients.

`/srcdisableplugin <plugin>` adds the plugin to `scripts/disabledPlugins.json` and refreshes clients.

`/srcreloadplugin <plugin>` requests a reload of one synced client plugin. Asset changes, scope membership changes, effective mode changes, or level changes promote the request to a full replay. Use the plugin file name, not its display name.

The enable and disable commands only accept plugin names that exist under `<clientRoot>/scripts/plugins`.

## Requiring SRC

`/srckicknonsrc` removes connected non-bot players who do not have a bound SRC client.

Set `config.src.disallowNonSRCPlayers` to `true` if the server must always require SRC. The command is useful when you turn that rule on while players are already connected.

## Permissions

Admins and the server console can run most SRC commands. Only the server console can run `/srcwatch`.
