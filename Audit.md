# Code audit

Audited commit: `d34534c` + the performance work on top. Method: read every
source file, re-derive the two theorems, re-run the whole validation (22
tests, clippy `-D warnings`, fmt, doc, thumbv7em no_std cross-compile), and
measure the hot paths with the bench example. Nothing here is assumed.

## Contract (holds)

- `#![cfg_attr(not(feature = "std"), no_std)]`, `#![deny(unsafe_code)]`,
  `#![deny(missing_docs)]` — zero `unsafe`, zero runtime deps in the library.
  `std` only adds scoped threads + `std::error::Error`.
- The f32 math primitives (`math.rs`) replace the missing no_std
  `sqrt/round/floor/ceil/powf` with bit-seeded Newton iteration; all
  arithmetic stays IEEE f32.

## Hot paths (measured, 1280x720, t=0.5, 16-thread x86-64)

| stage | share of `interpolate` | why it is hot |
|---|---|---|
| motion estimation (pyramid + matching) | ~60% | every block x every candidate x an 8x8 SAD |
| Injective Lattice Repair | ~25% | 16 Jacobi rounds x 4 pyramid levels, branch-heavy |
| synthesis (bilinear pull + blend) | ~15% | per-pixel, two warps + coverage |

Baseline `interpolate` (release, portable) = 353 ms at 720p. With
`-C target-cpu=native` (auto-vectorized SAD/blur/pull) = 297 ms, and with fat
LTO on top = **230 ms** — 35% faster at 720p (45% at 360p). Threads (`std`,
row-parallel) give another ~2x. The remaining cost is algorithmic, not
scalar: the repair's data-dependent branches and the small 8x8 SAD blocks do
not vectorize further without a rewrite.

## GPU: what is real here

- **ffmpeg encode is GPU-accelerated.** The CLI's `--hw auto` (default)
  picks the first hardware encoder that **validates with a one-frame
  encode** (nvenc → qsv → amf), falling back to `libx264` when none works.
  On the audited machine all three hardware encoders **fail at runtime**
  despite being registered — the NVIDIA driver is too old (nvenc requires
  driver ≥ 610.00), there is no Intel Quick Sync, and the AMD AMF runtime
  is missing. The CLI reports this honestly instead of crashing mid-run.
- **Decoder is software by default (`--hw-decode` opts in).** Hardware
  decode is not the bottleneck (interpolation is), and it is *less*
  robust: a full fast decode with `-hwaccel auto` is clean, but under the
  CLI's slow-pipe consumption the decoder wrote ahead, its pipe filled,
  and the hardware-surface interaction failed with a rawvideo muxer EINVAL
  (reproduced on the 35-minute capture at ~40 s). Software decode blocks
  instead of erroring.
- **The interpolation core has a GPU compute path (`gpu` feature, wgpu).**
  The Gaussian pyramid and the hierarchical block matching (the ~60% of
  per-pair cost) run as Vulkan/DX12/Metal compute shaders; Injective
  Lattice Repair, subpixel, the cross-check and synthesis stay on CPU.
  The GPU pyramid and matcher are **bit-exact** with the CPU ones (two-pass
  separable `[1,2,1]/4` with the same f32 evaluation order; CPU-style
  half-away-from-zero rounding of the search prior; fractional-prior
  fallback for border blocks with no valid candidate), and every matched
  level is post-processed on CPU with the identical repair pipeline, so GPU
  output == CPU output (asserted in `tests/gpu.rs`). The engine
  self-validates its first pair against CPU and falls back permanently on
  mismatch or driver failure. The same backend runs on Android (Vulkan on
  Adreno) via the `android` feature's JNI bindings.

## Correctness review (what holds up)

- **Time-swept injectivity** (`motion/inject.rs`, `lattice.rs`): the repair
  constrains `min_{s∈[-1,1]} det(I + sJ)`, a closed-form quadratic; the
  bilinear lemma (determinant is bilinear per cell, min at a corner) makes
  node injectivity imply continuous injectivity. Verified by dense sampling
  (`continuous_warp_is_injective_inside_cells`), not assumed.
- **VFR scheduling** (`bin/kineweave.rs` `schedule()`): true PTS timeline,
  duplicate absorption, motion-aperture hold, local-time snapping. Four unit
  tests pin the exact output for CFR doubling, a 60→30 fps drop, duplicate
  padding, and oversized gaps. Verified on a real VFR capture (25 frames →
  114 @ 60/1).
- **Arithmetic edge cases**: `block_sad` guards against negative-wrapping
  casts at borders; `min_other_det` evaluates neighbour determinants under
  the candidate flow (a regression here once silently broke convergence and
  is covered by the fold-count assertions).

## Open issues (honest)

- **Speed vs quality defaults**: 16 repair rounds + 4-level pyramid cost
  ~60% over the earlier defaults; they were chosen from real-video fold
  measurements. `--repair-rounds` is the speed knob.
- **Held frames**: gaps > `--max-gap` are copied, not warped — frame-hold is
  cleaner than ghosting, but 6 fps content stays 6 fps. This is the motion
  aperture, not a bug.
- **GPU scope**: synthesis (the occlusion-consistency logic) and the
  iterative ILR deliberately stay on CPU; only the embarrassingly-parallel
  pyramid + matching are shader kernels. The GPU path is bit-exact with CPU
  by construction and self-validating, so it is a pure speed optimisation.
- **The `gpu` feature adds dependencies** (wgpu, bytemuck, pollster) and a
  non-`no_std` build when enabled; the default build keeps the zero-dep /
  no_std / zero-`unsafe` contract intact.
