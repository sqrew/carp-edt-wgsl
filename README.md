# carp-edt-wgsl

Wave64-optimized separable exact 3D Euclidean Distance Transform (Meijster / Felzenszwalb) WGSL compute shaders for Carp + WebGPU:

- **Exact `160³` Sub-Voxel Solid EDT (`solid-seed`, `solid-x`, `solid-y`, `solid-z`)**: Coalesced sub-voxel zero-crossing interface seeder + 3-pass LDS-packed lower-envelope parabola solver (`@workgroup_size(64)` = 8 lines × 8 helper lanes, zero private array spilling) + static-delta writeback skip + inline `rgba16float` packing.
- **`64³` Coarse Brick Safe-Leap 2-Channel Media EDT (`media-seed`, `media-x`, `media-y`, `media-z-pack`)**: 1-tap buried-interior brick skip + dual-channel `(liquid/schlieren, gas)` exact Euclidean safe-leap distances for empty-space raymarch acceleration.

## Usage

```clojure
(load "../carp-edt-wgsl/edt.carp")

;; Use standalone minimal uniforms, or pass your engine's custom `&wgsl-uniforms-struct`:
(def my-solid-seed-wgsl (EDTShaders.solid-seed &EDTShaders.minimal-uniforms-wgsl))
(def my-solid-x-wgsl    (EDTShaders.solid-x    &EDTShaders.minimal-uniforms-wgsl))
(def my-solid-y-wgsl    (EDTShaders.solid-y    &EDTShaders.minimal-uniforms-wgsl))
(def my-solid-z-wgsl    (EDTShaders.solid-z    &EDTShaders.minimal-uniforms-wgsl))
```
