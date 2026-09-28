# emuhub-releases

Release artifacts and updater manifests for EmuHub, a desktop hub for emulator management, ROM
library, downloads, conversion and save sync.

This repository holds **no source code**. It exists because the app repository is private while
the updater must be readable anonymously: Tauri's updater fetches `latest.json` and the signed
bundles over plain HTTPS with no credentials, and assets on a private repo return 404 to an
anonymous client.

Everything here is published by
[tauri-release-kit](https://github.com/entro314-labs/tauri-release-kit) from a `v*` tag on the app
repository. Tags follow the channel convention the app polls:

| Channel | Tag | Manifest |
|---|---|---|
| stable | `vX.Y.Z` | `releases/latest/download/latest.json` |
| alpha | rolling `latest-alpha` | `releases/download/latest-alpha/latest.json` |
| beta | rolling `latest-beta` | `releases/download/latest-beta/latest.json` |

Bundles are signed with the updater's minisign key; the matching public key is compiled into the
app (`src-tauri/tauri.conf.json` → `plugins.updater.pubkey`). A bundle that does not verify against
it is rejected by the client, so replacing an asset here without re-signing breaks the update
rather than shipping it.

macOS: `brew install --cask entro314-labs/tap/emuhub`.
