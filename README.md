# ScaleAtlasBerth

[配布ZIPをダウンロード](./ScaleAtlasBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

An offline QGIS print-layout authoring planner. Choose the smallest shared
set of scale denominators across rotated map panels, subject to asymmetric
safe margins, permitted scale bounds, and individually locked scale/center
settings. Preserve as much preferred scale and preferred center as possible.
A crop optimized without rotation or asymmetric margins can silently cut
the target. The tool solves the paper-frame constraints exactly first and
then checks actual QGIS coordinates and exported ink.

## Quick start
Python 3.10+ standard library for the mathematical planner.
Native proof: Linux system Python (/usr/bin/python3) with PyQGIS, Pillow
and NumPy; the driving Python also needs Pillow, NumPy and PyMuPDF. Tested
QGIS 3.40.6-Bratislava. No web basemaps, remote plugins, personal or
geographic data, paid services or accounts.

    python3 scaleatlas.py examples/00_SurveyPanels.json plan.json
    python3 native.py run examples/00_SurveyPanels.json new-proof

The first outputs a CANDIDATE_NEEDS_NATIVE plan or HOLD_GEOMETRY. The
second creates a new output directory with a case subfolder. Only
NATIVE_APPROVED in receipt.json is an approved result. Approved cases
contain atlas.qgz and editable GeoPackage polygon layers, relative paths,
one QGIS print layout for each specified panel, and render/ PNG/PDF.
Open atlas.qgz in QGIS and use Project → Layouts to edit/export.
Keep the QGZ and its sibling GeoPackages together. This is a layout-series
authoring aid, not a replacement for arbitrary QGIS atlas expressions
or an importer of existing projects. All data are synthetic. Missing
receipt/HOLD is not approval and held cases expose only plan/receipt.
The native runner never overwrites an existing case folder.

Main SurveyPanels: 6 maps, 5 distinct preferred scales to 3 selected
scales (750, 1000, 1500). The first panel's scale is locked at 750.
A rotated panel shifts its center just enough to fit the non-symmetric
safe frame. Red solid polygon is the target, dashed blue outline is the
geometric safe zone. The PDF/PNG label shows actual selected denominator.

## Input JSON
See examples/*.json. title short ASCII ID; scales array 1–15 distinct
integer denominators [100,100000]; pages array 1–32:
- id: unique short ASCII label.
- polygon: 3–16 integer XY vertices in projected metre units, coordinates
  [-20000,20000], strictly convex CCW in listed order. No holes or line/
  point geometries. A caller may manually supply a convex hull as target.
- size: map item width/height mm 30–220. margins: left, top, right,
  bottom integer mm 1–80, leaving positive inside dimensions.
- rotation: index 0..8 in scaleatlas.ROT, representing exact rational
  cosine/sine of a clockwise QGIS display angle: 0, ~36.87, ~53.13, 90,
  180, ~-36.87, -90, ~143.13, ~-126.87 degrees.
- center: preferred projected XY integer position. lock_center true
  prohibits any movement. preferred: preferred scale denominator.
  lock_scale true requires exactly preferred. min_scale/max_scale:
  allowed denominator range (smaller denominator means zoomed in).

EPSG:3857 is used as a mathematical projected CRS solely with invented
coordinates. The metre-per-mm relation is a projected coordinate scale,
not geodesic distance anywhere on Earth, and no map location should be
inferred. Neither reprojection nor real-world CRS accuracy is tested.
Only static independent print layouts, no labels associated with target
features, dynamic styles, scale bars, stroke-width/marker clearance,
curved surfaces or arbitrary layer/CRS import. Target polygons have no
outline. The map page title, selected scale and orientation are labels.

## Exact fit and optimization
For rational cos c, sin s, project the XY geometry into
u=c*x+s*y and v=-s*x+c*y. For a scale denominator k, projected metres
per paper mm = k/1000. For map center (U,V) in rotated coordinates:
paper x=(u-U)/(k/1000)+width/2;
paper y=(V-v)/(k/1000)+height/2.
Each margin contributes a center half-plane; extrema yield an axis-aligned
permitted rectangle for the rotated center. Choose its nearest point to
the preferred center by independent clamping (orthogonal rotation
preserves Euclidean distance). Fixed centers must already lie inside.
The model uses exact Fraction arithmetic, including movement² and center
intervals; see plan.json for rational paper positions and guard.

QGIS 3.40.6 serializes oblique rotation to six significant digits, so
the adapter uses the serialized angle explicitly. For any non-axis
rational rotation the planner adds a conservative 0.01 mm buffer to
each specified margin. Since paper points are inside a ≤220 mm frame,
this covers the tiny angle quantization in this restricted model.
It may reject an otherwise tight oblique case. Axis rotations need
no extra buffer. Actual native paper coordinates, including saved/reopened
QGZ, must agree with the ideal within 0.001 mm, with actual geometric
clearance nonnegative except 0.000001 mm numerical tolerance.
The actual export's red-pixel bbox and area are independently probed
with an antialias allowance of 2.1 px (QGIS PNG), 3.2 px (PDF raster)
and perimeter-dependent area allowance at 144 dpi. A geometry fit
can still be held when the conservative raster witness fails.

Enumerate scale subsets in increasing size (locked scales mandatory).
For each page choose feasible scale in subset minimizing absolute
preferred denominator difference, then squared world-coordinate center
movement, then scale. Global objective: minimum distinct scales,
minimum sum denominator deviations, minimum sum movement², then
lexicographic page scales and roster. Optimum is only in the declared
finite scale list and exact guarded layout model, not arbitrary scales,
paper/view rotations or general cartographic design.

## Verified
Independent oracle uses world-coordinate half-planes, boundary projections
and pairwise line intersections, plus brute per-page scale assignments.
640 cases, 6,552 page-scale trials, 6,452 complete assignments, 379 held;
all 35 fixture cases independently checked. QGIS 3.40.6: 35 sets, 17
approved, 15 geometric holds, 3 conservative native raster holds.
59 successful layouts, 235 polygon vertices, total 44 preferred distinct
denominators (sum by set) to 19 selected.
Maximum native paper coordinate delta 0.000080031 mm; PNG bbox residual
2.06 px, PDF raster bbox residual 2.730667 px. All approved QGZs saved
with relative GeoPackage paths and reopened; native PNG RGB witnesses
and independent PyMuPDF-rasterized PDF/label witnesses match.
Wrong center and omitted rotation controls yield native safe-frame
violations of 38.166667 mm and 16 mm respectively, HOLD. The three
native holds have geometric candidates but exceed the strict image
bbox allowance (no claim of true geometric clipping); no held project
is distributed. No actual print, ground surveying, other QGIS versions,
external map data or performance claims.

    python3 tests/oracle.py
    bash tests/verify_release.sh /path/to/new-proof-folder

All plans/receipts and approved editable projects/layers/PDF/PNG are included.
Native project and GeoPackage file metadata may differ on regeneration;
archive files are hash-pinned and reopened in a new directory, and
semantic raster/geometry receipts replayed. Linux proof only; resulting
ordinary QGIS projects can be inspected with installed QGIS on compatible
platforms, not separately tested on Windows. Original software MIT.
