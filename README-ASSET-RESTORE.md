# Forest Explorer — Forest Asset Restore

This is a small restoration package for the existing `forest-explorer-assets` repository.

## What it restores
- 3 tree models
- 1 bush model
- 1 rock model
- 1 grass model
- Their matching GLTF binary buffers and shared texture

The existing root `manifest.json` already points to these exact paths. Do not replace it for this restoration.

## Install
1. Open `YoungPresido76/forest-explorer-assets` on GitHub.
2. Choose **Add file → Upload files**.
3. Extract this ZIP on a computer, then upload the `maps` folder and `LICENSE-KAYKIT.txt` while preserving the folder structure.
4. Commit to `main`.
5. Refresh Forest Explorer after the asset CDN updates.

Do not upload this package to the game repository and do not enable GitHub Pages on the asset repository. The game loads these files from the asset repository through its existing CDN URL.

## Licence
The included KayKit licence identifies the Forest Nature Pack as CC0 1.0.
