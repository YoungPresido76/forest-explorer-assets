# Forest Explorer — Asset Repository

This repository contains the selected 3D models for the Forest Explorer prototype.

## Upload
Upload the contents of this ZIP to the root of your GitHub repository named `forest-explorer-assets`.

## Connect the game
After creating a **public** repository, open `config.js` in the game repository and replace:
`https://cdn.jsdelivr.net/gh/YOUR_GITHUB_USERNAME/forest-explorer-assets@main/`
with your actual GitHub username in that URL.

Example:
`https://cdn.jsdelivr.net/gh/alex/forest-explorer-assets@main/`

The game reads `manifest.json` from that base URL and loads the GLTF models from it.

## Contents
- `manifest.json`: map catalogue and model index
- `maps/forest/models/`: GLTF files and their referenced binary/texture files
- `LICENSE-KAYKIT.txt`: original KayKit CC0 licence and attribution information

The prototype uses a small subset of the uploaded KayKit Forest Nature Pack. All selected source assets are distributed under CC0 1.0 according to the included licence.
