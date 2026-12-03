# graphics-core

Shared low-level, host-agnostic WGPU graphics substrate for offscreen rendering, readback, 2D/camera math, and overlay/preview pipelines.

[![Crates.io](https://img.shields.io/crates/v/graphics-core.svg)](https://crates.io/crates/graphics-core)
[![docs.rs](https://docs.rs/graphics-core/badge.svg)](https://docs.rs/graphics-core)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](https://github.com/techton7/graphics-core/blob/main/LICENSE-MIT)

---

## Modules

`graphics-core` provides minimal, zero-UI-framework GPU and math primitives and re-exports `wgpu` and `glam`:

- `renderer`: Headless and shared `GpuContext` initialization and platform backend selection.
- `targets`: Offscreen color/depth render targets (`OffscreenTarget`, `TargetDimensions`).
- `readback`: GPU-to-CPU color and depth readback staging buffers and row repacking.
- `math`: Host-neutral viewport coordinate mapping and 3D ray unprojection (`ViewportRect`, `Ray3D`, `viewport_to_world_2d`, `world_to_viewport_2d`).
- `camera`: `Camera2D` pan/zoom/rotation camera and external-host `RawCamera`.
- `batch2d`: GPU instance layouts for 2D lines, cubic Beziers, quads, and grids.
- `handles`: Lightweight camera and float buffer handle state.
- `pipelines`: `DynamicGpuBuffer`, `alpha_blit`, `composite_finalize`, `gizmo2d`, and `preview3d` (including K=4 depth-peeling OIT).

## Quick Start

Add `graphics-core` to your `Cargo.toml`:

```toml
[dependencies]
graphics-core = "0.1"
```

```rust
use graphics_core::{Camera2D, ViewportRect, glam::vec2};

fn main() {
    let camera = Camera2D::default();
    let viewport = ViewportRect::new(0.0, 0.0, 800.0, 600.0);

    let world_pt = camera.screen_to_world(vec2(400.0, 300.0), viewport);
    let screen_pt = camera.world_to_screen(world_pt, viewport);

    assert!((screen_pt - vec2(400.0, 300.0)).length() < 1e-3);
}
```

## Dependencies

Strictly minimal runtime dependencies: `wgpu = "30"`, `bytemuck = "1"`, and `glam = "0.29"`.

## Ecosystem

- [`tricore`](https://github.com/techton7/tricore): Higher-level WGPU graphics runtime and 3D scene core built on `graphics-core`.

## License

Dual-licensed under either of:

- Apache License, Version 2.0 ([LICENSE-APACHE](https://github.com/techton7/graphics-core/blob/main/LICENSE-APACHE) or <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT License ([LICENSE-MIT](https://github.com/techton7/graphics-core/blob/main/LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option.
