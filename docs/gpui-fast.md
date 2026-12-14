# Native GPUI Fast migration

`gpui-base` and `gpui_tokio` default to `zkit-renderer`. For a native Fast build disable both adapters' default features and enable `gpui-fast` on both. Match their pinned `gpui-fast` and `gpui-fast-platform` versions (0.1.16). Do not mix Zkit and Fast entities or windows. Browser clipboard and IME integration still use Zkit.

Check each adapter configuration separately from the Zkit root:

```sh
cargo +stable check --locked --lib -p gpui-base -p gpui_tokio
cargo +stable check --locked --lib -p gpui-base -p gpui_tokio --no-default-features --features gpui-fast
```

The Zuse migration branch pins the adapters via Cargo. From the Zuse root, build one renderer at a time:

```sh
cargo build --locked --profile ci -p zuse
cargo build --locked --profile ci -p zuse --no-default-features --features zkit-renderer
cargo +nightly check --locked -p zuse-web --target wasm32-unknown-unknown
```

Both native commands write to `target/ci/`; preserve the first binary before comparing. Fast lacks Zkit's local backdrop blur and per-pixel edge fades. Test scrolling and streaming, retained view invalidation, clipboard, undo, and wrapping interactively before rollout.
