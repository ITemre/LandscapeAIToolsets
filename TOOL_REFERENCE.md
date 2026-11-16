# Landscape AI Toolsets: tool reference

Operation names and descriptions below are taken from the plugin source (version 1.0.1). Query `describe_toolsets` for the exact runtime schema, required fields and defaults. C++ metadata can alter wire names; use the runtime schema. Python toolset names retain their module and class names.

## LandscapeTools

### `check_landscape`

```text

```

Checks whether the open level is ready for landscape edits, without changing anything:
a Landscape is loaded, its height readback works, Play-In-Editor is not running, and which
patch edit layer and paint layers exist. Call it first and fix the listed issues.

Returns:
    ready plus the blocking issues and hints.

### `select_landscape`

```text
label: str
```

Chooses which Landscape the tools work on when the level holds several.

Args:
    label: Actor label of a loaded Landscape, as shown in the outliner. Empty selects the
        first loaded Landscape again.

Returns:
    The selected landscape, like get_landscape_info.

### `get_landscape_info`

```text

```

Returns extent, height range, material, paint layers and edit layers of the landscape.

### `list_edits`

```text

```

Lists the edits of this toolset that are loaded in the level, oldest first, so earlier
edits can be undone after a restart.

Returns:
    One entry per height or paint patch actor.

### `sample_heights`

```text
points: list[unreal.Vector2D]
```

Returns the landscape world Z in cm at each (x, y) position, bilinearly interpolated.
Positions off the loaded landscape return the landscape base Z (get_landscape_info base_z).
Points far apart are read tile by tile, so they may lie anywhere on a large landscape.

### `edit_heights`

```text
ops: list[TerrainOp]
```

Applies height edits in order on one shared region and lays the result over the landscape
as a new height patch actor (outliner folder GroundHeight). Batch related edits in one
call: each call exports the heightmap and adds one patch.

Args:
    ops: The edits, applied in list order.

Returns:
    The touched region and the largest raise and lowering in cm.

### `paint_layers`

```text
ops: list[PaintOp]
```

Paints landscape layers with a new weight patch actor (outliner folder GroundPaint).
The engine blends the strokes with the existing paint and keeps the weights normalized, so
to remove a layer from an area paint another layer over it, or undo the stroke.

Args:
    ops: The strokes. Strokes of one layer are merged by maximum.

Returns:
    The patch extent and the number of mask texels written.

### `auto_paint`

```text
rules: list[PaintRule], region: unreal.Box2D, concavity_radius: float
```

Paints layers over a whole area by rules on slope, height and concavity, in one
undoable paint patch: rock on steep slopes, snow above a height, gravel in gullies, grass
everywhere else. Later rules lie on top of earlier ones, so list the base layer first and
the specific ones after it. The terrain is analysed as it is now, edits included; run it
again after sculpting (undo the old auto paint first).

Args:
    rules: The rules, base layer first. A rule without any range covers the whole region.
    region: World rectangle to paint (min and max x, y in cm). All 0 paints the whole
        loaded landscape. The paint grid has at most 1024 texels per side and texels
        no finer than the landscape cells: a 1 km area gets 1 m texels, larger areas
        coarser ones, so paint large worlds region by region for detail.
    concavity_radius: Distance in cm over which concavity compares the ground with its
        surroundings, for example 800. Unused when no rule has a concavity range.

Returns:
    The paint edit, its texel size and the share of the region each layer covers.

### `corridor_from_spline`

```text
actor_label: str, half_width: float, falloff: float, crown: float, follow_terrain: bool, depth: float, paint_layer: str, paint_half_width: float, paint_falloff: float
```

Cuts a road, path, river bed or trench along a spline actor that is placed in the level,
and optionally paints a layer along it. The cut is one height patch and the paint one
paint patch, each undoable on its own.

Args:
    actor_label: Outliner label of an actor with a spline component, such as a Blueprint
        road spline or any actor with a Spline component.
    half_width: Flat half width of the corridor in cm.
    falloff: Width in cm of the slope back to the existing terrain.
    crown: Extra cm at the centre line, for road camber. 0 for flat.
    follow_terrain: True: the centre line follows the ground under the spline, smoothed
        so bumps are levelled. False: it follows the spline's own height.
    depth: cm the centre line is lowered below that height, for example 150 for a river
        bed or 0 for a road.
    paint_layer: Paint layer for the corridor surface, empty for no paint.
    paint_half_width: Half width of the paint in cm; 0 uses half_width.
    paint_falloff: Soft edge of the paint in cm.

Returns:
    The height edit, the paint edit id and the spline length.

### `export_heightmap`

```text
file_path: str, region: unreal.Box2D
```

Writes the current landscape heights, edits included, to a 16-bit heightmap file for
tools such as Gaea, World Machine, Houdini or an image editor, or as a backup. The values
use the landscape's own encoding, so the file imports back into Unreal 1:1.

Args:
    file_path: Absolute path of a new .png (16-bit greyscale) or .r16 / .raw (16-bit little
        endian) file. An existing file is never replaced.
    region: World rectangle to export; all 0 exports the whole loaded landscape (up to
        2049 x 2049 samples, so a whole 2017 x 2017 landscape; export larger ones region by region).

Returns:
    The file, its size in samples and the numbers to place it again.

### `snap_actors_to_landscape`

```text
actor_labels: list[str], align_to_normal: bool, offset: float
```

Puts actors onto the landscape surface: rocks, props, trees and buildings placed by
hand or by an agent, after the ground under them was sculpted. Only the pivot height
changes, plus the tilt when aligning. One undo step in the editor.

Args:
    actor_labels: Outliner labels of the actors. Empty uses the actors selected in the editor.
    align_to_normal: Tilt each actor so its up axis follows the ground, keeping its yaw.
    offset: cm added above the surface; negative sinks the actors in.

Returns:
    One entry per actor with its new height and how far it moved.

### `analyze_terrain`

```text
region: unreal.Box2D, concavity_radius: float
```

Measures the terrain of a region without changing anything: height range and
percentiles, slope distribution, concavity, and a suggested auto_paint rule set built from
the landscape's paint layer names (grass/ground as base, gravel/sand in gullies, rock on
steep slopes, snow on the highest ground). Call it before auto_paint instead of guessing
ranges; pass suggested_rules on unchanged or adjust them.

Args:
    region: World rectangle (min and max x, y in cm); all 0 analyses the whole loaded
        landscape. Analysed at up to 512 samples per side.
    concavity_radius: cm over which gullies and ridges are measured, for example 800; 0
        skips concavity (and the gully rule).

Returns:
    The statistics and the suggested rules.

### `find_build_sites`

```text
size_x: float, size_y: float, max_slope: float, count: int, min_spacing: float, region: unreal.Box2D
```

Finds the flattest spots for a footprint, such as a house, camp, parking lot or
arena, best first: no ground under the footprint steeper than max_slope, ranked by how
much the ground varies under it (the earth a level pad has to move); equally flat sites
come nearest the middle of the region first. Read-only. Follow up
with level_under_actors once something is placed there, or flatten_polygon.

Args:
    size_x: Footprint size along world X in cm.
    size_y: Footprint size along world Y in cm.
    max_slope: Steepest ground allowed under the footprint, degrees, for example 12.
    count: How many sites to return at most (1..100).
    min_spacing: Minimum distance between the returned site centres in cm; 0 allows
        overlapping sites.
    region: World rectangle to search; all 0 searches the whole loaded landscape. Analysed
        at up to 1024 samples per side with about four samples across the footprint, so a
        small footprint needs a region of at most about 250 times its shorter side.

Returns:
    The sites, flattest first. Empty when nothing qualifies.

### `level_under_actors`

```text
actor_labels: list[str], padding: float, falloff: float, height_offset: float
```

Levels the ground under placed actors such as houses, tents, towers or props: a flat
pad the size of each actor's footprint (turned with the actor) at the height of its lowest
point, blending back into the terrain. All pads are one undoable height edit. Use it after
placing buildings on a slope, then snap_actors_to_landscape for small props around them.

Args:
    actor_labels: Outliner labels of the actors. Empty uses the actors selected in the editor.
    padding: cm the pad reaches beyond the footprint on each side, for example 100.
    falloff: Width in cm of the slope back to the existing terrain, for example 400.
    height_offset: cm added to the pad height; negative sinks the pad below the actor's
        lowest point (for example -5 so no gap shows at the foundation).

Returns:
    The height edit and the pad of each actor.

### `import_heightmap`

```text
file_path: str, origin: unreal.Vector2D, cell_size: float, min_z: float, max_z: float, mode: str, falloff: float, raw_width: int
```

Lays a heightmap file onto the landscape as one undoable height patch: terrain made or
eroded in Gaea, World Machine, Houdini or an image editor, a heightmap from
export_heightmap after outside work, or a stamp such as a crater or mountain. The
landscape itself is not reimported; undo_edit removes the import again.

Args:
    file_path: Absolute path of a .png (8 or 16 bit, greyscale or RGB, first channel used)
        or a .r16 / .raw (16-bit little endian) file.
    origin: World x, y in cm where the first sample (top-left of the image) is placed.
        For a file from export_heightmap use its min_x, min_y.
    cell_size: cm between samples; 0 uses the landscape cell size (export_heightmap's
        cell_size). Other values scale the file up or down.
    min_z: World Z in cm for the value 0 in the file.
    max_z: World Z in cm for the value 65535. Both 0: the file uses this landscape's own
        encoding, as export_heightmap writes it (1:1 round trip).
    mode: replace (set the heights), max (only raise: stamps hills), min (only lower:
        stamps craters and lakes).
    falloff: cm at the edge of the file over which it blends into the existing terrain.
    raw_width: Samples per row of a .r16/.raw file; 0 for a square file. Unused for PNG.

Returns:
    The height edit and the size of the file in samples.

### `undo_edit`

```text
edit_id: str
```

Reverts one earlier edit by deleting its patch actor: an edit_heights, paint_layers or
auto_paint call, a spline corridor (its height and paint ids separately), level pads or a
heightmap import. Later edits in the same area stay as they are. list_edits shows the
ids that are loaded.

Args:
    edit_id: EditResult.edit_id of the edit to revert.

Returns:
    1 when the patch was removed. For a height edit from before heights were patches, the
    number of cells restored (as a new patch over that region).

### `save_landscape`

```text

```

Saves the landscape actors and ground patches that have unsaved changes.

Returns:
    Package names that were saved.
