# EasyTier Desktop release package

This directory contains only the packaged `gpui-fast-windows` crate for use as a
Cargo path patch. The upstream tag is `v0.1.20` (`9eae2548d314a508cc3c7c03edfe90d47c73ec12`).
The device-release fix is `3c0f635` and `3d558a3` (cherry-picked from upstream PR
branch commits `68417c3` and `ff6793f`, adjusting only the tag's upstream-allowlist
budget). The upstream title-bar close fix is already in the tag.

Regenerate from the patched source commit `3d558a3` (Bun 1.4.4, Cargo 1.100.0):

```sh
bun script/prepare-release.ts --tag v0.1.20
cargo package --manifest-path target/release-workspace/Cargo.toml -p gpui-fast-windows --no-verify --allow-dirty
mkdir -p release
tar -xf target/release-workspace/target/package/gpui-fast-windows-0.1.20.crate -C release
rm release/gpui-fast-windows-0.1.20/Cargo.lock
```

Use the default Cargo target directory (`CARGO_TARGET_DIR` unset) for these commands.
The standalone package lock is omitted because the consumer's lockfile resolves
all dependencies. `cargo package` normalizes the manifest to use registry
versions rather than sibling paths. The published archive's SHA-256 is
`74100824cbab93f845b44295743b182280c71001af05dfd16c35f9ad1a68a97b`.
Compared to that archive, only `src/fast/dynamic_textures.rs` and `src/platform.rs`
differ (excluding the omitted standalone lockfile).
