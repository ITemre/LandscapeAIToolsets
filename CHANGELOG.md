# Changelog

## 1.2.0 (UE 5.9)

New workflows:

- `import_heightmap`: lays a heightmap file onto the landscape as one undoable height patch, the way back from Gaea, World Machine, Houdini or an image editor. Reads 8 or 16-bit PNG (greyscale or RGB) and .r16/.raw, in the landscape's own encoding (a 1:1 round trip with `export_heightmap`) or mapped to a height range, scaled by a cell size, with `replace`, `max` (stamp hills) or `min` (stamp craters and lakes) and a soft edge.
- `analyze_terrain`: height range and percentiles, slope distribution and concavity of a region, plus a suggested `auto_paint` rule set built from the landscape's paint layer names. Agents no longer guess slope and height ranges.
- `find_build_sites`: the flattest spots for a footprint (house, camp, parking lot), ranked by the earth a level pad would have to move, with a slope limit and a minimum spacing.
- `level_under_actors`: levels a pad under placed buildings and props, turned with each actor, at the height of its lowest point and blended into the terrain. All pads are one undoable edit.
- New `edit_heights` kinds: `terrace` (flat shelves with steep risers) and `erode` (thermal erosion: crests round off, scree settles at the foot of steep slopes, material is conserved).

Improvements and fixes:

- Edit ids are unique even for edits in the same millisecond (a corridor cut and its paint). Before, `undo_edit` could remove the wrong patch of such a pair.
- `auto_paint` reports coverage as the real share of the region: a texel painted at half strength counts half. Before, any touched texel counted as fully covered.
- `sample_heights` returns the landscape base Z for positions off the landscape, as documented, and reads points far apart tile by tile. Before, off-landscape points returned the nearest edge height or failed, and points at opposite corners of a large landscape could exceed the read limit.
- `snap_actors_to_landscape` reads actors spread over a large world tile by tile instead of as one huge region, and uses the editor selection when no labels are given.
- Rotated landscapes are rejected by every read and edit with a clear message, not only reported by `check_landscape`.
- `corridor_from_spline` smooths the terrain-following height around closed spline loops without a step where the loop closes.
- `auto_paint` works on a whole landscape of any size, like the new `analyze_terrain` and `find_build_sites`: coarse analysis grids are read row by row from one export. Before, `auto_paint` over a whole landscape larger than about 2000 x 2000 cells failed with "Region is too large".
- One read or edit covers 2049 x 2049 landscape cells instead of 4 million, so a whole 2017 x 2017 landscape can be exported, imported and edited in one call. The limit error names the cell counts of the region.
- `check_landscape` explains target layers without layer info, which Unreal does not report as paintable.
- `smooth` accepts at most 500 iterations, so a wrong number cannot block the editor.

## 1.1.0 (UE 5.9)

New workflows:

- `auto_paint`: paints layers over a whole area by rules on slope, height and concavity (rock on steep slopes, snow above a height, gravel in gullies, grass elsewhere), with soft transitions, later rules on top of earlier ones and the coverage of each layer reported. One undoable paint patch.
- `corridor_from_spline`: cuts a road, path, river bed or trench along any actor with a spline component, following the spline's height or the smoothed ground under it, lowered by a depth, and optionally paints a layer along it. Height and paint are separate undoable patches.
- `export_heightmap`: writes the current heights, edits included, as a 16-bit PNG or .r16/.raw in the landscape's own encoding, with the numbers to place it again. For Gaea, World Machine, Houdini or backups.
- `snap_actors_to_landscape`: puts actors onto the ground after sculpting, optionally tilted to the surface, as one editor undo step.

Improvement:

- Corridors with many points (long roads, sampled splines) are computed per segment and are much faster; the result is identical.

## 1.0.3 (UE 5.9)

- Unreal Engine 5.9: the first heightmap export after a level is loaded can come back empty. A read that returns no data is now exported and read once more before it is reported. Before, `check_landscape` reported the landscape as not ready and the first edit after opening a level could fail.

## 1.0.2

- Package for the Fab technical review: source only, without `Binaries` (Fab compiles the plugin), and without `Documentation/LICENSE.md`. The plugin is covered by the Fab Standard License alone.
- Pure plugin: internal test code (automation tests, Python test suites and test runners) is no longer shipped. No levels or sample assets are included.

## 1.0.1

- Patches bind to the selected Landscape and to its Landscape Patch edit layer explicitly. Any existing patch edit layer is used, whatever its name; when there is none, one named Patches is created. Before, edits failed on landscapes whose patch layer was not called Patches, or when a standard edit layer already used that name.
- Levels with several Landscapes: the tools measure and edit one Landscape at a time (`select_landscape`), instead of merging the extents of every landscape and reporting a misleading "readback not ready".
- New `check_landscape`: readiness check before editing (Landscape loaded, readback working, Play-In-Editor stopped, patch and paint layers, selected landscape), with the issues to fix.
- New `list_edits`: the height and paint edits still in the level, with extent and edit layer, so earlier edits can be undone after a restart.
- `get_landscape_info` reports the landscape label, the number of loaded landscapes, the patch edit layer and all edit layers.
- Clearer errors: a readback without data names the landscape and both likely causes; an unknown edit id points to `list_edits`.
- Height edits reject non-finite numbers instead of writing them into the patch.
- The bundled integration tests run on the loaded landscape (its centre and first paint layer) instead of a fixed test landscape.
- Patch priorities take foreign patch actors into account, so a new edit always lands on top.

## 1.0.0 release candidate

- Prepare a standalone Corivo Fab package from the 2026-10-18 backup.
- Add public documentation and explicit engine/plugin requirements.
- Keep native module names and MCP identifiers stable.

- Reject cold empty Landscape readbacks and complete real render synchronization.
- Verify height, painting, undo and save/reload on a fresh Landscape.
