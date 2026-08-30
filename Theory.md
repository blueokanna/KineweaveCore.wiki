# Theory

Two results are derived and proved in this crate; everything else is
plumbing. Both are measurable, and both are asserted in `tests/synthetic.rs`:

1. **Temporal Aperture Recovery (TAR)** — a closed-form, motion-free identity
   for the temporal midpoint.
2. **Injective Lattice Repair (ILR)** — a hard topological guarantee that the
   motion lattice never folds.

They answer different failure modes. Large motion is a *geometry* problem
(who went where, without tearing); fine/small motion is a *spectrum* problem
(temporal averaging is a lowpass). Neither is a smoothed version of the other.

---

## 1. Temporal Aperture Recovery (TAR)

### 1.1 The identity

Let a sequence be band-limited and locally translational, with frames
`A = I(·,0)`, `B = I(·,1)`, and midpoint `M = I(·,1/2)`. Define the temporal
mean and half-difference

$$F = \tfrac{1}{2}(A + B), \qquad D = \tfrac{1}{2}(B - A).$$

In the frequency domain a translation by `d` multiplies the spectrum by
`e^{-iωd}`; with `θ = ωd`:

$$\hat F = \hat M \cos\tfrac{\theta}{2}, \qquad \hat D = -i\,\hat M \sin\tfrac{\theta}{2},$$

both following from `(1+e^{-iθ})/2 = e^{-iθ/2}\cos(θ/2)` and
`(e^{-iθ}-1)/2 = -i e^{-iθ/2}\sin(θ/2)`. Hence, where `\hat F ≠ 0`,

$$\hat M = \hat F \cdot g, \qquad g = \sqrt{1 + \frac{|\hat D|^2}{4|\hat F|^2}} = \sec\tfrac{\theta}{2} \ge 1.$$

> **The midpoint is the temporal mean, per-frequency amplified by a gain that
> depends only on the local energy ratio of difference to mean — no motion is
> estimated anywhere, and `g` is even in the displacement.**

### 1.2 Exact regime and boundary

`cos(θ/2)` vanishes at `θ = π` (displacement = half the wavelength of that
band); the mean band content is wiped there and no finite gain can restore
it. TAR is exact strictly below that boundary — the regime of
high-frame-rate / slow-motion content and of *residual* motion after a coarse
warp. Verified on single-frequency sinusoids: TAR beats naive averaging at
`θ = π/4` and `θ = π/2`, and both fail at `θ = π` (asserted in
`tar_recovers_small_displacement_midpoint`).

### 1.3 Why it is not wired into the synthesis

Measured (wiki/Validation.md): even with the lattice forced integer
(`subpixel: false`), the bilinear backward pull already samples at fractional
positions, so the residual between the two pulls is negligible — TAR of the
pulls reproduces the blend to within noise (60.56 vs 60.57 dB on 8 px
translation). TAR is therefore shipped as the standalone, motion-free
`Interpolator::recover_midpoint` and not as a synthesis stage. That is the
honest engineering outcome: a correct theorem whose pipeline role is already
covered by existing machinery.

---

## 2. Injective Lattice Repair (ILR)

### 2.1 Tearing is a fold

Every jelly/tearing/ghosting artifact is the same geometric event: two
adjacent blocks cross each other's warp trajectories, i.e. the warp
`p ↦ p + v(p)` stops being locally one-to-one. With block spacing `B`, the
discrete Jacobian of `identity + flow` is

$$J = \begin{pmatrix} 1 + \partial_x v_x & \partial_x v_y \\ \partial_y v_x & 1 + \partial_y v_y \end{pmatrix}$$

with forward differences over one block spacing. A cell is a fold iff
`det J ≤ 0`; `MotionLattice::fold_count(eps)` counts them, and after ILR the
count is zero.

### 2.2 Why standard denoisers can't guarantee it

Blind smoothing (TV, median) reduces folds on average but also distorts
legitimate motion and has no stopping criterion; diffeomorphic registration
enforces invertibility in the continuum but is a global, expensive
optimization. Neither yields a number a test can assert.

### 2.3 The repair: a constrained projection

After matching, ILR runs Jacobi passes. For every block:

1. **Consensus target** — the seam-weighted mean of the four neighbours,
   `w = (1-s)/(1+k·s)` with `s` the Sobel seam energy (edge mask: motion
   discontinuities are not averaged across).
2. **Step size** — a folded block (own cell `det J ≤ fold_eps`) takes the
   full consensus step; a healthy block takes `relax_strength`.
3. **Injectivity projection** — the step is line-searched to the largest
   value keeping the block's own and neighbouring cells injective; fold
   clearing outranks neighbour stress. No accepted move creates a fold.
4. **Data anchor** — the move must survive a SAD backtrack (`sad_gate`;
   folded cells get `fold_sad_gate`, since a fold means the matched vector
   itself is geometrically invalid).

### 2.4 The temporal sweep: it is not enough to fix one endpoint

The synthesizer never applies the full-step warp. At time `t` it pulls
`A` through `identity − t·flow` and `B` through `identity − (1−t)·flow_bwd`.
Both are members of the one-parameter family `det(identity + s·flow)`, a
quadratic in `s`:

$$\det(I + sJ) = 1 + s\,\mathrm{tr}(J) + s^2\det(J), \qquad s \in [-1, 1].$$

Endpoint positivity (`det(I+J) > 0` at `s=1`) does **not** imply
intermediate positivity: if `J` has two negative eigenvalues (anisotropic
contraction), the quadratic dips below zero in mid-interval even though both
endpoints are positive. The minimum over `s ∈ [-1,1]` is closed-form — an
endpoint or the parabola vertex `1 − tr²/(4 det)` when it lies inside — so
the constraint is applied to the whole family, not one endpoint. The public
meter is `MotionLattice::time_fold_count`, the number of cells whose family
minimum is `≤ eps`; after ILR it is zero (asserted).

### 2.5 The bilinear lemma: node bounds hold continuously inside cells

The flow is piecewise-bilinear (bilinear interpolation of the lattice
nodes), so within one cell the warp determinant is a **bilinear function of
the cell coordinates** (each partial derivative of a bilinear map is affine
in one variable, and the determinant of `identity + sJ` is bilinear). A
bilinear function on a rectangle attains its minimum at a corner — so the
node values the repair constrains are the cell minima. Node injectivity
(`time_fold_count == 0`) therefore implies the continuous warp is injective
at every interior point, not just at grid nodes. `MotionLattice::warp_det_at`
exposes the exact (analytic) determinant of the piecewise-bilinear warp, and
the test `continuous_warp_is_injective_inside_cells` verifies the lemma by
dense sampling — raw matching (which folds) fails the same test.

### 2.6 Guarantee vs. measurement

By construction the fold count never increases. Measured: on smooth motion
within the matcher's reach (6° rotation, zoom, translation) repair drives
both the endpoint and the time-swept fold counts to zero (rotation: raw 5
endpoint / 15 time-swept folds → 0 after ILR); raw matching measurably folds.
Honest limit: when matching itself collapses (≥10° rotation/frame, ≥1.2×
zoom) the lattice folds in clusters and no local repair can resurrect it —
ILR still reduces folds monotonically.

---

## 3. Variable-rate temporal scheduling (the CLI's VFR handling)

Uniform-rate tools interpolate "between frame k and k+1 at t" using the
container's nominal rate. Real captures are not uniform: a phone drops
60 → 30 fps when it overheats, recorders pad low-rate streams with duplicate
frames, and editors leave gaps. The CLI therefore schedules on the **true
display timeline** — the per-frame PTS, sorted (ffmpeg's rawvideo pipe emits
frames in display order, so the sorted PTS maps one-to-one onto the decoded
stream).

### 3.1 The correct intermediate frame on a non-uniform grid

Let source frames sit at true times `τ_k`, and let the output grid be
`T = j/F`. An output frame between `τ_k` and `τ_{k+1}` is not the uniform
midpoint — it is the flow-scaled pull at the **true local time**

$$\alpha = \frac{T - \tau_k}{\tau_{k+1} - \tau_k},$$

i.e. the A-pull `identity - α·flow` and the B-pull
`identity - (1-α)·flow_bwd`, exactly the family the time-swept ILR constraint
covers. Uniform `α = 1/2` is the CFR special case; on a 60→30 fps drop the
30 fps tail gets `α = 1/3, 2/3, ...` at the correct absolute times, so the
"middle frame" is placed where it actually belongs in time. This is the
derived result the CLI's `schedule()` implements, with unit tests asserting
the exact output for a rate drop, duplicate padding, and oversized gaps.

### 3.2 Duplicates and the motion aperture

- **Zero-gap pairs** (duplicate frames) emit nothing: the grid absorbs them,
  and the first frame of each duplicate slot is the one copied. Dedup happens
  by construction, not by a separate pass.
- **Pairs beyond the motion aperture** (`gap > max_gap`) are held: the nearer
  source frame is copied instead of warped, because the matcher's reachable
  motion is bounded (≈ 64 px at 720p with the adaptive pyramid) and
  interpolating across a larger motion produces ghosts, not frames. `max_gap`
  is a CLI knob (default 0.15 s). This is an honest limit, not a hidden
  failure: frame-hold is visually cleaner than a double-exposure smear.

---

## 4. Scoping the contribution

The Fourier translation identity, the Jacobian, `det J`, and the coarse-to-
fine block-matching skeleton are classical. The contributions are the
specific objects: the closed-form energy-ratio aperture gain (TAR); the
hard, line-searched injectivity projection on a block lattice with an
assertable fold count (ILR, including the time-swept family and the bilinear
lemma); and the VFR schedule that places intermediate frames at their true
temporal positions with a motion-aperture hold. All have exact regimes, all
have measured boundaries, and all are asserted in CI. A literal reading of
"no relation to any prior work" is impossible without fabricating; these are
the derived results this crate can honestly stand on.
