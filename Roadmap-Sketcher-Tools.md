# Roadmap: Sketcher tools

[← Roadmap](Roadmap)

Smaller additions to the sketcher. Each one should land with golden "ops" cases
(`golden/expected/ops/*.json`) like the existing offset, trim and mirror operations.

Common rules for every new editing tool:
- New curves keep the **kind** (solid, split, reference) of their source; BC tags follow the rules
  given per tool.
- Arcs must stay under 180° (Eilmer's `Arc`); anything longer is split into pieces, as the circle
  and arc tools already do.
- Blocks follow the sketch. If an edit changes a region's corners, the affected blocks are re-blocked
  or shown red with the reason, through the existing stale-block mechanism.
- Typed input works as elsewhere (`x, y`, `@dx, dy`, `@L<deg`, single values) in the current display units.

---

## Fillet tool
**Priority:** P1 · **Effort:** M · **Status:** Planned · *From the feature list*

Replace the corner between two curves with a tangent arc of a given radius.

**Interaction**
1. Fillet tool (proposed key: **I**; Ctrl+I stays point import).
2. Click two curves that share an endpoint — or two lines that would meet if extended.
3. Type the radius (or drag to set it, with a live preview). Enter applies.
4. Option: select a closed profile and fillet **all** its corners with one radius.

**Geometry**
- *Line–line:* with interior angle θ between the lines, the tangent points sit `r / tan(θ/2)` from
  the vertex along each line, and the centre lies on the bisector at `r / sin(θ/2)`.
  The arc sweep is `π − θ`, so it is always under 180° and stays one Eilmer `Arc`.
- *Line–arc and arc–arc:* the centre is where the two curves offset by `r` (towards the corner)
  intersect. The offset module already makes exact offsets of lines (lines) and arcs (concentric
  arcs), and `geom::intersect` finds where they cross — so this is mostly assembly. Tangent points
  are the projections of the centre onto each curve.
- *Bezier / spline:* defer. A numerical version (offset-curve intersection by Newton iteration on the
  curve parameters) can come later.

**Edge cases**
- Radius too large (a tangent point would fall beyond a curve's far end): refuse with a message,
  like `offset_too_far`.
- Parallel lines: no fillet.
- **BC tags:** if both curves have the same tag, the arc gets it; otherwise it stays untagged and is
  selected afterwards so the user can tag it.
- **Dimensions** on the trimmed curves are kept if their reference still exists (a length dimension
  now measures the shorter line) or removed otherwise.
- **Block corners:** filleting a block corner removes the sharp corner the Block tool picks. The
  block's corners move to the two tangent points (useful for rounded leading edges); if that leaves
  fewer than four candidate corners, the block goes red with an explanation.

**Golden ops:** `fillet_line_line`, `fillet_line_arc`, `fillet_arc_arc`, `fillet_profile`, `fillet_too_big`.

---

## Chamfer tool
**Priority:** P2 · **Effort:** S · **Status:** Planned · *From the feature list*

Replace a corner with a straight line. Same selection as the fillet tool; shares its trimming code,
so build it straight after the fillet.

- Modes: **distance–distance** (`d1, d2` along each curve) and **distance–angle**.
- Lines first; arcs by trimming at an arc-length distance from the shared end.
- BC tag rules as for the fillet.

---

## Split at intersection
**Priority:** P1 · **Effort:** S–M · **Status:** Planned · *From the feature list ("trim tool for line meets Bezier or arc splits the line")*

Where a curve meets another, cut it into separate entities at the crossing point, so each piece can
be tagged, dimensioned, merged or used as a block corner on its own.

**Interaction**
- **Split** tool (proposed key: **W**; Shift+Q is already cell quality): click a curve near a crossing to split it there, or
  select curves and press Enter to split them at *all* their intersections.
- **Quick trim** (Q) keeps working as now; it uses the same splitting internally.

**Geometry** — `geom::intersect` already returns the crossing parameters on both curves, so the
work is in making exact pieces:
| Curve | Split into |
|---|---|
| Line | two lines |
| Arc | two arcs about the same centre |
| Spline | two curves with the same points over `[t0, t*]` and `[t*, t1]` (written as `SubRangedPath`, already supported for trimmed splines) |
| Bezier | two exact Beziers by de Casteljau subdivision at `t*` |

Note that Eilmer's Bezier parameter is the same `t` the sketch uses, so the pieces reproduce the
original curve exactly. Both pieces keep the original's kind and BC tag.

**Golden ops:** `split_line_by_bezier`, `split_arc_by_line`, `split_spline_by_arc`, `split_bezier_by_line`, `split_all`.

---

## Pattern tool
**Priority:** P3 · **Effort:** M · **Status:** Planned · *From the feature list*

Make repeated copies of selected curves.

- **Linear:** count and spacing along a direction (typed `dx, dy`, or pick a line), or count and total length.
- **Radial:** count and total angle about a centre point (snaps to arc centres).
- Copies keep kind and BC tag. Coincident endpoints between neighbouring copies are merged so the
  topology sees connected curves.
- Uses: turbine and compressor cascades, fin and rib arrays, multi-element intakes, repeated injector ports.

**Recommendation:** build this *after* the [parametric tree](Roadmap-Constraints-and-Parametric-Tree),
or at least store a pattern as a recorded operation (source ids, count, spacing) rather than as plain
copies — otherwise changing the count means deleting and redoing the pattern.

---

## Copy, paste and duplicate
**Priority:** P1 · **Effort:** S · **Status:** Planned · *Suggested*

There is currently no clipboard for sketch objects.

- Ctrl+C / Ctrl+V / Ctrl+D (duplicate in place, then move).
- Paste attaches the copy to the cursor; typing `@dx, dy` places it exactly.
- Copies get new ids; kind and BC tag are kept; dimensions whose curves are all copied come along.
- Copying to the system clipboard as JSON (a fragment of `.emesh.json`) lets geometry move between projects.
- Watch for the same windowing-layer issue as Ctrl+X: copy/paste keys can arrive as Copy/Paste
  events rather than key presses.

---

## Rotate and scale
**Priority:** P1 · **Effort:** S · **Status:** Planned · *Suggested*

- **Rotate:** click objects, pick a centre, type an angle (or drag). Option to keep the original
  (rotated copy).
- **Scale:** uniform factor about a picked point. Arcs stay arcs under rotation and uniform scaling;
  non-uniform scaling is not offered (it would turn arcs into ellipses).
- Main uses: changing the angle of attack of an imported airfoil after import (today it can only be
  set in the import dialog), scaling a non-dimensional geometry to a test model size.

---

## Extend tool
**Priority:** P2 · **Effort:** S · **Status:** Planned · *Suggested*

The opposite of trim: click near the end of a line or arc to extend it to the next curve it would hit.
Lines extend straight; arcs extend along their circle (splitting if past 180°).

---

## DXF import and export
**Priority:** P2 · **Effort:** M · **Status:** Planned · *Suggested*

Bring 2D geometry from CAD instead of redrawing it.

- Entities: `LINE`, `ARC`, `CIRCLE` (as four quarter arcs), `LWPOLYLINE`/`POLYLINE` (bulge values become
  arcs), `SPLINE` (NURBS: fit to an interpolating spline through sampled points, with a tolerance
  setting), `POINT` (construction points).
- Units from the header (`$INSUNITS`) with an override and a scale field, like the point-file import dialog.
- Layers in the DXF can map to curve kinds (e.g. a layer named `split` → split lines).
- Export the sketch back to DXF for drawings and CAD.

---

## Background image underlay
**Priority:** P2 · **Effort:** M · **Status:** Planned · *Suggested*

Trace geometry from a figure in a paper, a schematic or a photo of a test article.

- Import PNG/JPG; calibrate by clicking two points and typing the distance between them; optional rotation.
- Adjustable opacity, lock, hide; drawn behind everything.
- Stored in the project as a path relative to the project file plus the calibration transform.

---

## Measure and inspect
**Priority:** P3 · **Effort:** S · **Status:** Planned · *Suggested*

Read values without adding a dimension: point-to-point and point-to-curve distance, curve length,
region area and centroid, minimum gap between two curves (handy for throat heights and area ratios).

---

## Selection filters
**Priority:** P3 · **Effort:** S · **Status:** Planned · *Suggested*

- Filter by kind (solid / split / reference), curve type, or BC tag.
- Select a connected chain of curves in one action.
- "Select all with this tag" from the BC legend.
