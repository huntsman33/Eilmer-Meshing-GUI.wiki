# Roadmap: LBM lattice mesher with object stencil

[← Roadmap](Roadmap)

**Priority:** P3 · **Effort:** L · **Status:** Design · *From the feature list*

## Goal

From the same sketch, generate a **uniform Cartesian lattice** for a Lattice Boltzmann solver, with a
**node-type stencil**: every node flagged as fluid, solid or a boundary type, so the collision and
streaming kernels skip non-fluid nodes and apply the right boundary rule at the others.

The sketch, regions, holes and BC tags are reused unchanged; only the output path is new. Nothing
here touches the Eilmer export.

## Scope

- **Lattice:** D2Q9 first (D2Q5 for advection–diffusion as an option). The velocity set is stored with
  the output because link-based data depends on it.
- **Physics caveat:** standard LBM is weakly compressible (lattice Mach number well below ~0.1–0.3), so
  this is for incompressible and low-Mach work — validation cases, internal flows, teaching — not for
  the hypersonic cases Eilmer is used for.
- **Wider value:** the classifier at the heart of this (inside/outside, wall-adjacent nodes, exact wall
  distances along grid directions) is the same core that any Cartesian cut-cell, immersed-boundary or
  block-structured AMR mesher needs. Build it as a reusable module.

## Inputs

| Input | Notes |
|---|---|
| Fluid region | One or more closed regions from the sketch (islands inside them are solids). |
| Lattice spacing `dx` | Or "N nodes across a reference length"; the dialog shows `nx × ny` and memory. |
| Origin and extent | Defaults to the bounding box of the fluid region, snapped to `dx`. |
| Node placement | Node-centred on the grid (`x = x0 + i·dx`). |
| Boundary types | From the existing BC tags (below). |

## Classification

1. **Inside/outside by scanline.** For each lattice row `y_j`, intersect the horizontal line with every
   solid curve, sort the crossings, and fill fluid spans by the even–odd rule. Cost scales with
   rows × curves rather than nodes × polygon edges, and arcs and lines are intersected exactly.
2. **Wall-adjacent nodes.** A fluid node with any D2Q9 link `c_i` pointing into a solid node is a
   boundary node. For each such link, compute
   `q_i = |x_f − x_w| / |c_i·dx|` from the exact intersection of the link segment with the curve
   (`geom::intersect`), for interpolated bounce-back (Bouzidi and similar). `q = 0.5` recovers simple
   halfway bounce-back.
3. **Boundary type from the curve that was hit.** The BC tag on that curve picks the node flag.
4. **Solid shell.** Solid nodes next to fluid are flagged separately from interior solids, so kernels
   that pull from solid neighbours know which ones matter, and interior solids are never touched.

### Flags (uint8)

| Value | Flag | From |
|---|---|---|
| 0 | `SOLID` (interior) | inside an island or outside the fluid region |
| 1 | `FLUID` | |
| 2 | `SOLID_SHELL` | solid with a fluid neighbour |
| 3 | `WALL` | fluid node with links to a no-slip wall → bounce-back |
| 4 | `SLIP` | links to a slip wall → specular reflection |
| 5 | `INLET` | inflow tags → velocity BC (e.g. Zou–He) |
| 6 | `OUTLET` | outflow tags → pressure / density BC |
| 7 | `PERIODIC` | domain edges marked periodic |

The mapping from Eilmer BC classes (`WallBC_NoSlip_*` → `WALL`, `WallBC_WithSlip` → `SLIP`,
`InFlowBC_*` → `INLET`, `OutFlowBC_*` → `OUTLET`) is a default; a lattice-specific BC dialog can override it per tag.

## Output format (the contract with the collision engine)

```
lattice/
  lattice.json     header
  flags.u8         nx·ny bytes, row-major, x fastest
  links.bin        boundary links: (u32 node, u8 direction, f32 q, u16 bc_id) records
  lattice.vti      VTK ImageData with flags (and q-counts) as cell data, for ParaView
```

```json
{
  "format": "emesh-lattice", "version": 1,
  "velocity_set": "D2Q9",
  "nx": 2048, "ny": 512, "dx": 0.0005, "origin": [-0.2, 0.0],
  "flags": { "SOLID": 0, "FLUID": 1, "SOLID_SHELL": 2, "WALL": 3, "SLIP": 4, "INLET": 5, "OUTLET": 6, "PERIODIC": 7 },
  "boundaries": [
    { "id": 0, "tag": "wall", "type": "WALL" },
    { "id": 1, "tag": "inflow", "type": "INLET", "u": [0.05, 0.0] }
  ],
  "units": { "dx_m": 0.0005, "dt_s": 1.2e-6, "nu_lattice": 0.02, "tau": 0.56 }
}
```

- **Dense layout** (`flags.u8`): simplest; right when most of the domain is fluid.
- **Sparse layout** (optional): a fluid-only node list with a neighbour index table (indirect
  addressing). Saves memory for porous or mostly-solid domains and suits GPU kernels.

## Unit-conversion helper

Given physical velocity `U`, viscosity `ν`, a reference length `L` and the chosen `dx`, the dialog picks
a lattice velocity, then reports `dt`, lattice viscosity, relaxation time `τ = 3ν_lb + 0.5`, lattice
Mach number and Reynolds number, and warns when `τ` is close to 0.5 (unstable for BGK) or the lattice
Mach number is too high. Written into `lattice.json` so the solver and the mesh agree on units.

## GUI

- **Lattice** mode (separate from blocking): pick the fluid region, set `dx`, see `nx × ny` and memory.
- Preview the stencil as a coloured pixel overlay on the sketch (a texture, so millions of nodes stay
  fast); zoom in to see individual nodes and wall links with their `q`.
- File → Export → LBM lattice…, and `emesh lattice project.emesh.json out/ --dx 5e-4`.

## Stages

| Stage | Content | Effort |
|---|---|---|
| 1 | Scanline classifier, dense flags, `.vti` output, CLI | M |
| 2 | Wall links with exact `q`, BC-tag mapping, `links.bin` | M |
| 3 | GUI mode and overlay, unit-conversion helper, sparse layout | M |
| 4 | Multi-level refinement (nested lattices, factor 2, near walls); one-cell extrusion or 3D later | L |

## Testing

- **Circle in a box:** solid node count ≈ `πR²/dx²` (converging as `dx → 0`); every `q` matches the
  analytic ray–circle intersection.
- **Inclined channel:** walls at an angle, so `q ≠ 0.5`; check every wall link is found exactly once.
- **Holes and touching regions:** islands, thin gaps narrower than `dx` (reported, not silently closed).
- Solver-side validation (outside this repo): Poiseuille flow with off-lattice walls, flow past a cylinder at Re = 20 and 100.

## Open questions

- Does the target collision engine want node-based flags only, or link-based `q` too? (Proposed: both,
  with `q` optional.)
- Where do inlet values come from — the BC dialog, or the [stored flow states](Roadmap-Meshing-and-Export#per-block-flow-states)?
- Is a GPU classifier worth it? On the CPU (parallel over rows) 10⁷ nodes should take well under a
  second; see [GPU grid generation](Roadmap-GPU-Grid-Generation).
