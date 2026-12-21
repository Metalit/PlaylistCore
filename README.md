# PlaylistCore

## Building

Use QPM2 and Android NDK 30. From the repository root, run the following commands.

```sh
qpm2 restore
qpm2 ndk resolve
qpm2 qmod zip
qpm2 qpkg --no-build playlistcore.qpkg
```

The game ID and version come from bs-cordl. QPM2 stages libraries for direct dependencies.
For the public playlist API, declare `playlistcore`, `songcore`, `beatsaber-hook`,
`paper2_scotland2` and `reflectcpp` directly. Consumers can include
`playlistcore/PlaylistCore.hpp` and `playlistcore/Types/BPList.hpp`.

## Credits

* [Sc2ad](https://github.com/Sc2ad) and [jakibaki](https://github.com/jakibaki) - [beatsaber-hook](https://github.com/sc2ad/beatsaber-hook)
* [raftario](https://github.com/raftario) - [vscode-bsqm](https://github.com/raftario/vscode-bsqm) and [this template](https://github.com/raftario/bmbf-mod-template)
* [rithik-b](https://github.com/rithik-b) - [PlaylistManager](https://github.com/rithik-b/PlaylistManager)