# Validation

All numbers are real, measured by `cargo test --release` (assertions) and
`cargo run --release --example synthetic` (full table) on the analytic scenes
in `tests/common/mod.rs`. Scenes are closed-form functions of the transform,
so the ground-truth middle frame is exact — no rasterization, no GT
interpolation, nothing to fudge.

## Scenes

| scene | transform | why |
|---|---|---|
| translation | 8 px horizontal shift | exact-flow ideal case |
| rotation | 6° about center | the classic jelly case (matching folds) |
| zoom | 1.12× outward | divergence-heavy case |
| sine | λ=16, shifts 2/4/8 px | TAR theorem's exact regime and its boundary |

All textured scenes use **non-periodic band-limited value noise** + soft blobs
+ gradient. Periodic textures (checkerboards, radial rings) alias at coarse
pyramid levels and make block matching ambiguous in a way real video does not;
they are excluded from asserted tests.

## Metrics

- **Fold count** — lattice cells where the discrete Jacobian determinant of
  `identity + flow` is `≤ 0.05`. A fold is two blocks crossing warp
  trajectories: the geometric event behind jelly/tearing. **After Injective
  Lattice Repair it is zero** (raw matching measurably folds).
- **PSNR** (dB) of interpolated luma vs exact GT.
- **Edge-PSNR** (dB): PSNR between normalized Sobel maps.

## TAR: the theorem's regime (sine, λ = 16 px)

| shift (px) | phase θ at λ | naive PSNR | **TAR PSNR** |
|---|---|---|---|
| 2 | π/4 | 31.38 | **32.90** |
| 4 | π/2 | 19.69 | **22.38** |
| 8 | π | 9.03 | 9.02 (half-wavelength boundary) |

TAR beats naive averaging exactly where the theorem says it should, up to the
boundary where the mean band is wiped. Asserted in
`tar_recovers_small_displacement_midpoint`.

## Why TAR is not a synthesis stage (measured)

With the lattice forced integer (`subpixel: false`), four configurations on
the 256x256 scenes (PSNR / edge-PSNR):

| config | translation 8px | rotation 6° | zoom 1.12× |
|---|---|---|---|
| subpixel + blend | 59.42 / 64.14 | 33.76 / 39.19 | 40.16 / 45.56 |
| integer + blend | 60.57 / 65.11 | 32.30 / 36.33 | 40.41 / 45.84 |
| integer + TAR of pulls | 60.56 / 65.09 | 32.30 / 36.33 | 40.42 / 45.87 |

Two findings: the bilinear pull already delivers subpixel output, so TAR of
the pulls is a no-op (60.56 ≈ 60.57); and integer matching beats the parabola
fit on translation/zoom but loses on rotation. Both are why TAR ships as the
standalone `recover_midpoint` and `subpixel` is a documented knob.

## Pipeline results (t = 0.5, 256x256, defaults)

### translation (8 px)

| method | folds | PSNR | edge-PSNR |
|---|---|---|---|
| naive blend | — | 33.00 | 39.59 |
| raw BM (no ILR) | 0 | 58.19 | 62.77 |
| **kineweave** | **0** | **59.31** | **64.08** |

### rotation (6°)

| method | folds | PSNR | edge-PSNR |
|---|---|---|---|
| naive blend | — | 25.10 | 33.89 |
| raw BM (no ILR) | **5** | 32.08 | 35.87 |
| **kineweave** | **0** | **33.75** | **39.18** |

### zoom (1.12×)

| method | folds | PSNR | edge-PSNR |
|---|---|---|---|
| naive blend | — | 25.22 | 34.38 |
| raw BM (no ILR) | 0 | 39.89 | 46.05 |
| **kineweave** | **0** | **41.19** | **46.60** |

## The time-swept fold meter (stronger than the endpoint meter)

The synthesizer never applies the full-step warp — it pulls through
`identity − t·flow`, `t ∈ (0,1)`. `time_fold_count` counts cells whose
whole-family minimum `min_{s∈[-1,1]} det(I + s·flow)` is `≤ eps`; it covers
every intermediate warp, where the endpoint meter does not. Measured on the
same scenes (raw = after block matching, no repair):

| scene | raw endpoint folds | raw time-swept folds | after ILR |
|---|---|---|---|
| translation 8 px | 0 | 0 | 0 |
| rotation 6° | **5** | **15** | **0** |
| zoom 1.12× | 0 | 4 | 0 |

Raw matching hides real intermediate-time tearing that the endpoint count
misses (rotation: 15 vs 5); ILR clears both to zero. The continuous warp
(interior of cells, not just nodes) is verified injective by dense sampling
of `warp_det_at` — the bilinear lemma (wiki/Theory.md §2.5) makes node
injectivity imply interior injectivity.

## vs classical optical flow (Horn-Schunck)

Honest scope: this is the textbook variational baseline (coarse-to-fine with
warping), not the modern learned-optical-flow frontier. The Kineweave core
does not use optical flow at all — the comparison answers "is it better than
optical flow?" for the classical method, on the exact synthetic scenes.
Measured by `cargo test --release --test optical_flow_baseline`.

HS has a smoothing-vs-convergence tension this content exposes: its data
term needs weak smoothing (`alpha ≈ 0.05`) to converge on low-contrast
texture, but weak smoothing lets the flow tear. At its best no-fold setting
(`alpha = 0.5`) it under-converges; at data-fidelity settings it folds.

| scene | HS best no-fold (α=.5) | HS data-fidelity (α=.05) | **kineweave** |
|---|---|---|---|
| translation | 24.72 / 30.66 (0 folds) | 20.45 / 29.42 (**15596 folds**) | **59.42 / 64.14** (0) |
| rotation | 24.77 / 30.51 (0 folds) | 19.82 / 28.14 (**29074 folds**) | **33.76 / 39.19** (0) |
| zoom | 23.26 / 30.48 (0 folds) | 19.42 / 28.44 (**30442 folds**) | **41.35 / 46.79** (0) |

Two honest conclusions:

- **Quality**: at its best tuned setting HS reaches ~24 dB on these scenes;
  kineweave reaches 33.8–59.4 dB. The gap is block matching's patch-level
  robustness vs a local-gradient method on band-limited noise.
- **Structure**: HS has no injectivity constraint — tuned for data fidelity
  it folds 15k–30k pull pixels (tearing), while kineweave's `time_fold_count`
  is asserted zero. The no-tear property is a guarantee, not a knob.

## Reading the table

- Rotation is where raw matching tears: 5 endpoint / 15 time-swept folding
  cells. ILR clears them and edge-PSNR rises +3.3 dB — the fold removal is
  the artifact going away.
- ILR wins PSNR and edge-PSNR on all scenes; the time-swept constraint
  (which also constrains the divergent zoom field) nudges zoom up by ~1.2 dB
  versus the earlier endpoint-only repair. Documented, not hidden.

## Real-video robustness (measured, not assumed)

The synthetic scenes are clean; real video is compressed and has independent
moving objects over static backgrounds. Tuned against a 720p30 real clip
(`examples/motion_diag.rs` decodes a segment and reports fold counts per
pair). Three defaults were set from this measurement:

- **Adaptive pyramid depth** — fixed `pyramid_levels` is size-dependent in
  the wrong way (4 levels leaves a 4x4-block coarse lattice on 256p, which
  cannot represent rotation). `estimate` now caps the depth so the coarsest
  plane keeps >= 64 px on its short side: 256p -> 3 levels, 720p -> 4,
  1080p -> 5 (64 px effective motion range at 720p).
- **`repair_rounds` 16** — real occlusion boundaries (a UI element sliding
  over a static frame) need more passes than the clean synthetic scenes.
- **`fold_sad_gate` 2.5** — folded cells are geometrically invalid matches
  and need more freedom to unfold than healthy refinement.

Measured worst motion pair in the clip (max 22 px inter-frame motion):

| config | endpoint folds | time-swept folds |
|---|---|---|
| old defaults (3 levels, 8 rounds, gate 1.875) | 9 | 19 |
| new defaults (adaptive, 16 rounds, gate 2.5) | 3 | 10 |

The remaining folds sit at genuine occlusion boundaries where a sliding
element covers static content — no single local constraint can remove them
without distorting the element; the same pair with 8 rounds / gate 3.0
leaves 2-5. Honest limit, not hidden. Synthetic quality is unchanged
(rotation 33.75/39.18 vs 33.76/39.19 at the old defaults).

## Honest limits

At extreme motion (≥10° rotation/frame, ≥1.2× zoom) matching itself collapses
and the lattice folds in clusters; ILR reduces folds monotonically but cannot
resurrect what matching destroyed. TAR's standalone regime is bounded by the
half-wavelength boundary. The optical-flow comparison covers the classical
baseline only — claiming to beat modern learned flow would require that
measurement, which is out of scope here.

## Variable-frame-rate handling (measured on a real capture)

A real 720p30 phone/screen capture (`Converter.mp4`, 36239 frames, 2096 s)
was probed: its **nominal** `r_frame_rate` is 30/1, but the true display
timeline is wildly variable — 18013 of the 36239 frames are duplicates
(zero gap, recorder padding) and the real content rate is ~13 fps with gaps
from 0.033 s up to 0.23 s. A uniform-rate tool interpolates at the wrong
times across that; the VFR scheduler re-times on the true PTS.

Measured on a 2 s VFR segment (25 source frames, 6 held):

| metric | value |
|---|---|
| source (true) | 25 frames / 1.9 s ≈ 12.9 fps |
| target | 60 fps |
| output | 114 frames @ 60/1 (32 interpolated, 82 copied) |
| duplicates | absorbed (zero-gap brackets) |
| held pairs (gap > 0.15 s) | 6 |

CFR regressions hold: 24 fps → 60 gives 59 frames, 30 fps `--rate 2` gives
60 frames, all @ 60/1. The scheduler is asserted by unit tests
(`src/bin/kineweave.rs`): CFR doubling = 2N−1, a 60→30 fps drop uses true
local times, duplicate padding is absorbed, and oversized gaps are held.

## Reproducibility

Deterministic scenes and metrics (fixed hashes, no RNG), bit-for-bit
reproducible on any IEEE-754-close target. Test assertions derive from these
tables, so a regression breaks CI, not a wiki page.

## Performance

Measured with `cargo run --release --example bench` on a 16-thread x86-64
machine (deterministic synthetic pair; defaults — 4-level adaptive pyramid,
16 repair rounds; release profile with fat LTO + `-C target-cpu=native` from
`.cargo/config.toml`, so the f32 kernels auto-vectorize). Mean wall-clock
over 3-5 iterations after warmup.

| op | 640x360 seq | 640x360 auto | 1280x720 seq | 1280x720 auto |
|---|---|---|---|---|
| `estimate_motion_pair` | 79.7 ms | 90.3 ms | 338.4 ms | 166.4 ms |
| `interpolate` (t=0.5) | 116.4 ms | 90.6 ms | 432.9 ms | 229.7 ms |

Threading pays off from ~720p up (~2.4×); below that the row-splitting
overhead eats the gains — `ThreadMode::Sequential` exists for that regime and
for no_std targets. `cargo bench` (criterion) runs the same workload in CI
and publishes a report artifact.
