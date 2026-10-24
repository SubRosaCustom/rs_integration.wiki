# Resource pack policy

Protocol 9 sends a complete server policy for local resource replacements. Configure exact game-root-relative paths:

```yaml
src:
  disallowedPaths:
    - data/model/ak47.cmo
    - data/model/gun_tex.png
    - data/beamer2.sbv
```

Use `/` and exact path spelling. Entries are not globs or directory prefixes. Blocking a model does not block its texture; list both when necessary. An empty list permits supported local replacements. Validation rejects traversal, absolute paths, backslashes, colons, control characters, nonportable trailing spaces/dots, sparse lists, and more than 4096 input entries. It removes duplicates and sorts the list.

Reload the server configuration through the normal configuration flow; editing the YAML alone does not update clients. Policy travels in handshake, index, and refresh messages, including an empty snapshot. A matching server asset wins over a local pack, and explicit server assignments retain ownership of their native destination. Blocking a replacement restores the current normal source. Reconnection retains policy; leaving the client session clears it.

This policy controls participating SRC clients. It does not attest to a player's installation or prevent independently modified clients.

See [Versions and compatibility](Versions-and-compatibility) and the [source contract](https://github.com/SubRosaCustom/rs_integration/blob/3053f88/docs/resource_packs.md).
