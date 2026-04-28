# ChipOS Releases

Distribution channel for ChipOS Worker binaries (and future REH server bundles).

The `chipos-remote-ssh` VS Code extension queries this repo's GitHub Releases
API on first connect to a remote and downloads the latest worker binary
suitable for the remote platform.

## Layout

Each release ships:
- `chipos-worker-linux-x64.tar.gz` (Linux x64 worker binary, Nuitka onefile)
- (future) `chipos-worker-darwin-arm64.tar.gz`
- (future) `chipos-worker-linux-arm64.tar.gz`

Source code, build pipeline, and docs live in the main `chip-os/coderust`
repo (private). This repo is the public distribution endpoint only.

## Versioning

Tags follow `v<major>.<minor>.<patch>` semver. See each release's notes
for what changed.
