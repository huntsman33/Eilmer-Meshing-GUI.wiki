# Roadmap: meshFoam — OpenFOAM bridge

[← Roadmap](Roadmap)

**Priority:** P2 · **Effort:** XL (staged) · **Status:** Design · *From the feature list*

## Goal

Export the same block-structured mesh, with its boundary tags, as an **OpenFOAM case**: a
`constant/polyMesh` that passes `checkMesh`, named patches that match the BC tags drawn in the GUI,
and (later) a runnable case skeleton with translated boundary conditions.

**Why**
- **Code-to-code comparison** on an identical mesh: Eilmer against `rhoCentralFoam` / `shockFluid`
  (or other OpenFOAM solvers) without re-meshing, so differences are in the physics and numerics, not the grid.
- **Reach:** many more people run OpenFOAM than Eilmer; the sketcher and blocking tools are useful to them as-is.
- OpenFOAM's own block mesher (`blockMesh`) is edited as a text dictionary; a GUI for structured
  multi-block meshing with live quality feedback fills a real gap.

## What OpenFOAM needs

| Aspect | Detail |
|---|---|
| Always 3D | A 2D case is **one cell thick**; the front and back faces go in patches of type `empty`. |
| Axisymmetric | A thin **wedge** (one cell, a few degrees) with two `wedge` patches. Points on the axis collapse; the degenerate axis faces are either removed (e.g. `collapseEdges`) or left in an `empty` patch — check with `checkMesh`. |
| Mesh files | `constant/polyMesh/{points, faces, owner, neighbour, boundary}` |
| Face ordering | Internal faces first, in upper-triangular order (sorted by owner, then neighbour, with owner < neighbour); then boundary faces grouped by patch, in `boundary` order. |
| Orientation | Each face normal points from owner to neighbour; boundary faces point out of the domain. |
| Patch types | `patch`, `wall`, `symmetryPlane`/`symmetry`, `empty`, `wedge`, `cyclic` |

## Architecture

```
.emesh.json ──► emesh-core (blocks, topology, BC tags)
                    │
                    ▼
          grids: Eilmer's own (VTK from lmr custom-script) or the built-in preview
                    │
                    ▼
            emesh-foam  ──► polyMesh writer ──► case writer (0/, constant/, system/)
                    │
                    ▼
        emesh-app: Export ▸ OpenFOAM… dialog, checkMesh report
```

- **New crate `emesh-foam`** (backend). Input: the resolved grids, block connectivity and BC tags.
  No GUI dependencies; also driven by `emesh export --format foam`.
- **Which grid:** use Eilmer's grid (the VTK files `lmr custom-script` writes into `.emesh/`, read by
  the existing VTK reader) so both solvers see exactly the same points; fall back to the built-in
  preview, which is identical for CoonsPatch blocks.
- **Point merging by topology, not tolerance:** points on a split line are shared because the blocks
  are connected there, and `connectGrids` already knows which faces meet and in which direction.
  Merge by that index mapping (with reversed-direction handling) rather than by a geometric search,
  which can miss points that differ by round-off.

### polyMesh writer steps
1. Global numbering of 2D grid points, merging across block connections.
2. Extrude: two layers at `z = 0` and `z = t` (2D), or rotate by `±α/2` about the x axis (wedge).
3. Build hexahedral cells (`(niv−1)·(njv−1)` per block) and their faces.
4. Classify faces: internal (two cells) or boundary (one cell); assign boundary faces to patches from
   the curve BC tags; front/back to `empty` or `wedge`.
5. Order faces as OpenFOAM requires and orient them.
6. Write ASCII first (readable, diffable for golden tests), binary later for large meshes.

### Patch and BC translation

Each BC tag becomes one patch. Field boundary conditions for a compressible solver (`p`, `U`, `T`):

| Eilmer class | Patch type | `U` | `p` | `T` |
|---|---|---|---|---|
| `WallBC_WithSlip` (and untagged) | `wall` | `slip` | `zeroGradient` | `zeroGradient` |
| `WallBC_NoSlip_FixedT` | `wall` | `noSlip` | `zeroGradient` | `fixedValue` (Twall) |
| `WallBC_NoSlip_Adiabatic` | `wall` | `noSlip` | `zeroGradient` | `zeroGradient` |
| `InFlowBC_Supersonic` | `patch` | `fixedValue` | `fixedValue` | `fixedValue` |
| `InFlowBC_FromStagnation` | `patch` | `pressureInletOutletVelocity` | `totalPressure` | `totalTemperature` |
| `OutFlowBC_Simple`, `OutFlowBC_SimpleExtrapolate` | `patch` | `zeroGradient` | `zeroGradient` | `zeroGradient` |
| `OutFlowBC_FixedP`, `OutFlowBC_FixedPT` | `patch` | `inletOutlet` | `fixedValue` | `inletOutlet` |
| `InOutFlowBC_Ambient` | `patch` | `inletOutlet` | `waveTransmissive` or `fixedValue` | `inletOutlet` |
| `UserDefinedBC` | `patch` | placeholder with a comment | | |
| Axis (axisymmetric mode) | `empty` or removed | | | |

The numbers (inflow velocity, pressure, temperature) live in Eilmer's `sim.lua` as Lua, which the GUI
does not evaluate. Stage 2 therefore depends on storing **flow-state values in the project**
(see [per-block flow states](Roadmap-Meshing-and-Export#per-block-flow-states)) — which also improves the Eilmer export.

### OpenFOAM dialects

There are two OpenFOAM lines with diverging case formats:
- **openfoam.org** (Foundation; v11 onwards): applications became solver modules run by `foamRun`;
  the compressible density-based solver is the `shockFluid` module (successor to `rhoCentralFoam`).
  Turbulence settings live in `momentumTransport` and thermophysical settings in `physicalProperties`
  (both renamed in earlier Foundation releases).
- **openfoam.com** (ESI; v2xxx releases): still ships `rhoCentralFoam` as an application, with
  `thermophysicalProperties` and `turbulenceProperties`/`momentumTransport` depending on version.

The **mesh** (`polyMesh`) is the same for both; only the case skeleton differs. The export dialog
offers a dialect choice with templates per dialect, kept in data files so they can be updated without code changes.

## Stages

| Stage | Content | Effort |
|---|---|---|
| **0 — Plot3D shortcut** | Export Plot3D, convert with OpenFOAM's `plot3dToFoam -2D <thickness>` | S (after Plot3D export) |
| **1 — native polyMesh** | `emesh-foam` writer: topology-based merging, 2D extrusion, named patches from BC tags, `empty` front/back | M |
| **2 — case skeleton** | `0/`, `constant/`, `system/` for one solver per dialect; BC translation; flow-state values | M |
| **3 — GUI** | Export dialog (thickness or wedge angle, dialect, solver, field values); detect OpenFOAM (`$WM_PROJECT_DIR`, or WSL on Windows); run `checkMesh` and show the report, as for `lmr prep-grids` | M |
| **4 — extensions** | Axisymmetric wedge, cyclic patches for cascades, binary output, optional `blockMeshDict` export | L |

### Stage 0 — Plot3D shortcut

The fastest way to get *a* mesh into OpenFOAM, useful for checking the idea early:

```
emesh export project.emesh.json case/ --format plot3d     # case/mesh.xyz
cd case && plot3dToFoam -2D 0.001 mesh.xyz
```

`plot3dToFoam` merges coincident points between blocks, but with a very tight tolerance, and puts
every boundary face into a single `defaultFaces` patch. Patches then have to be rebuilt by hand
(`autoPatch`, `createPatch`), and the BC tag names are lost. Good for a first `checkMesh`, not the end state.

### Why not `blockMeshDict` as the main path?

A `blockMeshDict` export is attractive (OpenFOAM users can read and edit it) but it cannot reproduce
the mesh: OpenFOAM's grading (`simpleGrading` / multi-grading) differs from Roberts and `LuaFnClustering`
spacing, multi-curve Polyline faces and SubRangedPath splines have no direct equivalent, and Laplace
smoothing and AOPatch would be lost. Writing `polyMesh` from the actual grid points keeps the mesh
identical. A `blockMeshDict` export can come later, clearly labelled "approximate".

## Testing

- Golden cases for small projects (`two_block`, `disc_ogrid`, `cylinder_ogrid_hole`): exact
  `points`/`faces`/`owner`/`neighbour`/`boundary` files.
- Invariants in Rust tests: cell count, total volume = area × thickness, every internal face has
  owner < neighbour, closed cells (face-area vectors sum to zero).
- CI job (Linux) with an OpenFOAM container image running `checkMesh` on the golden cases — and, once
  stage 2 exists, a few iterations of the solver.
- A comparison case: Mach 6 flow over a 2D ramp, run in Eilmer and OpenFOAM on the same mesh.

## Open questions

- Should a re-export into an existing case overwrite `0/` and `system/`, or only `constant/polyMesh`?
  (Proposed: mesh always, the rest only if missing — as with `sim.lua` today.)
- Read results back? Showing an OpenFOAM or Eilmer solution over the mesh in the GUI would be useful
  for solution-guided refinement, but is a separate feature.
- 3D: out of scope until the sketcher has a 3D path (extrude/revolve).
