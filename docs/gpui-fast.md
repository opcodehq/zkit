# Native GPUI Fast migration

The `gpui-fast` feature on `gpui-base` and `gpui_tokio` is an experimental native build path. It does not replace Zkit's default renderer. Use both adapters with the same Fast version and disable their default features. Do not mix Zkit GPUI and Fast entities or windows. Keep the existing browser build on Zkit: its asynchronous clipboard and IME integration have not been ported.

Check both paths from the Zkit root (tested on Linux with Rust 1.98):

```sh
cargo +stable check --locked --lib -p gpui-base -p gpui_tokio
cargo +stable check --locked --lib -p gpui-base -p gpui_tokio --no-default-features --features gpui-fast
```

With this branch at `vendor/zkit`, run `python3 scripts/gpui-fast.py build` from the Zuse root. The script declares Fast features on the UI and viewport only in a temporary workspace and uses these dependencies (with absolute paths):

```toml
gpui = { package = "gpui-fast", version = "=0.1.16" }
gpui_platform = { package = "gpui-fast-platform", version = "=0.1.16", features = ["wayland", "x11", "font-kit", "runtime_shaders"] }
gpui_tokio = { path = "vendor/zkit/crates/gpui_tokio", default-features = false, features = ["gpui-fast"] }
gpui-base = { path = "vendor/zkit/crates/component-base", default-features = false, features = ["gpui-fast"] }
zkit-dither = { path = "vendor/zkit/crates/dither" }
```

The binary is under `target/gpui-fast/ci/`. This is a compatibility build, not a release configuration. Fast approximates the list tail reservation and several drawing effects. It lacks local backdrop blur, and encoded images release their cache entries without explicit GPU atlas eviction. Verify cut, copy, undo and text wrapping interactively before enabling Fast. Test retained view invalidation during scrolling and streaming before measuring performance.
