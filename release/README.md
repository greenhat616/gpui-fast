# EasyTier Desktop release package

The upstream tag is `v0.1.19` (`fd15f82cd04839f1fd5e00111dd0cd9c9fe6468a`).
Source commit `b7587e5b4f8a34459f93cda7141c16ac3b0b5df4` reproduces the two
existing EasyTier Desktop patches: the dynamic texture device release and
revoking the drop target before a title-bar closed window is destroyed.

Regenerate from that source commit (Bun 1.4.4, Cargo 1.100.0):

```sh
bun script/prepare-release.ts --tag v0.1.19
cargo +1.100.0 package --manifest-path target/release-workspace/Cargo.toml -p gpui-fast-windows --no-verify --allow-dirty
mkdir -p release
tar -xf target/release-workspace/target/package/gpui-fast-windows-0.1.19.crate -C release
rm release/gpui-fast-windows-0.1.19/Cargo.lock
```

Use the default Cargo target directory (`CARGO_TARGET_DIR` unset) for these commands.
The standalone lock is omitted because the consumer's lockfile resolves all
its dependencies. The normalized package is byte-for-byte identical to the previous
EasyTier Desktop vendored package (commit `104f1230`), except for that omitted lock.
Compared with the published archive (SHA-256
`8051f3079f399692b4cddbcd413f08610a0bd30732e051ce5f9d0de331e3a9a5`), only
`src/events.rs`, `src/window.rs`, `src/fast/dynamic_textures.rs` and
`src/platform.rs` differ (excluding the lock).
