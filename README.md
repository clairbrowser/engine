# Clair engines

This repository holds the prebuilt engines of [Clair](https://github.com/clairbrowser/clair), a macOS web browser built on ungoogled-chromium. An engine is Clair's patched Chromium, compiled but unsigned. Clair's app builds, quality checks and releases package the app from one, so that none of them compiles Chromium.

**Nothing here is meant for users.** To get Clair, see [clairbrowser/clair's releases](https://github.com/clairbrowser/clair/releases).

## What a release holds

Each engine is a prerelease named `chromium-engine-<key>`. The key is a hash of the engine's inputs, worked out by [`scripts/engine/engine-key.sh`](https://github.com/clairbrowser/clair/blob/main/scripts/engine/engine-key.sh) in `clairbrowser/clair`. A release has three files:

- `Clair-Chromium-Engine-<key>-arm64.zip`: the app bundle, for Apple Silicon.
- `Clair-Chromium-Engine-<key>-arm64.zip.sha256`: its SHA-256.
- `engine.json`: the key, the commit and branch of `clairbrowser/clair` the engine was built from, the ungoogled-chromium and Chromium versions, the toolchain versions, and every input file with its hash.

## Source and licenses

Every engine is built from [clairbrowser/clair](https://github.com/clairbrowser/clair), at the commit its `engine.json` names. That repository holds the source and the build instructions (`docs/building.md`). The tags here point at this repository's own branch, not at an engine's source.

This repository holds the licenses of Clair ([`LICENSE`](LICENSE)), Chromium ([`LICENSE.chromium`](LICENSE.chromium)) and ungoogled-chromium ([`LICENSE.ungoogled_chromium`](LICENSE.ungoogled_chromium)).

## Old engines are deleted

After each engine is published, [`prune.yml`](.github/workflows/prune.yml) deletes old ones with their tags. It keeps the 20 newest, and any older engine that `clairbrowser/clair`'s `main` or one of its open pull requests still needs. A deleted engine can be built again from its branch.

Issues and pull requests belong in [clairbrowser/clair](https://github.com/clairbrowser/clair).
