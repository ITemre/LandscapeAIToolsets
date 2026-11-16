# Data types

These fields come from the plugin source (version 1.0.1). Query `describe_toolsets` for the complete wire schema, including required fields and engine-reflected types.

## LandscapeInfo

Extent and calibration of the selected landscape. All lengths in cm.

| Field | Python declaration |
| --- | --- |
| `landscape` | `unreal.uproperty(str, meta={'ToolTip': 'Actor label of the Landscape the tools work on.'})` |
| `landscape_count` | `unreal.uproperty(int, meta={'ToolTip': 'Loaded Landscape actors in the level. Use select_landscape when more than one.'})` |
| `min_x` | `unreal.uproperty(float)` |
| `min_y` | `unreal.uproperty(float)` |
| `max_x` | `unreal.uproperty(float)` |
| `max_y` | `unreal.uproperty(float)` |
| `cell_size` | `unreal.uproperty(float, meta={'ToolTip': 'Distance between height samples.'})` |
| `base_z` | `unreal.uproperty(float, meta={'ToolTip': 'World Z of a texel at the landscape\'s zero height.'})` |
| `min_z` | `unreal.uproperty(float, meta={'ToolTip': 'Lowest world Z the heightmap can store.'})` |
| `max_z` | `unreal.uproperty(float, meta={'ToolTip': 'Highest world Z the heightmap can store.'})` |
| `proxy_count` | `unreal.uproperty(int, meta={'ToolTip': 'Loaded proxies of this landscape (World Partition cells).'})` |
| `material` | `unreal.uproperty(str)` |
| `paint_layers` | `unreal.uproperty(unreal.Array(str))` |
| `patch_layer` | `unreal.uproperty(str, meta={'ToolTip': 'Landscape Patch edit layer the edits go to. Empty until the first edit creates one.'})` |
| `edit_layers` | `unreal.uproperty(unreal.Array(str), meta={'ToolTip': 'All edit layers as "name (class)", in layer order.'})` |

## LandscapeCheck

Result of check_landscape: whether the level is ready for edits, and what to fix if not.

| Field | Python declaration |
| --- | --- |
| `ready` | `unreal.uproperty(bool, meta={'ToolTip': 'True when edits can run right away.'})` |
| `landscape` | `unreal.uproperty(str)` |
| `landscape_count` | `unreal.uproperty(int)` |
| `proxy_count` | `unreal.uproperty(int)` |
| `patch_layer` | `unreal.uproperty(str, meta={'ToolTip': 'Existing Landscape Patch edit layer, or empty when the first edit will create one.'})` |
| `paint_layers` | `unreal.uproperty(unreal.Array(str))` |
| `readback_ready` | `unreal.uproperty(bool, meta={'ToolTip': 'A height read at the landscape centre returned real data.'})` |
| `play_in_editor` | `unreal.uproperty(bool, meta={'ToolTip': 'True while Play-In-Editor runs; edits are refused then.'})` |
| `edits` | `unreal.uproperty(int, meta={'ToolTip': 'Patch actors of this toolset in the level, see list_edits.'})` |
| `issues` | `unreal.uproperty(unreal.Array(str), meta={'ToolTip': 'Blocking problems. Empty when ready.'})` |
| `notes` | `unreal.uproperty(unreal.Array(str), meta={'ToolTip': 'Non-blocking hints.'})` |

## EditInfo

One edit of this toolset that is loaded in the level: a height or paint patch actor.

| Field | Python declaration |
| --- | --- |
| `edit_id` | `unreal.uproperty(str, meta={'ToolTip': 'Pass to undo_edit.'})` |
| `kind` | `unreal.uproperty(str, meta={'ToolTip': 'height or paint.'})` |
| `actor` | `unreal.uproperty(str, meta={'ToolTip': 'Actor label in the outliner.'})` |
| `layer` | `unreal.uproperty(str, meta={'ToolTip': 'Edit layer the patch is bound to; "-Null-" means unbound.'})` |
| `priority` | `unreal.uproperty(float, meta={'ToolTip': 'Higher applies later (on top).'})` |
| `min_x` | `unreal.uproperty(float)` |
| `min_y` | `unreal.uproperty(float)` |
| `max_x` | `unreal.uproperty(float)` |
| `max_y` | `unreal.uproperty(float)` |

## TerrainOp

One height edit. `kind` selects which of the other fields are used:
flatten_polygon: points (x, y of the outline), height, falloff.
flatten_circle: points[0] centre, radius, height, falloff.
corridor: points (x, y, z centre line, z interpolated along it), half_width, falloff, crown.
raise: points[0] centre, radius, amount (cm added at the centre, dome falloff).
smooth: points[0] centre, radius, iterations.
noise: points[0] centre, radius, amount (+- cm), wavelength, seed.
terrace: points[0] centre, radius, amount (step height in cm), falloff. Flat shelves with steep risers.
erode: points[0] centre, radius, iterations (default 20), amount (talus angle in degrees, 0 means 35).
    Thermal erosion: rounds crests and lets scree settle at the foot of slopes steeper than the angle.

| Field | Python declaration |
| --- | --- |
| `kind` | `unreal.uproperty(str)` |
| `points` | `unreal.uproperty(unreal.Array(unreal.Vector))` |
| `height` | `unreal.uproperty(float, meta={'ToolTip': 'Target world Z in cm.'})` |
| `radius` | `unreal.uproperty(float)` |
| `half_width` | `unreal.uproperty(float, meta={'ToolTip': 'Flat half width of a corridor.'})` |
| `falloff` | `unreal.uproperty(float, meta={'ToolTip': 'Width of the blend back to the existing terrain.'})` |
| `crown` | `unreal.uproperty(float, meta={'ToolTip': 'Extra cm at the corridor centre, for road camber.'})` |
| `amount` | `unreal.uproperty(float)` |
| `wavelength` | `unreal.uproperty(float)` |
| `seed` | `unreal.uproperty(int)` |
| `iterations` | `unreal.uproperty(int)` |

## PaintOp

One paint stroke on a landscape paint layer. `shape` selects which fields are used:
circle: points[0] centre, radius, falloff.
path: points (x, y centre line), half_width, falloff.
polygon: points (x, y outline), falloff.

| Field | Python declaration |
| --- | --- |
| `layer` | `unreal.uproperty(str, meta={'ToolTip': 'Paint layer name from get_landscape_info.'})` |
| `shape` | `unreal.uproperty(str)` |
| `points` | `unreal.uproperty(unreal.Array(unreal.Vector))` |
| `radius` | `unreal.uproperty(float)` |
| `half_width` | `unreal.uproperty(float)` |
| `falloff` | `unreal.uproperty(float, meta={'ToolTip': 'Width of the soft edge, outside the shape.'})` |
| `strength` | `unreal.uproperty(float, meta={'ToolTip': '0..1 coverage at full weight. 0 is treated as 1.'})` |

## EditResult

What an edit changed.

| Field | Python declaration |
| --- | --- |
| `edit_id` | `unreal.uproperty(str, meta={'ToolTip': 'Pass to undo_edit. Empty when nothing changed.'})` |
| `cells_changed` | `unreal.uproperty(int)` |
| `min_x` | `unreal.uproperty(float)` |
| `min_y` | `unreal.uproperty(float)` |
| `max_x` | `unreal.uproperty(float)` |
| `max_y` | `unreal.uproperty(float)` |
| `max_raise` | `unreal.uproperty(float)` |
| `max_lower` | `unreal.uproperty(float)` |

## PaintRule

One rule of auto_paint: where a paint layer goes, by slope, height and concavity.
A range is used when its max is above its min; leave both 0 to ignore it. Values just outside
a range fade out over its blend width instead of stopping hard.

| Field | Python declaration |
| --- | --- |
| `layer` | `unreal.uproperty(str, meta={'ToolTip': 'Paint layer name from get_landscape_info.'})` |
| `min_slope` | `unreal.uproperty(float, meta={'ToolTip': 'Degrees, 0 flat to 90 vertical.'})` |
| `max_slope` | `unreal.uproperty(float)` |
| `slope_blend` | `unreal.uproperty(float, meta={'ToolTip': 'Degrees over which the layer fades out beyond the slope range.'})` |
| `min_height` | `unreal.uproperty(float, meta={'ToolTip': 'World Z in cm.'})` |
| `max_height` | `unreal.uproperty(float)` |
| `height_blend` | `unreal.uproperty(float, meta={'ToolTip': 'cm over which the layer fades out beyond the height range.'})` |
| `min_concavity` | `unreal.uproperty(float, meta={'ToolTip': 'cm the ground lies below its surroundings: positive in gullies and hollows, negative on ridges.'})` |
| `max_concavity` | `unreal.uproperty(float)` |
| `concavity_blend` | `unreal.uproperty(float)` |
| `strength` | `unreal.uproperty(float, meta={'ToolTip': '0..1 coverage where the rule matches fully. 0 is treated as 1.'})` |

## AutoPaintResult

What auto_paint painted.

| Field | Python declaration |
| --- | --- |
| `edit_id` | `unreal.uproperty(str, meta={'ToolTip': 'Pass to undo_edit.'})` |
| `texels` | `unreal.uproperty(int, meta={'ToolTip': 'Paint texels that received a layer.'})` |
| `texel_size` | `unreal.uproperty(float, meta={'ToolTip': 'cm between paint texels.'})` |
| `min_x` | `unreal.uproperty(float)` |
| `min_y` | `unreal.uproperty(float)` |
| `max_x` | `unreal.uproperty(float)` |
| `max_y` | `unreal.uproperty(float)` |
| `coverage` | `unreal.uproperty(unreal.Map(str, float), meta={'ToolTip': 'Share of the region each layer covers, 0..1.'})` |

## SplineCorridorResult

What corridor_from_spline changed.

| Field | Python declaration |
| --- | --- |
| `height` | `unreal.uproperty(EditResult, meta={'ToolTip': 'The height edit; its edit_id undoes the cut.'})` |
| `paint_edit_id` | `unreal.uproperty(str, meta={'ToolTip': 'The paint edit along the corridor, empty when none was painted.'})` |
| `samples` | `unreal.uproperty(int, meta={'ToolTip': 'Points taken along the spline.'})` |
| `length` | `unreal.uproperty(float, meta={'ToolTip': 'Spline length in cm.'})` |

## HeightmapExport

A heightmap file written by export_heightmap and how to place it again.

| Field | Python declaration |
| --- | --- |
| `file_path` | `unreal.uproperty(str)` |
| `width` | `unreal.uproperty(int, meta={'ToolTip': 'Samples along X.'})` |
| `height` | `unreal.uproperty(int, meta={'ToolTip': 'Samples along Y.'})` |
| `min_x` | `unreal.uproperty(float, meta={'ToolTip': 'World X of the first sample.'})` |
| `min_y` | `unreal.uproperty(float)` |
| `cell_size` | `unreal.uproperty(float, meta={'ToolTip': 'cm between samples (the landscape X scale).'})` |
| `z_scale` | `unreal.uproperty(float, meta={'ToolTip': 'Landscape Z scale: a value of 32768 + 128 * n lies n * z_scale cm above z_offset.'})` |
| `z_offset` | `unreal.uproperty(float, meta={'ToolTip': 'World Z of the value 32768.'})` |
| `min_z` | `unreal.uproperty(float, meta={'ToolTip': 'Lowest world Z in the file, cm.'})` |
| `max_z` | `unreal.uproperty(float)` |

## SnapInfo

Where snap_actors_to_landscape put an actor.

| Field | Python declaration |
| --- | --- |
| `actor` | `unreal.uproperty(str)` |
| `z` | `unreal.uproperty(float, meta={'ToolTip': 'New world Z of the actor pivot.'})` |
| `moved` | `unreal.uproperty(float, meta={'ToolTip': 'cm the actor moved up (negative: down).'})` |
| `tilt` | `unreal.uproperty(float, meta={'ToolTip': 'Degrees the actor was tilted to the surface; 0 when not aligned.'})` |

## TerrainStats

What analyze_terrain measured, plus a starting rule set for auto_paint.

| Field | Python declaration |
| --- | --- |
| `min_x` | `unreal.uproperty(float, meta={'ToolTip': 'Analysed region, world cm.'})` |
| `min_y` | `unreal.uproperty(float)` |
| `max_x` | `unreal.uproperty(float)` |
| `max_y` | `unreal.uproperty(float)` |
| `texel_size` | `unreal.uproperty(float, meta={'ToolTip': 'cm between analysed samples.'})` |
| `min_z` | `unreal.uproperty(float, meta={'ToolTip': 'World Z in cm.'})` |
| `max_z` | `unreal.uproperty(float)` |
| `mean_z` | `unreal.uproperty(float)` |
| `height_p10` | `unreal.uproperty(float, meta={'ToolTip': '10 % of the ground lies below this Z.'})` |
| `height_p50` | `unreal.uproperty(float)` |
| `height_p90` | `unreal.uproperty(float, meta={'ToolTip': '90 % of the ground lies below this Z; a good snow line.'})` |
| `slope_mean` | `unreal.uproperty(float, meta={'ToolTip': 'Degrees.'})` |
| `slope_p50` | `unreal.uproperty(float)` |
| `slope_p90` | `unreal.uproperty(float)` |
| `slope_max` | `unreal.uproperty(float)` |
| `share_above_15` | `unreal.uproperty(float, meta={'ToolTip': 'Share of the region steeper than 15 degrees, 0..1.'})` |
| `share_above_30` | `unreal.uproperty(float)` |
| `share_above_45` | `unreal.uproperty(float)` |
| `concavity_p10` | `unreal.uproperty(float, meta={'ToolTip': 'cm; strongly negative values are ridges. 0 without concavity_radius.'})` |
| `concavity_p90` | `unreal.uproperty(float, meta={'ToolTip': 'cm; strongly positive values are gullies. 0 without concavity_radius.'})` |
| `suggested_rules` | `unreal.uproperty(unreal.Array(PaintRule), meta={'ToolTip': 'Starting rules for auto_paint, chosen from the paint layer names: base, gully, rock, snow.'})` |

## BuildSite

A flat spot found by find_build_sites.

| Field | Python declaration |
| --- | --- |
| `x` | `unreal.uproperty(float, meta={'ToolTip': 'Centre of the footprint, world cm.'})` |
| `y` | `unreal.uproperty(float)` |
| `z` | `unreal.uproperty(float, meta={'ToolTip': 'Mean ground height under the footprint.'})` |
| `height_range` | `unreal.uproperty(float, meta={'ToolTip': 'cm between the lowest and highest ground under the footprint.'})` |
| `max_slope` | `unreal.uproperty(float, meta={'ToolTip': 'Steepest ground under the footprint, degrees.'})` |

## LevelPad

The pad level_under_actors made for one actor.

| Field | Python declaration |
| --- | --- |
| `actor` | `unreal.uproperty(str)` |
| `x` | `unreal.uproperty(float, meta={'ToolTip': 'Centre of the pad, world cm.'})` |
| `y` | `unreal.uproperty(float)` |
| `z` | `unreal.uproperty(float, meta={'ToolTip': 'Height of the pad: bottom of the actor plus height_offset.'})` |
| `size_x` | `unreal.uproperty(float, meta={'ToolTip': 'Pad size along the actor\'s own X axis, padding included.'})` |
| `size_y` | `unreal.uproperty(float)` |

## LevelResult

What level_under_actors changed.

| Field | Python declaration |
| --- | --- |
| `height` | `unreal.uproperty(EditResult, meta={'ToolTip': 'The height edit; its edit_id undoes all pads.'})` |
| `pads` | `unreal.uproperty(unreal.Array(LevelPad))` |

## HeightmapImport

What import_heightmap changed.

| Field | Python declaration |
| --- | --- |
| `height` | `unreal.uproperty(EditResult, meta={'ToolTip': 'The height edit; its edit_id undoes the import.'})` |
| `width` | `unreal.uproperty(int, meta={'ToolTip': 'Samples along X in the file.'})` |
| `height_samples` | `unreal.uproperty(int, meta={'ToolTip': 'Samples along Y in the file.'})` |

