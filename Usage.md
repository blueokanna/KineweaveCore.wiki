# Usage

## CLI: make an MP4 smoother

```sh
cargo build --release --bin kineweave
./target/release/kineweave input.mp4 -o smooth.mp4       # -> 60 fps (default)
./target/release/kineweave input.mp4 -o out.mp4 --fps 120
./target/release/kineweave input.mp4 -o out.mp4 --rate 2
# GPU compute for the interpolation itself (needs --features gpu at build):
cargo build --release --features gpu --bin kineweave
./target/release/kineweave input.mp4 -o smooth.mp4 --gpu auto --sharpen 0.25
```

`--fps F` lifts **any** source rate to a target (17/24/25/30 fps all become
60); the default is 60, so a phone recording that drops 60 -> 30 fps when it
overheats is held at 60 by upconverting the low-rate tail. `--rate N` is the
integer-multiplier alternative (`--rate 2` doubles the nominal source rate).
Requires `ffmpeg` + `ffprobe` on PATH; they only decode/encode, the
interpolation is the Kineweave core. Options:

```sh
kineweave input.mp4 -o out.mp4 --fps 60 --max-gap 0.15 --threads auto
#   -o, --output <path>     output mp4            (default out.mp4)
#   -f, --fps <F>           target output fps     (default 60)
#   -r, --rate <N>          rate multiplier, N>=2 (overrides --fps)
#   --max-gap <S>           seconds; source pairs further apart than this are
#                           held (copied), not warped (default 0.15)
#   --hw <auto|none|nvenc|qsv|amf>
#                           ffmpeg hardware *encode* (default auto)
#   --hw-decode             opt into -hwaccel auto on the decoder (off)
#   --threads <auto|seq>    core threading        (default auto)
#   --repair-rounds <N>     ILR passes            (default 16)
#   --gpu <off|auto|on>     GPU compute for motion estimation (default off;
#                           needs the `gpu` feature)
#   --sharpen <0-1>         unsharp mask amount on the output (default 0)
```

### GPU compute for the interpolation (`--gpu`)

With `cargo build --features gpu`, the interpolation's two most expensive
stages — the Gaussian pyramid and the coarse-to-fine block matching — run as
wgpu compute shaders (Vulkan/DX12/Metal). The GPU kernels are **bit-exact**
with the CPU matcher, and the engine **self-validates** its first pair
against the CPU reference, permanently falling back to CPU on any mismatch
or driver failure — so `--gpu auto` is a pure speed optimisation that can
never silently change the output. `--gpu on` refuses to start if no GPU is
available; `--gpu off` (default) keeps the pure-CPU path. `--sharpen` is an
optional unsharp mask that restores perceptual edge crispness lost to
bilinear warping; keep it small (0.1–0.4).

### GPU acceleration of the codec (`--hw`, `--hw-decode`)

The **encoder** is hardware-accelerated by default: `--hw auto` picks the
first hardware encoder (nvenc -> qsv -> amf) that **validates with a
one-frame encode**, falling back to `libx264` when none works — hardware
encoders are frequently registered but broken at runtime (stale NVIDIA
driver, missing QSV/AMF runtime), and a failing encoder must not kill a
long run. Use `--hw none` to force software, or `--hw nvenc` to insist on
a specific encoder.

The **decoder stays software unless `--hw-decode` is given.** Hardware
decode is not the bottleneck — interpolation is, by orders of magnitude —
and `-hwaccel auto` can fail mid-stream under pipe backpressure when the
reader is slow (measured EINVAL on a 35-minute VFR capture): the decoder
writes ahead of the interpolator, its pipe fills, and the GPU-surface
interaction errors out instead of blocking. Software decode never does
this. Opt into `--hw-decode` only if your driver is known-good and you
accept the risk.

### Android / OnePlus (native library)

The `android` feature exposes JNI entry points in `src/android.rs`
(`Java_..._Kineweave_nativeInit` / `nativeInterpolate` / `nativeRelease`) so a
Kotlin/Java host can feed MediaCodec YUV420 frames and get interpolated
frames back, without any pixel-format conversion on the Java side. Build for
the phone with `cargo-ndk`, combining `android` with `gpu` for on-device
Vulkan compute (Adreno supports Vulkan 1.3):

```sh
rustup target add aarch64-linux-android
cargo install cargo-ndk
cargo ndk -t arm64-v8a -o app/src/main/jniLibs build --release --features android,gpu
```

Rename the `Java_...` prefixes to your package. See the doc comment in
`src/android.rs` for the exact signatures and argument contract.

### Variable frame rate is handled, not assumed

The scheduler reads the **true per-frame timestamps** (ffprobe `pts_time`,
sorted = display order) instead of trusting the container's nominal
`r_frame_rate`. Concretely:

- a 60 -> 30 fps drop mid-file is re-timed correctly: each output frame lands
  at `T = j/fps` on the real timeline and is interpolated between the two
  source frames bracketing `T` at the *true* local time (the warp is scaled
  by that fraction, so the middle frame sits at the correct motion offset);
- **duplicate frames** (a stream padded by the recorder to keep a nominal
  rate) are absorbed as zero-gap brackets and never emitted — the dedup
  happens by construction;
- source pairs whose gap exceeds `--max-gap` are **held** (the nearer source
  frame is copied) instead of motion-compensated, because the matcher's
  motion aperture cannot resolve that much motion without ghosting.

`--rate`/`--fps` arithmetic is fractional — a 24 fps source becomes a 60 fps
resample with non-integer step times, so any source rate maps onto any target.

How it works: `ffmpeg` decodes the clip to a raw `yuv420p` pipe, the core
synthesizes each output frame at its time position on the source timeline
(streaming, constant memory), and a second `ffmpeg` encodes the result with
`libx264` at the target rate. Verified end-to-end in CI, including a VFR
clip.

Content matters: interpolation helps most when there is real inter-frame
motion. A mostly-static screen recording with discrete UI jumps gains little
— no interpolator can invent motion that is not in the source; the honest
use case is footage with continuous motion (camera pans, moving subjects)
at a low source rate.

## Cargo

```toml
[dependencies]
kineweave-core = { git = "https://github.com/blueokanna/KineweaveCore" }
# or, for a no_std target:
# kineweave-core = { git = "...", default-features = false }
```

The `std` feature (on by default) only adds scoped-thread parallelism and
`std::error::Error`. Everything else is `no_std` + `alloc`.

## Minimal example

```rust
use kineweave_core::{Frame, Interpolator};

let a = Frame::gray_u8(1920, 1080, &y_a)?;
let b = Frame::gray_u8(1920, 1080, &y_b)?;

let mut interp = Interpolator::default();
let mid = interp.interpolate(&a, &b, 0.5)?;   // t in (0,1)
```

## Motion-free midpoint (Temporal Aperture Recovery)

```rust
// Closed-form, no motion estimation. Exact for locally-translational,
// sub-wavelength motion; see wiki/Theory.md for the boundary.
let mid = interp.recover_midpoint(&a, &b)?;   // t = 0.5 only
```

## Frame formats

`Frame` is planar `f32` in `[0,1]`: `Gray`, `Yuv420`, `Yuv444`. Construct
from `u8` via `Frame::gray_u8`, `Frame::yuv420_u8`, `Frame::yuv444_u8`;
convert back with `Plane::to_u8()` / `Frame::to_rgb24()`.

## Sequence upsampling

```rust
let doubled = interp.upsample_sequence(&frames, 2)?;  // 2x frame rate
```

## Inspect or replace the motion

```rust
let (fwd, bwd) = interp.estimate_motion_pair(&a, &b)?;
let (dx, dy) = fwd.sample_flow_at(960.0, 540.0);
let folds = fwd.fold_count(0.05);   // 0 after Injective Lattice Repair
let out = interp.interpolate_with_flows(&a, &b, &fwd, &bwd, 0.5)?;
```

## Parameters

```rust
use kineweave_core::{Interpolator, Params, ThreadMode};

let params = Params {
    block_size: 8,
    search_radius: 8,
    pyramid_levels: 3,
    repair_rounds: 8,        // Injective Lattice Repair passes (0 = raw BM)
    relax_strength: 0.7,     // healthy-cell consensus step
    fold_eps: 0.05,          // Jacobian-det margin; cells below are folds
    sad_gate: 1.25,          // SAD backtrack (block-matching restriction)
    seam_sharpness: 3.0,     // edge-mask sharpness for consensus weights
    subpixel: true,          // parabola refinement; integer-only is a valid
                             // speed/quality trade (see wiki/Validation.md)
    threads: ThreadMode::Auto,
    ..Params::default()
};
let mut interp = Interpolator::new(params)?;
```

All parameters are validated at construction. `ThreadMode::Sequential` forces
single-threaded execution even with `std`.

## no_std

`default-features = false` + an allocator. CI cross-compiles for
`thumbv7em-none-eabihf` and runs a host `cargo check --no-default-features`.

## Examples

```sh
cargo run --release --example synthetic     # validation table + fold counts + PPM dumps in out/
cargo run --release --example bench         # wall-clock timing
cargo test --release                        # asserted GT tests (fold==0, TAR regime)
cargo bench                                 # criterion micro-benchmarks
```
