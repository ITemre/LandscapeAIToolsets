# Landscape AI Toolsets: agent guide

## Copy this setup prompt to your assistant

```text
Please set up the "Landscape AI Toolsets" Unreal Engine plugin for me and connect yourself to it.

1. Find my Unreal project (.uproject). Ask me to select it if there are several. It must use
   Unreal Engine 5.9 on Windows. Preserve unsaved editor work before editing settings or restarting.
2. Check that the purchased plugin is installed: either in the engine under
   Engine/Plugins/Marketplace or as <Project>/Plugins/WorldGroundToolset. If it is missing, stop and
   tell me to install it from Fab first.
3. Enable these plugins in the .uproject "Plugins" list (add entries with "Enabled": true and
   preserve all other settings): WorldGroundToolset, ToolsetRegistry, PythonScriptPlugin,
   LandscapePatch, EditorScriptingUtilities, ModelContextProtocol.
4. Start the editor's native MCP server with -ModelContextProtocolStartServer, or enable auto start
   in Project Settings > Plugins > Model Context Protocol and restart safely. Confirm the server's
   configured port. The default endpoint is http://127.0.0.1:8000/mcp. Verify it belongs to this project.
5. Add that endpoint to your own MCP configuration as an HTTP (Streamable HTTP) server named
   "unreal", then reload your MCP connection if needed. Preserve existing server entries; use a
   different name if "unreal" already points to another project. Keep the endpoint on loopback.
6. Call list_toolsets and confirm every identifier below is listed. Call describe_toolsets with these identifiers in `toolset_names` and `include_schemas` set to true:
   world_ground_toolset.toolsets.landscape_tools.LandscapeTools
7. Read the agent guide at
   https://github.com/ITemre/LandscapeAIToolsets/blob/main/AI_AGENT_HANDOFF.md
   (also shipped as Documentation/AI_AGENT_HANDOFF.md) and follow the tool reference and project rules.
8. Do not create or modify a Landscape during setup. If no Landscape is loaded, report it as a
   content prerequisite after verifying the MCP toolset.
   Tell me in two sentences which project and endpoint are connected, whether all required toolsets
   are available, and what I can ask you to do next.
```

## Working rules

- Inspect before changing content. Read `describe_toolsets` rather than guessing arguments.
- Work on duplicates when changing meshes, bones, weight data or package references.
- Stop PIE before editor asset mutations; PIE probing is read-only unless explicitly documented.
- Check dirty levels before any workflow that opens or saves another level.
- Save only the intended assets. A tool success is not visual or gameplay acceptance.
- Keep asset paths and file paths distinct. `/Game/...` is a package path, not a Windows filename.
- Request operation-specific approval from your user for destructive changes or redistribution of assets.

## Common workflows

- Paint a whole landscape: `analyze_terrain` for the region (with a concavity_radius such as 800
  if gullies should get their own layer), then `auto_paint` with its `suggested_rules`, adjusted
  if the user wants other layers or thresholds. Undo and repeat with adjusted rules instead of
  painting over it. Re-run after sculpting.
- Place a village or camp: `find_build_sites` with the footprint of the largest building and a
  slope limit such as 12 degrees, place the buildings at the returned x, y, z, then
  `level_under_actors` (padding about 100, falloff about 400, height_offset -5) so no
  foundation floats, then `snap_actors_to_landscape` for small props around them.
- Natural relief: `edit_heights` with `erode` over raised or noisy areas (radius of the area,
  20 to 50 iterations) and `terrace` for rice fields, quarries or stepped hillsides.
- Road along a spline: place or ask for a spline actor, `corridor_from_spline` with
  `follow_terrain` true and a paint layer, then `snap_actors_to_landscape` for props beside it.
- Round trip with external terrain tools: `export_heightmap` writes a 16-bit file in the
  landscape's own encoding; after the user edited it (Gaea, World Machine, Houdini),
  `import_heightmap` with origin = the export's min_x, min_y, cell_size 0 and min_z = max_z = 0
  lays it back as one undoable patch. Files from other tools are normalised: pass min_z and max_z
  for the height range the user wants. Use mode max or min for stamps (hills, craters, lakes).

## Product-specific constraints

- Requires a fully loaded, axis-aligned Landscape. The edits go to a Landscape Patch edit layer; any existing patch edit layer is used, whatever its name, and the first edit creates one named Patches when there is none.
- Works on one Landscape at a time: the first loaded one, or the one chosen with select_landscape when the level holds several.
- The Landscape material must already expose the paint layers you want to use. No Landscape, material or paint-layer assets are included.
- The tool generates /Game/WorldGround/BP_GroundPatch on first use. This asset is created in your project and must remain with the edited level.
- Large reads export the whole Landscape heightmap to a float render target. Batch related edits and verify memory use on your own landscape.
- One patch actor is added per edit. undo_edit removes that operation; later patches remain in place.
- `auto_paint` analyses the region at its paint texel size (at most 1024 per side) and `analyze_terrain` and `find_build_sites` at up to 512 samples per side (site search up to 1024 for small footprints); all three accept the whole landscape whatever its size, except that `find_build_sites` needs a region of at most about 250 times the shorter side of the footprint. For fine detail on large worlds work region by region.
- One height edit, export or import covers at most 2049 x 2049 landscape cells (a whole 2017 x 2017 landscape). On larger landscapes split the work into regions; the error names the cell counts.
- `export_heightmap` writes only new files. `import_heightmap` reads files of up to 4097 x 4097 samples.
- `analyze_terrain` and `find_build_sites` are read-only. `level_under_actors` and `import_heightmap` are height edits like `edit_heights`: one patch, undoable by its edit_id.
- Tools that take actor labels (`snap_actors_to_landscape`, `level_under_actors`) use the editor selection when the list is empty.
