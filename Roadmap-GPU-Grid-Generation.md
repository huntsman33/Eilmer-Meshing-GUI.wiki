# Roadmap: GPU grid generation ("GPU mesh clustering")

[← Roadmap](Roadmap)

**Priority:** P3 · **Effort:** L–XL · **Status:** Design · *From the feature list*

## Goal

Use the GPU for the compute-heavy parts of grid generation — clustering and spacing evaluation,
smoothing, quality evaluation and lattice classification — so that very large grids stay interactive.

## Honest assessment first

For what the app does **today**, a GPU would not help:
- Topology, blocking and the preview mesh rebuild in about a millisecond on a 14-block project.
- Transfinite (Coons) interpolation and Roberts clustering are a few operations per node.
- The final mesh is built by Eilmer from the generated `mesh.lua`, not by the app.

The GPU becomes worthwhile only when one of these arrives:

| Workload | Why it is GPU-shaped | Size where it matters |
|---|---|---|
| **Elliptic smoothing** (Winslow, Thomas–Middlecoff, orthogonality control) | Hundreds to thousands of Jacobi/SOR sweeps of a 9-point stencil over every block | 10⁵–10⁶ nodes per block |
| **LBM lattice classification** ([LBM page](Roadmap-LBM-Lattice-Mesher)) | One independent test per node or per row | 10⁷ nodes and up, or 3D |
| **Quality metrics on huge grids** | Independent per cell | Rarely needed: the CPU in parallel handles 10⁶ cells in milliseconds |
| **3D meshes** (extrude/revolve, future) | Node counts grow by two orders of magnitude | Any 3D grid |

**Recommendation:** build [elliptic smoothing](Roadmap-Meshing-and-Export#elliptic-smoothing) on the
CPU first — that is the real feature. Add a GPU path when users have grids where the CPU version is
too slow for interactive use.

## Design

### Compute backends

```rust
trait MeshCompute {
    fn smooth_elliptic(&self, block: &mut GridBlock, opts: &EllipticOpts) -> Report;
    fn classify_lattice(&self, geom: &LatticeGeom, out: &mut Lattice);
    fn quality(&self, grid: &Grid, out: &mut QualityField);
}
struct CpuCompute;   // rayon, f64, deterministic — the reference
struct GpuCompute;   // wgpu compute shaders (WGSL)
```

- The app already renders through **wgpu** by default, so compute shaders need no new dependency.
- `--renderer glow` and machines without a usable GPU fall back to `CpuCompute` automatically.

### Precision

WGSL has no portable 64-bit float. In `f32`, a coordinate near 1 m has a resolution of about 1e-7 m,
while first-cell heights on hypersonic walls are often 1e-6 m or below — so near-wall spacing would
carry errors of order 10 %.

Mitigations:
- Work in **local coordinates** relative to each block's origin and in **increments** (smooth the
  displacement from the transfinite grid, not the absolute position).
- Keep near-wall layers (boundary-layer blocks are never smoothed anyway) on the CPU.
- Treat the GPU result as the **interactive preview**; the exported grid comes from the deterministic
  `f64` CPU path or from Eilmer.

### Parity and determinism

GPU reductions are not bit-reproducible across devices and drivers, so GPU output can never be a
golden-file reference. Tests compare GPU results to the CPU backend within a tolerance, and golden
files are produced by the CPU path only.

### Where the grid lives

If the app (rather than Eilmer) computes the final grid — as elliptic smoothing in the app would —
`mesh.lua` must import the finished points from a file instead of rebuilding them from paths. That
breaks the current "the mesh you see is the mesh Eilmer builds" property, so it should be an explicit
per-block option, shown in the block label like "smoothed" and "AO" are today.

## Stages

| Stage | Content | Effort |
|---|---|---|
| 1 | `MeshCompute` trait; CPU backend with rayon for quality and (later) elliptic smoothing | S |
| 2 | Elliptic smoothing on the CPU, exported via an imported grid file | M–L |
| 3 | GPU backend: smoothing kernel in WGSL with local-coordinate increments; benchmark against CPU | M |
| 4 | GPU lattice classification and overlay rendering for the LBM mesher | M |

## Success criteria

- A 1000 × 500 block smoothed to convergence fast enough to follow a drag (target under ~100 ms per update).
- GPU and CPU grids agree to within a fraction of the smallest cell size, everywhere.
- No change in exported files unless the user opts in.
