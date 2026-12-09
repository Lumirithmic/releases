# Lumirithmic releases

Public downloads for Lumirithmic software. The source code lives in private repositories; their CI publishes the
finished builds here so that anyone (clients included) can download and update them without a GitHub account.

## Products

| Product | Tag prefix | Description |
|---|---|---|
| Lumi Viewer | `lumi-viewer-v` | 3D model viewer (GLB / OBJ / FBX) rendering the way the Blender scene is set up |

Browse the [Releases](../../releases) page and pick the release for the product you want, for example
`lumi-viewer-v0.1.1`. Each release carries the installers and archives for every supported platform:

- `<product>-vX.Y.Z-windows-x86_64.msi` - Windows installer (per user, no admin rights)
- `<product>-vX.Y.Z-windows-x86_64.zip` - portable Windows build (also used by in-app updaters)
- Linux and macOS builds are added as those platforms ship.

## Conventions (for publishers)

- One repository for all products. Tags are `<product>-vMAJOR.MINOR.PATCH`; the release title is the product name and version.
- Assets are named `<product>-vX.Y.Z-<os>-<arch>.<ext>` so apps can pick the right file for their platform.
- Apps update themselves by listing this repository's releases, filtering by their tag prefix and picking the highest version.
  No token is needed; the API is public (60 requests per hour per IP is plenty for an update check).
- Publishing happens from each product's release workflow using a token that can write only to this repository
  (secret `RELEASES_TOKEN`). Do not commit binaries to the repository itself; attach them to releases.

## Adding a product

1. Choose a tag prefix (`<product>-v`) and add a row to the table above.
2. In the product's release workflow, publish with `repository: Lumirithmic/releases`, `tag_name: <product>-vX.Y.Z`.
3. Have the product's updater query `https://api.github.com/repos/Lumirithmic/releases/releases` and filter by the prefix.
