# Sub Rosa: Custom RosaServer Integration

`rs_integration` adds SRC support to a RosaServer server. It runs inside RosaServer and sends client scripts and assets to players who use SRC.

SRC does not replace RosaServer. You still need a working RosaServer installation.

## What it does

- Opens the SRC TCP server on the same port number as the Sub Rosa server.
- Sends scripts from `<clientRoot>/scripts`.
- Sends selected mode/plugin models, textures, sounds, and other resources; see [Scoped assets](Scoped-assets).
- Sends custom item types, vehicle types, and human models to SRC clients.
- Lets server Lua and client Lua send named events to each other.
- Can reject or remove players who do not use SRC.

The normal `clientRoot` is `subrosacustom`.

## What you need

- [RosaServer](https://github.com/jpxs-intl/RosaServer)
- [RosaServerCore](https://github.com/jpxs-intl/RosaServerCore)
- [`rs_utils`](https://github.com/SubRosaCustom/rs_utils)
- [`rs_integration`](https://github.com/SubRosaCustom/rs_integration)

[Sub Rosa: Custom Core](https://github.com/SubRosaCustom/core) is optional, but you should use it unless you have your own client Lua runtime.

## Start here

Read [Installation](Installation) to add SRC to a server. After the server starts, run `/srcstatus` and join it with an SRC client.

Use the other pages when you need them:

- [Configuration](Configuration)
- [Server commands](Server-commands)
- [Lua API](Lua-API)
- [Troubleshooting](Troubleshooting)

## Network ports

SRC uses the Sub Rosa UDP socket for SRC event packets. It also opens a TCP server on the same port number.

If your server uses port `26903`, allow and forward both of these:

- UDP `26903`
- TCP `26903`

Players on your local network can still connect when the public TCP port is closed. Test with a player outside your network before you announce the server.

See [Versions and compatibility](Versions-and-compatibility) for the checked source revision and deployment limits.
