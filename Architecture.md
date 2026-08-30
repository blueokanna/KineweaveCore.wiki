# Architecture

```
src/
  lib.rs          crate root: no_std, Interpolator API, re-exports
  error.rs        Error enum (alloc-friendly, no std)
  params.rs       Params + ThreadMode + validation
  math.rs         no_std float primitives (floor/round/ceil/sqrt)
  frame.rs        Plane / Frame / PixelFormat + u8<->f32 + RGB24
  edges.rs        Sobel EdgeMap (normalized [0,1])
  pyramid.rs      Gaussian pyramid (3-tap separable) + exact expand
  parallel.rs     par_map_rows: scoped-thread row map (std) / sequential (no_std)
  scratch.rs      reusable buffers owned by Interpolator
  motion/
    mod.rs        estimate(): coarse-to-fine driver
    lattice.rs    MotionLattice (public), bilinear sampling, resize,
                  Jacobian determinant + fold_count (the jelly meter)
    matching.rs   prior-anchored block search + optional parabola subpixel
    inject.rs     Injective Lattice Repair (topology guarantee)
  tar.rs          Temporal Aperture Recovery (standalone midpoint)
  warp.rs         dense flow maps, forward coverage, 3x3 median
  synth.rs        occlusion-aware synthesis
```

## Data flow

```
A, B (Frame: f32 planes, luma first)
  └─ luma Gaussian pyramid
       └─ per level: prior-anchored block matching (± subpixel)
            └─ Injective Lattice Repair (fold projection x seams x SAD)
       └─ motion lattice resampled 2x downward
  (same for B->A)
  └─ dense per-pixel flow maps (bilinear lattice sampling)
  └─ forward coverage maps at time t
  └─ per plane: dual-direction bilinear pull, confidence-weighted blend
  └─ onion-peel hole fill
  └─ optional 3x3 median
```

## Design rules

- **no_std by default**; `std` is an optional feature that only enables
  scoped-thread parallelism (`parallel.rs`) and `std::error::Error`.
  Zero third-party runtime dependencies.
- **Zero `unsafe`** (`#![deny(unsafe_code)]`), all public items documented
  (`#![deny(missing_docs)]`).
- **Frames are planar f32 in [0,1]**; u8 conversion at the boundary.
- **Motion on luma only**; the same lattice drives chroma at its scale.
- **Parallelism is an implementation detail**: `par_map_rows` maps rows,
  closures capture only `&` data and return owned rows.
- **Reusable scratch** (`Scratch`) avoids re-allocation across pairs.

## The two contributions

- `motion/inject.rs` — ILR: `cell_det` (the *time-swept* Jacobian minimum
  over `s ∈ [-1,1]`), `admissible_step` (line-searched injectivity
  projection), `repair` (the Jacobi passes). Public meters:
  `MotionLattice::fold_count` (endpoint) and `time_fold_count` (whole warp
  family), plus `warp_det_at` for continuous checks — the anti-tearing story
  is measured at every intermediate time, not just the endpoints.
- `tar.rs` — TAR: pyramid of the mean/half-difference, per-band local
  energies, gain `g = √(1 + E_D/(4E_F))`, exact reconstruction. Exposed as
  the standalone `Interpolator::recover_midpoint` (measured: the synthesis's
  bilinear pull already covers subpixel, so TAR is deliberately not wired in —
  see wiki/Validation.md).
