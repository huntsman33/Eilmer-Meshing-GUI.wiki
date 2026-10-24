# Roadmap

Where the Eilmer Meshing GUI is heading after **0.7.0-pre.1** (the first native Rust release).
This page is the index; each area has its own page with specifications, design notes and open questions.

> Nothing here is a promise or a date. Priorities move as the tool gets used on real problems.
> Ideas and use cases are welcome as GitHub issues — please link the roadmap item.

## How to read the tables

| Field | Meaning |
|---|---|
| **Priority** | **P1** next up · **P2** soon · **P3** later / nice to have |
| **Effort** | **S** a few days · **M** 1–3 weeks · **L** a month or more · **XL** multi-month, needs its own design |
| **Status** | Planned · Design · In progress · Done |

## Proposed release plan

| Release | Theme | Headline items |
|---|---|---|
| **0.7.x** | Sketcher polish | Fillet, split at intersection, copy/paste, rotate/scale, chamfer |
| **0.8** | Meshes for real runs | Per-block flow states, grid families for convergence studies, block partitioning, axisymmetric mode, Plot3D / SU2 export, meshFoam stage 0–1 |
| **0.9** | Parametric sketching | Parameters and persistent dimensions, constraint solver, feature tree, pattern tool |
| **1.0** | Stable | Rust as the single reference implementation, signed builds, file format v3 frozen, tutorials |
| *Experimental track* | Beyond Eilmer | meshFoam case generation, LBM lattice mesher, GPU grid generation |

## Pages

| Page | What it covers |
|---|---|
| [Sketcher tools](Roadmap-Sketcher-Tools) | Fillet, chamfer, split/trim at intersections, pattern, copy/paste, rotate/scale, extend, DXF import, image underlay |
| [Meshing and export](Roadmap-Meshing-and-Export) | Flow states per block, grid families, partitioning for MPI, axisymmetric mode, quality metrics, more BCs, Plot3D/SU2/CGNS |
| [Workflow and infrastructure](Roadmap-Workflow-and-Infrastructure) | Rust as the reference, signed releases, autosave, examples, docs, Python bindings |
| [Constraints and parametric tree](Roadmap-Constraints-and-Parametric-Tree) | Geometric constraint solver, parameters, feature history, parameter sweeps |
| [meshFoam (OpenFOAM bridge)](Roadmap-meshFoam) | polyMesh writer, BC translation, case skeleton, OpenFOAM dialects |
| [LBM lattice mesher](Roadmap-LBM-Lattice-Mesher) | Cartesian lattice with node-type stencil and link distances for a Lattice Boltzmann solver |
| [GPU grid generation](Roadmap-GPU-Grid-Generation) | Where the GPU actually helps (elliptic smoothing, large lattices), precision and parity caveats |

## All items

### Sketcher
| Item | Priority | Effort | Status | Page |
|---|---|---|---|---|
| Fillet tool | P1 | M | Planned | [Sketcher](Roadmap-Sketcher-Tools#fillet-tool) |
| Split / trim at intersection (line meets Bezier, arc, spline) | P1 | S–M | Planned | [Sketcher](Roadmap-Sketcher-Tools#split-at-intersection) |
| Copy, paste, duplicate | P1 | S | Planned | [Sketcher](Roadmap-Sketcher-Tools#copy-paste-and-duplicate) |
| Rotate and scale | P1 | S | Planned | [Sketcher](Roadmap-Sketcher-Tools#rotate-and-scale) |
| Chamfer tool | P2 | S | Planned | [Sketcher](Roadmap-Sketcher-Tools#chamfer-tool) |
| Extend tool | P2 | S | Planned | [Sketcher](Roadmap-Sketcher-Tools#extend-tool) |
| DXF import (and export) | P2 | M | Planned | [Sketcher](Roadmap-Sketcher-Tools#dxf-import-and-export) |
| Background image underlay | P2 | M | Planned | [Sketcher](Roadmap-Sketcher-Tools#background-image-underlay) |
| Pattern tool (linear, radial) | P3 | M | Planned | [Sketcher](Roadmap-Sketcher-Tools#pattern-tool) |
| Measure / inspect | P3 | S | Planned | [Sketcher](Roadmap-Sketcher-Tools#measure-and-inspect) |
| Selection filters | P3 | S | Planned | [Sketcher](Roadmap-Sketcher-Tools#selection-filters) |

### Meshing and export
| Item | Priority | Effort | Status | Page |
|---|---|---|---|---|
| Per-block flow states | P1 | S | Planned | [Meshing](Roadmap-Meshing-and-Export#per-block-flow-states) |
| Grid families for convergence studies | P1 | M | Planned | [Meshing](Roadmap-Meshing-and-Export#grid-families-for-convergence-studies) |
| Block partitioning for parallel runs | P1 | S–M | Planned | [Meshing](Roadmap-Meshing-and-Export#block-partitioning-for-parallel-runs) |
| Axisymmetric mode | P2 | S | Planned | [Meshing](Roadmap-Meshing-and-Export#axisymmetric-mode) |
| More quality metrics | P2 | S–M | Planned | [Meshing](Roadmap-Meshing-and-Export#more-quality-metrics) |
| More boundary conditions | P2 | S | Planned | [Meshing](Roadmap-Meshing-and-Export#more-boundary-conditions) |
| Plot3D, SU2, VTK multiblock, CGNS export | P2 | S each (CGNS M) | Planned | [Meshing](Roadmap-Meshing-and-Export#other-export-formats) |
| Mesh statistics panel | P3 | S | Planned | [Meshing](Roadmap-Meshing-and-Export#mesh-statistics-panel) |
| Elliptic smoothing | P3 | M–L | Design | [Meshing](Roadmap-Meshing-and-Export#elliptic-smoothing) |

### Workflow and infrastructure
| Item | Priority | Effort | Status | Page |
|---|---|---|---|---|
| Rust becomes the reference implementation | P1 | M | Planned | [Workflow](Roadmap-Workflow-and-Infrastructure#make-rust-the-reference-implementation) |
| Example projects in the app | P1 | S | Planned | [Workflow](Roadmap-Workflow-and-Infrastructure#example-projects) |
| Autosave and crash recovery | P2 | S | Planned | [Workflow](Roadmap-Workflow-and-Infrastructure#autosave-and-crash-recovery) |
| Signed and verifiable releases | P2 | S | Planned | [Workflow](Roadmap-Workflow-and-Infrastructure#signed-and-verifiable-releases) |
| Documentation and tutorials | P2 | M | Planned | [Workflow](Roadmap-Workflow-and-Infrastructure#documentation-and-tutorials) |
| File format v3 and migrations | P2 | S | Planned | [Workflow](Roadmap-Workflow-and-Infrastructure#file-format-v3) |
| Python bindings to the Rust core | P3 | M | Planned | [Workflow](Roadmap-Workflow-and-Infrastructure#python-bindings-to-the-rust-core) |
| Eilmer-Lua VS Code extension integration | P3 | S–M | Planned | [Workflow](Roadmap-Workflow-and-Infrastructure#eilmer-lua-extension-integration) |
| Update check | P3 | S | Planned | [Workflow](Roadmap-Workflow-and-Infrastructure#update-check) |

### Major features
| Item | Priority | Effort | Status | Page |
|---|---|---|---|---|
| Constraints and parametric object tree | P1 (design) | XL | Design | [Constraints](Roadmap-Constraints-and-Parametric-Tree) |
| meshFoam — OpenFOAM bridge | P2 | XL | Design | [meshFoam](Roadmap-meshFoam) |
| LBM lattice mesher with object stencil | P3 | L | Design | [LBM](Roadmap-LBM-Lattice-Mesher) |
| GPU grid generation ("GPU mesh clustering") | P3 | L–XL | Design | [GPU](Roadmap-GPU-Grid-Generation) |

## A note on cost

Today every feature is built twice: prototyped in Python, frozen as golden files, then ported to
Rust with bit-for-bit numerical parity. That has paid off — the port is exact — but it doubles the
cost of everything on this page, and an iterative constraint solver cannot realistically match
across two implementations to 1e-12. The plan is to **make Rust the reference before the constraint
solver lands** (see [Workflow and infrastructure](Roadmap-Workflow-and-Infrastructure#make-rust-the-reference-implementation)).

<details>
<summary><b>Done (shipped in 0.7.0-pre.1 and earlier)</b></summary>

- Offset tool, including exact joins for connected curves
- Offset → reference toggle; select a curve and press X / Shift+X to change its kind
- Mesher ignores reference lines; separate dash-dot split lines for block interfaces
- Mesh quality check (skewness, aspect ratio, inverted cells) and quality banner
- Refine: Laplace smoothing, AOPatch fallback
- Grid toggle
- New `sim.lua` skeleton; `geometry.lua` renamed to `mesh.lua`
- Native Rust binary and CLI (`emesh`, `emesh-cli`) for Linux, Windows and macOS
- Distance tool: two lines give their distance (parallel) or angle
- Toggle to hide the mesh; hide/show blocks

</details>
