# Roadmap: Meshing and export

[← Roadmap](Roadmap)

Additions that make the exported mesh ready for production runs, plus export to formats other than
Eilmer's. The guiding rule stays the same: **the mesh you see is the mesh Eilmer builds**, so new
grid options should be expressible in the generated `mesh.lua` wherever possible.

---

## Per-block flow states
**Priority:** P1 · **Effort:** S · **Status:** Planned

Every block is written with `fsTag="initial"`. The document already stores `fs_tag` per block, so
this is mostly GUI:

- Block tool right-click → **Initial flow state…**: pick an existing name or type a new one.
- Blocks coloured by flow state (toggle), with a legend like the BC legend.
- `sim.lua` gets a placeholder `FlowState` for every name used, as it already does for BC flow states.
- Uses: shock and expansion tubes (driver / driven / acceleration-tube gas slugs separated by split
  lines at the diaphragm stations), a quiescent test section downstream of a nozzle, a pre-filled
  intake.

**Possible follow-on:** store the flow-state values themselves (p, T, velocity, mass fractions) in the
project. That would let `sim.lua` be written with real numbers, feed the CFL time-step estimate in the
[statistics panel](#mesh-statistics-panel), and give [meshFoam](Roadmap-meshFoam) the values it needs
for its `0/` fields.

---

## Grid families for convergence studies
**Priority:** P1 · **Effort:** M · **Status:** Planned

One command (and one dialog) that writes a coarse–medium–fine family of the same mesh.

```
emesh family project.emesh.json sims/ --levels 3 --ratio 2
# sims/L0 (coarse)  sims/L1  sims/L2 (fine), each with mesh.lua, bcs.lua, sim.lua
```

- Cell counts scale as `(niv − 1)·r + 1`, so with integer `r` every coarse node is also a fine node.
- Roberts clustering keeps its parameters (the distribution is the same function at more points).
- First-cell heights (`LuaFnClustering`, boundary layers) are divided by `r`; boundary-layer cell counts
  `N` are multiplied by `r` so the layer thickness stays fixed.
- Shared-edge counts stay consistent automatically, since they are derived from the same rules.
- Writes a small summary (`family.json`: cells per level, min wall spacing, refinement ratio) for
  post-processing; a later `emesh gci` helper could compute Roache's grid convergence index from three
  extracted values.

---

## Block partitioning for parallel runs
**Priority:** P1 · **Effort:** S–M · **Status:** Planned

Large blocks limit MPI scaling. Eilmer can split a grid into an array of fluid blocks at
`prep-grids` time (`registerFluidGridArray` with `nib`/`njb` — confirm the exact call and arguments
against the current `lmr` before implementing).

- Per-block **nib × njb** in the block dialog, or a project-level **target cells per partition** that
  picks them automatically.
- Partition lines drawn faintly over the mesh.
- `emesh check` reports the load balance: partitions, cells per partition, max/mean ratio.
- Connections between partitions are handled by Eilmer; the generated `connectGrids` calls between
  the parent grids stay as now.

---

## Axisymmetric mode
**Priority:** P2 · **Effort:** S · **Status:** Planned

Most hypersonic test geometries (cones, double cones, capsules, nozzles, axisymmetric intakes) are
axisymmetric. Today that is one line in `sim.lua`.

- Project setting **Axisymmetric (x axis)**: writes `config.axisymmetric = true` in `sim.lua`.
- Checks that all solid and split geometry lies at `y ≥ 0`, and highlights anything below.
- Curves on `y = 0` are shown as the axis and left as slip walls (Eilmer's treatment of the axis); a
  warning if one is tagged otherwise.
- Optional mirrored "ghost" of the geometry below the axis, so the full shape is visible.
- Pairs with the meshFoam wedge export.

---

## More quality metrics
**Priority:** P2 · **Effort:** S–M · **Status:** Planned

The current checks are equiangle skewness, aspect ratio and inverted cells. Add:

| Metric | Why |
|---|---|
| **Cell-size jump across block interfaces** | Ratio of neighbouring cell sizes normal to a split line. Large jumps cause spurious reflections and hurt higher-order reconstruction; currently invisible because each block is checked on its own. |
| **Growth ratio along grid lines** | Flags clustering that grows too fast inside a block (e.g. > 1.2–1.3). |
| **Wall orthogonality** | Angle between the first grid line off a wall and the wall normal. Matters for heat flux and skin friction. |
| **y⁺ estimate along walls** | From the first cell height and the flat-plate estimate already in the boundary-layer dialog; shown per wall when a flow state is known. |

Each metric gets thresholds under View → Quality thresholds, shows in the banner and in the Shift+Q
heat-map, and is added to `quality.json` in the golden files.

---

## More boundary conditions
**Priority:** P2 · **Effort:** S · **Status:** Planned

- A **custom class** entry: type any Eilmer BC class name and its constructor arguments, for BCs the
  GUI does not list yet.
- Review `BC_CLASSES` against the current Eilmer 5 BC set and add commonly used ones (e.g. transient
  inflow from a file, exchange/periodic connections for cascades).
- Argument validation for the listed classes (required keys, numeric fields).

---

## Other export formats
**Priority:** P2 · **Effort:** S each (CGNS: M) · **Status:** Planned

All of these are straightforward from the structured grids the app already builds.

| Format | Notes |
|---|---|
| **Plot3D** (multi-block, ASCII and binary, 2D or one-cell extruded) | Widely read; Eilmer can also import Plot3D grids. It is also the quickest route into OpenFOAM — see [meshFoam stage 0](Roadmap-meshFoam#stage-0--plot3d-shortcut). |
| **SU2** (`.su2`, 2D quads) | One `MARKER_TAG` per BC tag; split-line interfaces become internal (points merged). |
| **VTK multiblock** (`.vtm` + `.vts`) | For inspecting meshes in ParaView with block ids, BC tags and quality as fields. |
| **CGNS** (structured zones, BCs, 1-to-1 connectivity) | The most complete, but pulls in HDF5; keep behind a build feature. |

Each export goes under File → Export and as `emesh export --format plot3d|su2|vtm|cgns`.

---

## Mesh statistics panel
**Priority:** P3 · **Effort:** S · **Status:** Planned

A dockable panel: total and per-block cells, min/max cell size, minimum wall spacing, worst quality
values, memory estimate, and — with a known flow state — an estimate of the explicit time step
(`CFL · Δx_min / (|u| + a)`) and the number of steps to a given flow time.

---

## Elliptic smoothing
**Priority:** P3 · **Effort:** M–L · **Status:** Design

Laplace smoothing (run inside Eilmer from the generated Lua) evens out cells but pulls grid lines
away from walls and loses clustering. Elliptic grid generation with control functions
(Thomas–Middlecoff, or Sorenson-style wall spacing and orthogonality control) keeps both.

**Design question:** where does it run?
1. **In the generated Lua**, like Laplace smoothing today — keeps the "Eilmer builds the mesh"
   invariant, but slow for large blocks.
2. **In the app**, writing the finished grid to a file that `mesh.lua` imports — fast, and the place
   where [GPU acceleration](Roadmap-GPU-Grid-Generation) would plug in, but `mesh.lua` is no longer a
   self-contained description of the mesh.

Option 1 first for correctness; option 2 once grids get large.
