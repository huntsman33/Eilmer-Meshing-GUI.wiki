# Roadmap: Constraints and parametric object tree

[← Roadmap](Roadmap)

**Priority:** P1 (design now, build for 0.9) · **Effort:** XL · **Status:** Design · *From the feature list*

## Goal

Turn the sketch from "geometry with measurements" into a **parametric model**: geometric relations
that hold while you edit, named parameters that drive dimensions, and a history of operations
(offset, mirror, pattern, fillet, blocking, layers) that replays when anything upstream changes.

Change `L = 0.5 → 0.6` and the ramp gets longer, the fillet stays tangent, the offset follows, the
blocks re-mesh, the boundary layer is re-cut and the BC tags stay where they were.

## Where things stand

- Dimensions (length, angle, two-line distance and angle) are **driving** when edited, but are not
  persistent: they show the current value and follow the geometry. Dragging one line can silently
  change a value that was set earlier.
- Operations (offset, mirror, merge, trim, layers) are applied once; their results are plain curves.
- Blocks already behave like a downstream feature: they follow the sketch, re-mesh, and go red with a
  reason when their region breaks. That mechanism is the foundation for regeneration.

## Scope

### Constraints (v1)

| Constraint | Applies to | Equations |
|---|---|---|
| Coincident | point–point | 2 |
| Point on curve | point–line, point–arc | 1 |
| Horizontal / vertical | line | 1 |
| Parallel / perpendicular | line–line | 1 |
| Tangent | line–arc, arc–arc (at a shared end) | 1 |
| Equal length / equal radius | line–line, arc–arc | 1 |
| Concentric | arc–arc | 2 |
| Midpoint | point–line | 2 |
| Symmetric | two points about a line | 2 |
| Fix | point | 2 |
| Distance, length, angle, radius | existing dimension types (become persistent) | 1 |

Splines and Beziers take part through their control / through points (coincident, fix, point-on-curve,
tangency at an end via the end derivative); constraints *on the curve's interior shape* are out of scope.

### Parameters and expressions

- A parameter table: `L = 0.5`, `theta = 7 deg`, `Rn = L/50`, `delta = 2*Rn`.
- Any dimension value, offset distance, fillet radius, pattern count, cell count or first-cell height
  can be an expression of parameters. Units follow the existing unit system; the project stays in metres.

### Feature tree

A panel listing the model's history, in order:

```
Parameters
Sketch            (curves + constraints)
├─ Mirror  f1     inputs: c1, c2   axis: x
├─ Offset  f2     inputs: c1       distance: delta
├─ Fillet  f3     corner: c4/c5    radius: Rn
Blocking          (regions → blocks, sub-divisions)
Boundary layers   bl1 on walls …
Boundary conditions
```

Selecting a feature highlights its outputs; double-clicking edits it; suppressing it hides its
outputs and everything that depends on them.

## Design

### Solver

- **Unknowns:** point coordinates (line ends, arc ends and centres, control points).
  Arc radius is implicit (equal-distance equation between centre and ends).
- **Method:** Newton's method with Levenberg–Marquardt damping on the residual vector. For
  under-constrained sketches, solve the minimum-change problem (least squares on displacement from
  the current positions), so unconstrained geometry stays where it is.
- **Decomposition:** split the constraint graph into connected components and solve each separately;
  sketches here are tens to a few hundred entities, so dense linear algebra per component is fine.
- **Dragging:** the dragged point gets a soft "be here" constraint; solve every frame from the
  previous solution (avoids branch flips, e.g. a tangent arc jumping to the other side).
- **Degrees of freedom:** rank of the Jacobian (SVD) per component. Colour curves by state, as NX does:
  under-constrained, fully constrained, over-constrained. Show the remaining DOF count in the status bar.
- **Conflicts:** if the system is rank-deficient with a non-zero residual, find a minimal conflicting
  set and highlight it instead of moving anything.
- **Eilmer arc limit:** a solve can push an arc past 180°. Either split it automatically after the solve
  or add an inequality on the sweep; decide during prototyping.
- **Prior art:** SolveSpace's solver (`libslvs`, GPLv3 — compatible with this project's GPLv3 licence)
  and FreeCAD's PlaneGCS are good references or candidates for binding. A small Rust solver on
  `nalgebra` is also realistic at this problem size and avoids a C/C++ build dependency.

### Persistent naming

The hard part of any feature tree: when a feature regenerates, its outputs must keep their ids so
that everything downstream (constraints, dimensions, BC tags, blocks, layers) still points at the right curve.

- Each feature records its output ids in order. Regeneration reuses them in the same order.
- When the number of outputs changes (pattern count 4 → 6), new outputs get deterministic ids
  (`f2#5`, `f2#6`); removed ones are deleted, and anything that referenced them goes stale and is
  reported, using the existing red-block / status-bar mechanism.
- Blocks keep referring to curves by id; their region loops are re-resolved after regeneration.

### Data model (file format v3)

```json
{
  "version": 3,
  "parameters": { "L": "0.5", "theta": "7 deg", "Rn": "L/50" },
  "curves": [ ... ],
  "constraints": [
    { "id": "k1", "type": "coincident", "a": ["c3", "end"], "b": ["c4", "start"] },
    { "id": "k2", "type": "horizontal", "a": "c3" },
    { "id": "k3", "type": "tangent", "a": "c4", "b": "c5" }
  ],
  "dimensions": [
    { "id": "dim1", "kind": "length", "curve": "c3", "offset": 0.2, "value": "L" }
  ],
  "features": [
    { "id": "f1", "op": "mirror", "inputs": ["c1", "c2"], "axis": "x", "outputs": ["c7", "c8"] },
    { "id": "f2", "op": "offset", "inputs": ["c1"], "distance": "delta", "side": "left", "outputs": ["c9"] }
  ],
  "blocks": [ ... ], "bcs": { ... }, "layers": [ ... ]
}
```

Existing v2 dimensions migrate as dimensions with a fixed numeric `value`; existing curves become
the base sketch with no features.

### Command line and sweeps

```
emesh export project.emesh.json sims/run1 --set L=0.6 --set theta=9deg
emesh sweep  project.emesh.json sims/     --param L=0.4:0.6:5 --param theta=5,7,9
```

`sweep` writes one Eilmer case per combination plus an index file — the basis for design studies
and optimisation loops (and, with [Python bindings](Roadmap-Workflow-and-Infrastructure#python-bindings-to-the-rust-core), scripted ones).

## Phases

| Phase | Content | Effort | Value on its own |
|---|---|---|---|
| **A** | Parameters + expressions; existing dimensions become persistent driving constraints; `--set` on the CLI | M | High — parametric studies without a full solver |
| **B** | Geometric constraints, solver, DOF colouring, conflict reporting | L | NX-style sketching |
| **C** | Feature tree for mirror, offset, fillet, chamfer, pattern; persistent naming | L | Edits propagate through operations |
| **D** | Blocking, sub-division and layers as features; `emesh sweep` | M | Whole-pipeline regeneration |

## Prerequisites

- [Rust as the reference implementation](Roadmap-Workflow-and-Infrastructure#make-rust-the-reference-implementation):
  an iterative solver cannot be kept at 1e-12 parity with a Python twin.
- [File format v3](Roadmap-Workflow-and-Infrastructure#file-format-v3), designed together with the other planned additions.

## Risks and open questions

- **Robustness:** Newton solvers flip between solution branches on large edits. Mitigate with small
  steps, solving from the previous state, and refusing (not jumping) when the solve fails.
- **Live meshing cost:** solving + re-blocking + preview on every drag frame. Debounce the Eilmer run
  as now; keep the preview on the fast path.
- **Auto-constraints:** should drawing infer horizontal/vertical/coincident/tangent from snaps (as NX and
  SolveSpace do)? Probably yes, with a toggle.
- **Undo:** an undo step must cover a whole solve, not each moved point.
- **Imported geometry** (point files, DXF): unconstrained by default, with a "fix all" action.

## Testing

- Unit tests per constraint type: residuals and Jacobians against finite differences.
- Golden cases: a constrained sketch, a parameter change, and the expected geometry and `mesh.lua`.
- DOF counts for known sketches (fully constrained rectangle = 0, free line = 4).
- Regeneration tests: change a parameter, check every downstream id still resolves.
