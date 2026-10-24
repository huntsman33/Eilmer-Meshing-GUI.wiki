# Roadmap: Workflow and infrastructure

[← Roadmap](Roadmap)

Changes to how the project is built, tested, released and documented. None of these add a tool to
the toolbar, but several of them decide how fast everything else on the roadmap can move.

---

## Make Rust the reference implementation
**Priority:** P1 · **Effort:** M · **Status:** Planned

**Today:** features are prototyped in Python, frozen as golden files, then ported to Rust, which must
reproduce them to 1e-12 (bit-for-bit on Linux). Reaching that meant emulating CPython's compensated
`hypot`, numpy's pairwise sums, OpenBLAS's Haswell `ddot` kernel, scipy's `brentq` and GEOS's
polygon algorithms (`num.rs`, `poly.rs`).

**Why change:** every feature costs two implementations plus a parity investigation. Iterative
algorithms — the [constraint solver](Roadmap-Constraints-and-Parametric-Tree), elliptic smoothing,
anything with a convergence tolerance — will not match across two implementations to 1e-12 without
heroic effort.

**Plan**
1. Freeze the Python version at the 0.7 feature set (bug fixes only).
2. Make the golden files regression fixtures owned by Rust: regenerate them with the Rust code and
   review diffs in pull requests (a `cargo xtask goldens` command).
3. New features get their golden cases written directly against Rust.
4. Relax the numpy/CPython emulation where it no longer buys anything (keep it where it makes
   generated Lua byte-identical, so old projects still export identically).
5. Keep the Python package for users who script with it — ideally replaced by
   [bindings to the Rust core](#python-bindings-to-the-rust-core) rather than a second implementation.

**Do this before the constraint solver.**

---

## Example projects
**Priority:** P1 · **Effort:** S · **Status:** Planned

The golden corpus already holds well-tested projects: `wk7`, `airfoil_in_box`, `cylinder_ogrid_hole`,
`disc_ogrid`, `layer_flat_plate_graded`, `layer_cylinder_ring`, …

- **File → New from example** with a thumbnail and one-line description for each.
- Ship them inside the binary (they are small JSON files).
- Add a few hypersonics classics as they become possible: double cone, blunt cone, compression ramp,
  axisymmetric nozzle (after [axisymmetric mode](Roadmap-Meshing-and-Export#axisymmetric-mode)).

---

## Autosave and crash recovery
**Priority:** P2 · **Effort:** S · **Status:** Planned

Crash logs are written, but unsaved work is lost.

- Autosave every N seconds (setting) to `.emesh/<project>/autosave.emesh.json`, or to the settings
  folder for unsaved projects.
- On start, offer to restore if an autosave is newer than the project file.
- Keep the undo history out of the autosave; it only needs the document.

---

## Signed and verifiable releases
**Priority:** P2 · **Effort:** S (plus certificate costs) · **Status:** Planned

- macOS: Developer ID signing and notarization, so the app opens without the right-click workaround.
- Windows: code signing with a certificate or a cloud signing service, to stop SmartScreen warnings.
- Publish `SHA256SUMS` with every release, and GitHub build-provenance attestations from the release workflow.

---

## Documentation and tutorials
**Priority:** P2 · **Effort:** M · **Status:** Planned

- Move the long README sections into wiki pages: Sketcher, Blocking, Boundary layers, Quality and
  refinement, Boundary conditions and export, Command line, Project file format.
- Step-by-step tutorials: NACA airfoil in a C-grid, cylinder O-grid with a boundary layer, compression
  ramp with a graded wall layer, axisymmetric nozzle.
- **Screenshots that never go stale:** the app can already render itself in software from a command
  script (`emesh --script`, `examples/shots`). Have CI render every tutorial's screenshots from
  scripts and commit or attach them, so the docs always match the current UI.

---

## File format v3
**Priority:** P2 · **Effort:** S · **Status:** Planned

Several roadmap items add to the project file (parameters, constraints, features, flow-state values,
image underlays, lattice settings).

- Bump to `"version": 3` once, with all the planned additions designed together.
- Write a forward migration (v2 → v3) and keep reading every older version.
- Publish a JSON Schema for `.emesh.json` so other tools (and the VS Code extension) can validate it.

---

## Python bindings to the Rust core
**Priority:** P3 · **Effort:** M · **Status:** Planned

Keep the "Use from Python" workflow without maintaining a second implementation: expose
`emesh-core`, `emesh-lua` and `emesh-mesh` through PyO3 and publish wheels (`pip install emesh`).

```python
import emesh
doc = emesh.Document.load("project.emesh.json")
doc.set_parameter("L", 0.6)        # after the parametric tree lands
grids = doc.preview()              # list of numpy arrays (niv, njv, 3)
doc.export("sims/case1")
```

Useful for optimisation loops and design-of-experiments scripts.

---

## Eilmer-Lua extension integration
**Priority:** P3 · **Effort:** S–M · **Status:** Planned

The Eilmer-Lua VS Code extension already understands Eilmer's Lua API.

- Share one catalogue of BC classes, flow-state fields and their arguments (a JSON file) between the
  extension and the mesher, instead of the hard-coded `BC_CLASSES` table.
- **Open in VS Code** for the exported `sim.lua` / `bcs.lua`.
- Validation of `.emesh.json` in the editor through the published JSON Schema.

---

## Update check
**Priority:** P3 · **Effort:** S · **Status:** Planned

Optional (off by default) check against GitHub releases at start-up, with a link to the new version
and its changelog.
