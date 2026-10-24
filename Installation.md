# Installation

## Requirements

These repositories and their wikis are private at the checked baseline. Sign in with an account that has repository access to view source, wiki pages, or release downloads. A signed-out browser can show 404 even when the link is correct.


- A working Linux Sub Rosa dedicated server.
- RosaServer and RosaServerCore.
- The latest [`rs_utils` release](https://github.com/SubRosaCustom/rs_utils/releases/latest).
- The current [`rs_integration` source](https://github.com/SubRosaCustom/rs_integration).

## Install `rs_utils`

Follow the [`rs_utils` installation guide](https://github.com/SubRosaCustom/rs_utils/wiki/Installation).

Your server directory must contain these files:

```text
libluajit.so
libminiz.so
librosaserver.so
librosaserver_src_integration.so
subrosadedicated.x64
```

Your start script must preload the four shared libraries:

```bash
LD_PRELOAD="$(pwd)/libluajit.so $(pwd)/libminiz.so $(pwd)/librosaserver_src_integration.so $(pwd)/librosaserver.so" ./subrosadedicated.x64
```

## Install `rs_integration`

1. Download or clone [`rs_integration`](https://github.com/SubRosaCustom/rs_integration).
2. Copy its `main/src` directory into your RosaServerCore `main` directory.
3. Copy `plugins/srcutils.lua` into your RosaServerCore `plugins` directory.
4. Enable `srcutils` through the normal RosaServerCore plugin settings.

The result should contain these paths:

```text
main/src/init.lua
main/src/network.lua
main/src/config.lua
plugins/srcutils.lua
```

`srcutils.lua` loads `main/src/init.lua`. You do not need to add another `require` call for `rs_integration`.

## Add client content

Create the client content directories under your configured `clientRoot`. The default root is `subrosacustom`.

```text
subrosacustom/
├── scripts/
└── assets/
```

Put client Lua and its config files under `scripts`. Place custom client resources under their selected mode or client plugin owner; follow [Scoped assets](Scoped-assets) before adding files. Loose files directly under `assets/` do not enter the general asset scan.

To use [Sub Rosa: Custom Core](https://github.com/SubRosaCustom/core), copy the contents of the `core` repository into `subrosacustom/scripts`.

## Open the ports

Allow TCP and UDP on the Sub Rosa server port. Forward both protocols if the server is behind a router.

## Check the installation

1. Start the server.
2. Check the terminal for Lua or shared library errors.
3. Run `/srcstatus`.
4. Check that `runtimeActive=true` and the port is correct.
5. Check that the script and asset counts are not zero when you added files.
6. Join with an SRC client.
7. Run `/srcclients` and check that the player has `hello=yes` and `bound=yes`.
8. Reconnect once.

If only local players can connect, check the TCP port first. Sub Rosa servers often already have the UDP port open while the matching TCP port is still closed.
