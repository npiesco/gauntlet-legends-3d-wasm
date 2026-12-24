# Gauntlet Legends 3D — WebAssembly (WebGL2) Build

This project builds a real **Bevy 0.20 + `fogscrib`** Rust/WASM bundle using **WebGL2 only** (never `webgpu`, which causes a black screen in browsers/headless Chromium).

## Build & Serve

```bash
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli --version 0.2.130 --locked
cargo clippy --target wasm32-unknown-unknown --all-targets -- -D warnings
cargo build --locked --profile web --target wasm32-unknown-unknown
wasm-bindgen --target web --out-dir platforms/web/pkg target/wasm32-unknown-unknown/web/bevy-gauntlet-legends-3d.wasm
cd platforms/web && python3 -m http.server 8080
```

Then open `http://localhost:8080` in a WebGL2-capable browser.

## Notes
- `[profile.web]` trims the `.wasm` binary size (`opt-level = "z"`, `lto = "thin"`, `codegen-units = 1`, `strip = true`).
- `Cargo.toml` enables `webgl2` and omits `webgpu`.
- `platforms/web/index.html` mounts onto `<canvas id="bevy-canvas">` matching `src/main.rs`.
- `Using exceptions for control flow` thrown by `winit` on startup is expected and safely ignored by the loader.
