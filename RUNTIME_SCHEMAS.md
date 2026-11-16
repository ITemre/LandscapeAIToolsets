# Runtime MCP schemas

Captured from the Toolset Registry of the native Unreal Engine 5.9.0 editor (plugin version 1.2.0), the schemas `describe_toolsets` (`include_schemas: true`) returns. These are documentation examples, not plugin source files. Refresh the schema from your own editor before automation.

## world_ground_toolset.toolsets.landscape_tools.LandscapeTools

```json
{
  "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools",
  "version": "1.0",
  "description": "Reads and sculpts the level's Landscape heightmap: flatten areas, cut road and alley\n    corridors (also along spline actors), raise, smooth, roughen, terrace and erode terrain, paint\n    material layers by hand or by slope, height and concavity rules, analyse the terrain, find flat\n    build sites, level the ground under buildings, export and import heightmaps and put actors on\n    the ground. Each edit is a patch actor on the landscape's Landscape Patch edit layer and can be\n    undone by id. Start with check_landscape; with several landscapes in the level choose one with\n    select_landscape.",
  "tools": [
    {
      "description": "Saves the landscape actors and ground patches that have unsaved changes.",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.save_landscape",
      "inputSchema": {
        "type": "object",
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "Package names that were saved."
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    },
    {
      "description": "Reverts one earlier edit by deleting its patch actor: an edit_heights, paint_layers or\nauto_paint call, a spline corridor (its height and paint ids separately), level pads or a\nheightmap import. Later edits in the same area stay as they are. list_edits shows the\nids that are loaded.",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.undo_edit",
      "inputSchema": {
        "type": "object",
        "properties": {
          "edit_id": {
            "type": "string",
            "description": "EditResult.edit_id of the edit to revert."
          }
        },
        "required": [
          "edit_id"
        ],
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "type": "integer",
            "description": "1 when the patch was removed. For a height edit from before heights were patches, the number of cells restored (as a new patch over that region)."
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    },
    {
      "description": "Lays a heightmap file onto the landscape as one undoable height patch: terrain made or\neroded in Gaea, World Machine, Houdini or an image editor, a heightmap from\nexport_heightmap after outside work, or a stamp such as a crater or mountain. The\nlandscape itself is not reimported; undo_edit removes the import again.",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.import_heightmap",
      "inputSchema": {
        "type": "object",
        "properties": {
          "file_path": {
            "type": "string",
            "description": "Absolute path of a .png (8 or 16 bit, greyscale or RGB, first channel used) or a .r16 / .raw (16-bit little endian) file."
          },
          "origin": {
            "title": "Vector2D",
            "description": "World x, y in cm where the first sample (top-left of the image) is placed. For a file from export_heightmap use its min_x, min_y.",
            "type": "object",
            "properties": {
              "x": {
                "type": "number",
                "default": 0
              },
              "y": {
                "type": "number",
                "default": 0
              }
            },
            "required": [
              "x",
              "y"
            ]
          },
          "cell_size": {
            "type": "number",
            "description": "cm between samples; 0 uses the landscape cell size (export_heightmap's cell_size). Other values scale the file up or down."
          },
          "min_z": {
            "type": "number",
            "description": "World Z in cm for the value 0 in the file."
          },
          "max_z": {
            "type": "number",
            "description": "World Z in cm for the value 65535. Both 0: the file uses this landscape's own encoding, as export_heightmap writes it (1:1 round trip)."
          },
          "mode": {
            "type": "string",
            "description": "replace (set the heights), max (only raise: stamps hills), min (only lower: stamps craters and lakes)."
          },
          "falloff": {
            "type": "number",
            "description": "cm at the edge of the file over which it blends into the existing terrain."
          },
          "raw_width": {
            "type": "integer",
            "description": "Samples per row of a .r16/.raw file; 0 for a square file. Unused for PNG."
          }
        },
        "required": [
          "file_path",
          "origin",
          "cell_size",
          "min_z",
          "max_z",
          "mode",
          "falloff",
          "raw_width"
        ],
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "title": "HeightmapImport",
            "description": "The height edit and the size of the file in samples.",
            "type": "object",
            "properties": {
              "height_samples": {
                "type": "integer",
                "description": "Samples along Y in the file.",
                "default": 0
              },
              "width": {
                "type": "integer",
                "description": "Samples along X in the file.",
                "default": 0
              },
              "height": {
                "title": "EditResult",
                "description": "The height edit; its edit_id undoes the import.",
                "default": {
                  "max_lower": 0,
                  "max_raise": 0,
                  "max_y": 0,
                  "max_x": 0,
                  "min_y": 0,
                  "min_x": 0,
                  "cells_changed": 0,
                  "edit_id": ""
                },
                "type": "object",
                "properties": {
                  "max_lower": {
                    "type": "number",
                    "default": 0
                  },
                  "max_raise": {
                    "type": "number",
                    "default": 0
                  },
                  "max_y": {
                    "type": "number",
                    "default": 0
                  },
                  "max_x": {
                    "type": "number",
                    "default": 0
                  },
                  "min_y": {
                    "type": "number",
                    "default": 0
                  },
                  "min_x": {
                    "type": "number",
                    "default": 0
                  },
                  "cells_changed": {
                    "type": "integer",
                    "default": 0
                  },
                  "edit_id": {
                    "type": "string",
                    "description": "Pass to undo_edit. Empty when nothing changed.",
                    "default": ""
                  }
                }
              }
            }
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    },
    {
      "description": "Levels the ground under placed actors such as houses, tents, towers or props: a flat\npad the size of each actor's footprint (turned with the actor) at the height of its lowest\npoint, blending back into the terrain. All pads are one undoable height edit. Use it after\nplacing buildings on a slope, then snap_actors_to_landscape for small props around them.",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.level_under_actors",
      "inputSchema": {
        "type": "object",
        "properties": {
          "actor_labels": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "Outliner labels of the actors. Empty uses the actors selected in the editor."
          },
          "padding": {
            "type": "number",
            "description": "cm the pad reaches beyond the footprint on each side, for example 100."
          },
          "falloff": {
            "type": "number",
            "description": "Width in cm of the slope back to the existing terrain, for example 400."
          },
          "height_offset": {
            "type": "number",
            "description": "cm added to the pad height; negative sinks the pad below the actor's lowest point (for example -5 so no gap shows at the foundation)."
          }
        },
        "required": [
          "actor_labels",
          "padding",
          "falloff",
          "height_offset"
        ],
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "title": "LevelResult",
            "description": "The height edit and the pad of each actor.",
            "type": "object",
            "properties": {
              "pads": {
                "type": "array",
                "items": {
                  "title": "LevelPad",
                  "type": "object",
                  "properties": {
                    "size_y": {
                      "type": "number",
                      "default": 0
                    },
                    "size_x": {
                      "type": "number",
                      "description": "Pad size along the actor's own X axis, padding included.",
                      "default": 0
                    },
                    "z": {
                      "type": "number",
                      "description": "Height of the pad: bottom of the actor plus height_offset.",
                      "default": 0
                    },
                    "y": {
                      "type": "number",
                      "default": 0
                    },
                    "x": {
                      "type": "number",
                      "description": "Centre of the pad, world cm.",
                      "default": 0
                    },
                    "actor": {
                      "type": "string",
                      "default": ""
                    }
                  }
                },
                "default": []
              },
              "height": {
                "title": "EditResult",
                "description": "The height edit; its edit_id undoes all pads.",
                "default": {
                  "max_lower": 0,
                  "max_raise": 0,
                  "max_y": 0,
                  "max_x": 0,
                  "min_y": 0,
                  "min_x": 0,
                  "cells_changed": 0,
                  "edit_id": ""
                },
                "type": "object",
                "properties": {
                  "max_lower": {
                    "type": "number",
                    "default": 0
                  },
                  "max_raise": {
                    "type": "number",
                    "default": 0
                  },
                  "max_y": {
                    "type": "number",
                    "default": 0
                  },
                  "max_x": {
                    "type": "number",
                    "default": 0
                  },
                  "min_y": {
                    "type": "number",
                    "default": 0
                  },
                  "min_x": {
                    "type": "number",
                    "default": 0
                  },
                  "cells_changed": {
                    "type": "integer",
                    "default": 0
                  },
                  "edit_id": {
                    "type": "string",
                    "description": "Pass to undo_edit. Empty when nothing changed.",
                    "default": ""
                  }
                }
              }
            }
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    },
    {
      "description": "Finds the flattest spots for a footprint, such as a house, camp, parking lot or\narena, best first: no ground under the footprint steeper than max_slope, ranked by how\nmuch the ground varies under it (the earth a level pad has to move); equally flat sites\ncome nearest the middle of the region first. Read-only. Follow up\nwith level_under_actors once something is placed there, or flatten_polygon.",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.find_build_sites",
      "inputSchema": {
        "type": "object",
        "properties": {
          "size_x": {
            "type": "number",
            "description": "Footprint size along world X in cm."
          },
          "size_y": {
            "type": "number",
            "description": "Footprint size along world Y in cm."
          },
          "max_slope": {
            "type": "number",
            "description": "Steepest ground allowed under the footprint, degrees, for example 12."
          },
          "count": {
            "type": "integer",
            "description": "How many sites to return at most (1..100)."
          },
          "min_spacing": {
            "type": "number",
            "description": "Minimum distance between the returned site centres in cm; 0 allows overlapping sites."
          },
          "region": {
            "title": "Box2D",
            "description": "World rectangle to search; all 0 searches the whole loaded landscape. Analysed at up to 1024 samples per side with about four samples across the footprint, so a small footprint needs a region of at most about 250 times its shorter side.",
            "type": "object",
            "properties": {
              "min": {
                "title": "Vector2D",
                "default": {
                  "x": 0,
                  "y": 0
                },
                "type": "object",
                "properties": {
                  "x": {
                    "type": "number",
                    "default": 0
                  },
                  "y": {
                    "type": "number",
                    "default": 0
                  }
                },
                "required": [
                  "x",
                  "y"
                ]
              },
              "max": {
                "title": "Vector2D",
                "default": {
                  "x": 0,
                  "y": 0
                },
                "type": "object",
                "properties": {
                  "x": {
                    "type": "number",
                    "default": 0
                  },
                  "y": {
                    "type": "number",
                    "default": 0
                  }
                },
                "required": [
                  "x",
                  "y"
                ]
              },
              "bIsValid": {
                "type": "boolean",
                "default": false
              }
            },
            "required": [
              "min",
              "max",
              "bIsValid"
            ]
          }
        },
        "required": [
          "size_x",
          "size_y",
          "max_slope",
          "count",
          "min_spacing",
          "region"
        ],
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "type": "array",
            "items": {
              "title": "BuildSite",
              "type": "object",
              "properties": {
                "max_slope": {
                  "type": "number",
                  "description": "Steepest ground under the footprint, degrees.",
                  "default": 0
                },
                "height_range": {
                  "type": "number",
                  "description": "cm between the lowest and highest ground under the footprint.",
                  "default": 0
                },
                "z": {
                  "type": "number",
                  "description": "Mean ground height under the footprint.",
                  "default": 0
                },
                "y": {
                  "type": "number",
                  "default": 0
                },
                "x": {
                  "type": "number",
                  "description": "Centre of the footprint, world cm.",
                  "default": 0
                }
              }
            },
            "description": "The sites, flattest first. Empty when nothing qualifies."
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    },
    {
      "description": "Measures the terrain of a region without changing anything: height range and\npercentiles, slope distribution, concavity, and a suggested auto_paint rule set built from\nthe landscape's paint layer names (grass/ground as base, gravel/sand in gullies, rock on\nsteep slopes, snow on the highest ground). Call it before auto_paint instead of guessing\nranges; pass suggested_rules on unchanged or adjust them.",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.analyze_terrain",
      "inputSchema": {
        "type": "object",
        "properties": {
          "region": {
            "title": "Box2D",
            "description": "World rectangle (min and max x, y in cm); all 0 analyses the whole loaded landscape. Analysed at up to 512 samples per side.",
            "type": "object",
            "properties": {
              "min": {
                "title": "Vector2D",
                "default": {
                  "x": 0,
                  "y": 0
                },
                "type": "object",
                "properties": {
                  "x": {
                    "type": "number",
                    "default": 0
                  },
                  "y": {
                    "type": "number",
                    "default": 0
                  }
                },
                "required": [
                  "x",
                  "y"
                ]
              },
              "max": {
                "title": "Vector2D",
                "default": {
                  "x": 0,
                  "y": 0
                },
                "type": "object",
                "properties": {
                  "x": {
                    "type": "number",
                    "default": 0
                  },
                  "y": {
                    "type": "number",
                    "default": 0
                  }
                },
                "required": [
                  "x",
                  "y"
                ]
              },
              "bIsValid": {
                "type": "boolean",
                "default": false
              }
            },
            "required": [
              "min",
              "max",
              "bIsValid"
            ]
          },
          "concavity_radius": {
            "type": "number",
            "description": "cm over which gullies and ridges are measured, for example 800; 0 skips concavity (and the gully rule)."
          }
        },
        "required": [
          "region",
          "concavity_radius"
        ],
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "title": "TerrainStats",
            "description": "The statistics and the suggested rules.",
            "type": "object",
            "properties": {
              "suggested_rules": {
                "type": "array",
                "items": {
                  "title": "PaintRule",
                  "type": "object",
                  "properties": {
                    "strength": {
                      "type": "number",
                      "description": "0..1 coverage where the rule matches fully. 0 is treated as 1.",
                      "default": 0
                    },
                    "concavity_blend": {
                      "type": "number",
                      "default": 0
                    },
                    "max_concavity": {
                      "type": "number",
                      "default": 0
                    },
                    "min_concavity": {
                      "type": "number",
                      "description": "cm the ground lies below its surroundings: positive in gullies and hollows, negative on ridges.",
                      "default": 0
                    },
                    "height_blend": {
                      "type": "number",
                      "description": "cm over which the layer fades out beyond the height range.",
                      "default": 0
                    },
                    "max_height": {
                      "type": "number",
                      "default": 0
                    },
                    "min_height": {
                      "type": "number",
                      "description": "World Z in cm.",
                      "default": 0
                    },
                    "slope_blend": {
                      "type": "number",
                      "description": "Degrees over which the layer fades out beyond the slope range.",
                      "default": 0
                    },
                    "max_slope": {
                      "type": "number",
                      "default": 0
                    },
                    "min_slope": {
                      "type": "number",
                      "description": "Degrees, 0 flat to 90 vertical.",
                      "default": 0
                    },
                    "layer": {
                      "type": "string",
                      "description": "Paint layer name from get_landscape_info.",
                      "default": ""
                    }
                  }
                },
                "description": "Starting rules for auto_paint, chosen from the paint layer names: base, gully, rock, snow.",
                "default": []
              },
              "concavity_p90": {
                "type": "number",
                "description": "cm; strongly positive values are gullies. 0 without concavity_radius.",
                "default": 0
              },
              "concavity_p10": {
                "type": "number",
                "description": "cm; strongly negative values are ridges. 0 without concavity_radius.",
                "default": 0
              },
              "share_above_45": {
                "type": "number",
                "default": 0
              },
              "share_above_30": {
                "type": "number",
                "default": 0
              },
              "share_above_15": {
                "type": "number",
                "description": "Share of the region steeper than 15 degrees, 0..1.",
                "default": 0
              },
              "slope_max": {
                "type": "number",
                "default": 0
              },
              "slope_p90": {
                "type": "number",
                "default": 0
              },
              "slope_p50": {
                "type": "number",
                "default": 0
              },
              "slope_mean": {
                "type": "number",
                "description": "Degrees.",
                "default": 0
              },
              "height_p90": {
                "type": "number",
                "description": "90 % of the ground lies below this Z; a good snow line.",
                "default": 0
              },
              "height_p50": {
                "type": "number",
                "default": 0
              },
              "height_p10": {
                "type": "number",
                "description": "10 % of the ground lies below this Z.",
                "default": 0
              },
              "mean_z": {
                "type": "number",
                "default": 0
              },
              "max_z": {
                "type": "number",
                "default": 0
              },
              "min_z": {
                "type": "number",
                "description": "World Z in cm.",
                "default": 0
              },
              "texel_size": {
                "type": "number",
                "description": "cm between analysed samples.",
                "default": 0
              },
              "max_y": {
                "type": "number",
                "default": 0
              },
              "max_x": {
                "type": "number",
                "default": 0
              },
              "min_y": {
                "type": "number",
                "default": 0
              },
              "min_x": {
                "type": "number",
                "description": "Analysed region, world cm.",
                "default": 0
              }
            }
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    },
    {
      "description": "Puts actors onto the landscape surface: rocks, props, trees and buildings placed by\nhand or by an agent, after the ground under them was sculpted. Only the pivot height\nchanges, plus the tilt when aligning. One undo step in the editor.",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.snap_actors_to_landscape",
      "inputSchema": {
        "type": "object",
        "properties": {
          "actor_labels": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "Outliner labels of the actors. Empty uses the actors selected in the editor."
          },
          "align_to_normal": {
            "type": "boolean",
            "description": "Tilt each actor so its up axis follows the ground, keeping its yaw."
          },
          "offset": {
            "type": "number",
            "description": "cm added above the surface; negative sinks the actors in."
          }
        },
        "required": [
          "actor_labels",
          "align_to_normal",
          "offset"
        ],
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "type": "array",
            "items": {
              "title": "SnapInfo",
              "type": "object",
              "properties": {
                "tilt": {
                  "type": "number",
                  "description": "Degrees the actor was tilted to the surface; 0 when not aligned.",
                  "default": 0
                },
                "moved": {
                  "type": "number",
                  "description": "cm the actor moved up (negative: down).",
                  "default": 0
                },
                "z": {
                  "type": "number",
                  "description": "New world Z of the actor pivot.",
                  "default": 0
                },
                "actor": {
                  "type": "string",
                  "default": ""
                }
              }
            },
            "description": "One entry per actor with its new height and how far it moved."
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    },
    {
      "description": "Writes the current landscape heights, edits included, to a 16-bit heightmap file for\ntools such as Gaea, World Machine, Houdini or an image editor, or as a backup. The values\nuse the landscape's own encoding, so the file imports back into Unreal 1:1.",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.export_heightmap",
      "inputSchema": {
        "type": "object",
        "properties": {
          "file_path": {
            "type": "string",
            "description": "Absolute path of a new .png (16-bit greyscale) or .r16 / .raw (16-bit little endian) file. An existing file is never replaced."
          },
          "region": {
            "title": "Box2D",
            "description": "World rectangle to export; all 0 exports the whole loaded landscape (up to 2049 x 2049 samples, so a whole 2017 x 2017 landscape; export larger ones region by region).",
            "type": "object",
            "properties": {
              "min": {
                "title": "Vector2D",
                "default": {
                  "x": 0,
                  "y": 0
                },
                "type": "object",
                "properties": {
                  "x": {
                    "type": "number",
                    "default": 0
                  },
                  "y": {
                    "type": "number",
                    "default": 0
                  }
                },
                "required": [
                  "x",
                  "y"
                ]
              },
              "max": {
                "title": "Vector2D",
                "default": {
                  "x": 0,
                  "y": 0
                },
                "type": "object",
                "properties": {
                  "x": {
                    "type": "number",
                    "default": 0
                  },
                  "y": {
                    "type": "number",
                    "default": 0
                  }
                },
                "required": [
                  "x",
                  "y"
                ]
              },
              "bIsValid": {
                "type": "boolean",
                "default": false
              }
            },
            "required": [
              "min",
              "max",
              "bIsValid"
            ]
          }
        },
        "required": [
          "file_path",
          "region"
        ],
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "title": "HeightmapExport",
            "description": "The file, its size in samples and the numbers to place it again.",
            "type": "object",
            "properties": {
              "max_z": {
                "type": "number",
                "default": 0
              },
              "min_z": {
                "type": "number",
                "description": "Lowest world Z in the file, cm.",
                "default": 0
              },
              "z_offset": {
                "type": "number",
                "description": "World Z of the value 32768.",
                "default": 0
              },
              "z_scale": {
                "type": "number",
                "description": "Landscape Z scale: a value of 32768 + 128 * n lies n * z_scale cm above z_offset.",
                "default": 0
              },
              "cell_size": {
                "type": "number",
                "description": "cm between samples (the landscape X scale).",
                "default": 0
              },
              "min_y": {
                "type": "number",
                "default": 0
              },
              "min_x": {
                "type": "number",
                "description": "World X of the first sample.",
                "default": 0
              },
              "height": {
                "type": "integer",
                "description": "Samples along Y.",
                "default": 0
              },
              "width": {
                "type": "integer",
                "description": "Samples along X.",
                "default": 0
              },
              "file_path": {
                "type": "string",
                "default": ""
              }
            }
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    },
    {
      "description": "Cuts a road, path, river bed or trench along a spline actor that is placed in the level,\nand optionally paints a layer along it. The cut is one height patch and the paint one\npaint patch, each undoable on its own.",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.corridor_from_spline",
      "inputSchema": {
        "type": "object",
        "properties": {
          "actor_label": {
            "type": "string",
            "description": "Outliner label of an actor with a spline component, such as a Blueprint road spline or any actor with a Spline component."
          },
          "half_width": {
            "type": "number",
            "description": "Flat half width of the corridor in cm."
          },
          "falloff": {
            "type": "number",
            "description": "Width in cm of the slope back to the existing terrain."
          },
          "crown": {
            "type": "number",
            "description": "Extra cm at the centre line, for road camber. 0 for flat."
          },
          "follow_terrain": {
            "type": "boolean",
            "description": "True: the centre line follows the ground under the spline, smoothed so bumps are levelled. False: it follows the spline's own height."
          },
          "depth": {
            "type": "number",
            "description": "cm the centre line is lowered below that height, for example 150 for a river bed or 0 for a road."
          },
          "paint_layer": {
            "type": "string",
            "description": "Paint layer for the corridor surface, empty for no paint."
          },
          "paint_half_width": {
            "type": "number",
            "description": "Half width of the paint in cm; 0 uses half_width."
          },
          "paint_falloff": {
            "type": "number",
            "description": "Soft edge of the paint in cm."
          }
        },
        "required": [
          "actor_label",
          "half_width",
          "falloff",
          "crown",
          "follow_terrain",
          "depth",
          "paint_layer",
          "paint_half_width",
          "paint_falloff"
        ],
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "title": "SplineCorridorResult",
            "description": "The height edit, the paint edit id and the spline length.",
            "type": "object",
            "properties": {
              "length": {
                "type": "number",
                "description": "Spline length in cm.",
                "default": 0
              },
              "samples": {
                "type": "integer",
                "description": "Points taken along the spline.",
                "default": 0
              },
              "paint_edit_id": {
                "type": "string",
                "description": "The paint edit along the corridor, empty when none was painted.",
                "default": ""
              },
              "height": {
                "title": "EditResult",
                "description": "The height edit; its edit_id undoes the cut.",
                "default": {
                  "max_lower": 0,
                  "max_raise": 0,
                  "max_y": 0,
                  "max_x": 0,
                  "min_y": 0,
                  "min_x": 0,
                  "cells_changed": 0,
                  "edit_id": ""
                },
                "type": "object",
                "properties": {
                  "max_lower": {
                    "type": "number",
                    "default": 0
                  },
                  "max_raise": {
                    "type": "number",
                    "default": 0
                  },
                  "max_y": {
                    "type": "number",
                    "default": 0
                  },
                  "max_x": {
                    "type": "number",
                    "default": 0
                  },
                  "min_y": {
                    "type": "number",
                    "default": 0
                  },
                  "min_x": {
                    "type": "number",
                    "default": 0
                  },
                  "cells_changed": {
                    "type": "integer",
                    "default": 0
                  },
                  "edit_id": {
                    "type": "string",
                    "description": "Pass to undo_edit. Empty when nothing changed.",
                    "default": ""
                  }
                }
              }
            }
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    },
    {
      "description": "Paints layers over a whole area by rules on slope, height and concavity, in one\nundoable paint patch: rock on steep slopes, snow above a height, gravel in gullies, grass\neverywhere else. Later rules lie on top of earlier ones, so list the base layer first and\nthe specific ones after it. The terrain is analysed as it is now, edits included; run it\nagain after sculpting (undo the old auto paint first).",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.auto_paint",
      "inputSchema": {
        "type": "object",
        "properties": {
          "rules": {
            "type": "array",
            "items": {
              "title": "PaintRule",
              "type": "object",
              "properties": {
                "strength": {
                  "type": "number",
                  "description": "0..1 coverage where the rule matches fully. 0 is treated as 1.",
                  "default": 0
                },
                "concavity_blend": {
                  "type": "number",
                  "default": 0
                },
                "max_concavity": {
                  "type": "number",
                  "default": 0
                },
                "min_concavity": {
                  "type": "number",
                  "description": "cm the ground lies below its surroundings: positive in gullies and hollows, negative on ridges.",
                  "default": 0
                },
                "height_blend": {
                  "type": "number",
                  "description": "cm over which the layer fades out beyond the height range.",
                  "default": 0
                },
                "max_height": {
                  "type": "number",
                  "default": 0
                },
                "min_height": {
                  "type": "number",
                  "description": "World Z in cm.",
                  "default": 0
                },
                "slope_blend": {
                  "type": "number",
                  "description": "Degrees over which the layer fades out beyond the slope range.",
                  "default": 0
                },
                "max_slope": {
                  "type": "number",
                  "default": 0
                },
                "min_slope": {
                  "type": "number",
                  "description": "Degrees, 0 flat to 90 vertical.",
                  "default": 0
                },
                "layer": {
                  "type": "string",
                  "description": "Paint layer name from get_landscape_info.",
                  "default": ""
                }
              }
            },
            "description": "The rules, base layer first. A rule without any range covers the whole region."
          },
          "region": {
            "title": "Box2D",
            "description": "World rectangle to paint (min and max x, y in cm). All 0 paints the whole loaded landscape. The paint grid has at most 1024 texels per side and texels no finer than the landscape cells: a 1 km area gets 1 m texels, larger areas coarser ones, so paint large worlds region by region for detail.",
            "type": "object",
            "properties": {
              "min": {
                "title": "Vector2D",
                "default": {
                  "x": 0,
                  "y": 0
                },
                "type": "object",
                "properties": {
                  "x": {
                    "type": "number",
                    "default": 0
                  },
                  "y": {
                    "type": "number",
                    "default": 0
                  }
                },
                "required": [
                  "x",
                  "y"
                ]
              },
              "max": {
                "title": "Vector2D",
                "default": {
                  "x": 0,
                  "y": 0
                },
                "type": "object",
                "properties": {
                  "x": {
                    "type": "number",
                    "default": 0
                  },
                  "y": {
                    "type": "number",
                    "default": 0
                  }
                },
                "required": [
                  "x",
                  "y"
                ]
              },
              "bIsValid": {
                "type": "boolean",
                "default": false
              }
            },
            "required": [
              "min",
              "max",
              "bIsValid"
            ]
          },
          "concavity_radius": {
            "type": "number",
            "description": "Distance in cm over which concavity compares the ground with its surroundings, for example 800. Unused when no rule has a concavity range."
          }
        },
        "required": [
          "rules",
          "region",
          "concavity_radius"
        ],
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "title": "AutoPaintResult",
            "description": "The paint edit, its texel size and the share of the region each layer covers.",
            "type": "object",
            "properties": {
              "coverage": {
                "type": "object",
                "additionalProperties": {
                  "type": "number"
                },
                "description": "Share of the region each layer covers, 0..1.",
                "default": {}
              },
              "max_y": {
                "type": "number",
                "default": 0
              },
              "max_x": {
                "type": "number",
                "default": 0
              },
              "min_y": {
                "type": "number",
                "default": 0
              },
              "min_x": {
                "type": "number",
                "default": 0
              },
              "texel_size": {
                "type": "number",
                "description": "cm between paint texels.",
                "default": 0
              },
              "texels": {
                "type": "integer",
                "description": "Paint texels that received a layer.",
                "default": 0
              },
              "edit_id": {
                "type": "string",
                "description": "Pass to undo_edit.",
                "default": ""
              }
            }
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    },
    {
      "description": "Paints landscape layers with a new weight patch actor (outliner folder GroundPaint).\nThe engine blends the strokes with the existing paint and keeps the weights normalized, so\nto remove a layer from an area paint another layer over it, or undo the stroke.",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.paint_layers",
      "inputSchema": {
        "type": "object",
        "properties": {
          "ops": {
            "type": "array",
            "items": {
              "title": "PaintOp",
              "type": "object",
              "properties": {
                "strength": {
                  "type": "number",
                  "description": "0..1 coverage at full weight. 0 is treated as 1.",
                  "default": 0
                },
                "falloff": {
                  "type": "number",
                  "description": "Width of the soft edge, outside the shape.",
                  "default": 0
                },
                "half_width": {
                  "type": "number",
                  "default": 0
                },
                "radius": {
                  "type": "number",
                  "default": 0
                },
                "points": {
                  "type": "array",
                  "items": {
                    "title": "Vector",
                    "type": "object",
                    "properties": {
                      "x": {
                        "type": "number",
                        "default": 0
                      },
                      "y": {
                        "type": "number",
                        "default": 0
                      },
                      "z": {
                        "type": "number",
                        "default": 0
                      }
                    },
                    "required": [
                      "x",
                      "y",
                      "z"
                    ]
                  },
                  "default": []
                },
                "shape": {
                  "type": "string",
                  "default": ""
                },
                "layer": {
                  "type": "string",
                  "description": "Paint layer name from get_landscape_info.",
                  "default": ""
                }
              }
            },
            "description": "The strokes. Strokes of one layer are merged by maximum."
          }
        },
        "required": [
          "ops"
        ],
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "title": "EditResult",
            "description": "The patch extent and the number of mask texels written.",
            "type": "object",
            "properties": {
              "max_lower": {
                "type": "number",
                "default": 0
              },
              "max_raise": {
                "type": "number",
                "default": 0
              },
              "max_y": {
                "type": "number",
                "default": 0
              },
              "max_x": {
                "type": "number",
                "default": 0
              },
              "min_y": {
                "type": "number",
                "default": 0
              },
              "min_x": {
                "type": "number",
                "default": 0
              },
              "cells_changed": {
                "type": "integer",
                "default": 0
              },
              "edit_id": {
                "type": "string",
                "description": "Pass to undo_edit. Empty when nothing changed.",
                "default": ""
              }
            }
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    },
    {
      "description": "Applies height edits in order on one shared region and lays the result over the landscape\nas a new height patch actor (outliner folder GroundHeight). Batch related edits in one\ncall: each call exports the heightmap and adds one patch.",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.edit_heights",
      "inputSchema": {
        "type": "object",
        "properties": {
          "ops": {
            "type": "array",
            "items": {
              "title": "TerrainOp",
              "type": "object",
              "properties": {
                "iterations": {
                  "type": "integer",
                  "default": 0
                },
                "seed": {
                  "type": "integer",
                  "default": 0
                },
                "wavelength": {
                  "type": "number",
                  "default": 0
                },
                "amount": {
                  "type": "number",
                  "default": 0
                },
                "crown": {
                  "type": "number",
                  "description": "Extra cm at the corridor centre, for road camber.",
                  "default": 0
                },
                "falloff": {
                  "type": "number",
                  "description": "Width of the blend back to the existing terrain.",
                  "default": 0
                },
                "half_width": {
                  "type": "number",
                  "description": "Flat half width of a corridor.",
                  "default": 0
                },
                "radius": {
                  "type": "number",
                  "default": 0
                },
                "height": {
                  "type": "number",
                  "description": "Target world Z in cm.",
                  "default": 0
                },
                "points": {
                  "type": "array",
                  "items": {
                    "title": "Vector",
                    "type": "object",
                    "properties": {
                      "x": {
                        "type": "number",
                        "default": 0
                      },
                      "y": {
                        "type": "number",
                        "default": 0
                      },
                      "z": {
                        "type": "number",
                        "default": 0
                      }
                    },
                    "required": [
                      "x",
                      "y",
                      "z"
                    ]
                  },
                  "default": []
                },
                "kind": {
                  "type": "string",
                  "default": ""
                }
              }
            },
            "description": "The edits, applied in list order."
          }
        },
        "required": [
          "ops"
        ],
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "title": "EditResult",
            "description": "The touched region and the largest raise and lowering in cm.",
            "type": "object",
            "properties": {
              "max_lower": {
                "type": "number",
                "default": 0
              },
              "max_raise": {
                "type": "number",
                "default": 0
              },
              "max_y": {
                "type": "number",
                "default": 0
              },
              "max_x": {
                "type": "number",
                "default": 0
              },
              "min_y": {
                "type": "number",
                "default": 0
              },
              "min_x": {
                "type": "number",
                "default": 0
              },
              "cells_changed": {
                "type": "integer",
                "default": 0
              },
              "edit_id": {
                "type": "string",
                "description": "Pass to undo_edit. Empty when nothing changed.",
                "default": ""
              }
            }
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    },
    {
      "description": "Returns the landscape world Z in cm at each (x, y) position, bilinearly interpolated.\nPositions off the loaded landscape return the landscape base Z (get_landscape_info base_z).\nPoints far apart are read tile by tile, so they may lie anywhere on a large landscape.",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.sample_heights",
      "inputSchema": {
        "type": "object",
        "properties": {
          "points": {
            "type": "array",
            "items": {
              "title": "Vector2D",
              "type": "object",
              "properties": {
                "x": {
                  "type": "number",
                  "default": 0
                },
                "y": {
                  "type": "number",
                  "default": 0
                }
              },
              "required": [
                "x",
                "y"
              ]
            }
          }
        },
        "required": [
          "points"
        ],
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "type": "array",
            "items": {
              "type": "number"
            }
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    },
    {
      "description": "Lists the edits of this toolset that are loaded in the level, oldest first, so earlier\nedits can be undone after a restart.",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.list_edits",
      "inputSchema": {
        "type": "object",
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "type": "array",
            "items": {
              "title": "EditInfo",
              "type": "object",
              "properties": {
                "max_y": {
                  "type": "number",
                  "default": 0
                },
                "max_x": {
                  "type": "number",
                  "default": 0
                },
                "min_y": {
                  "type": "number",
                  "default": 0
                },
                "min_x": {
                  "type": "number",
                  "default": 0
                },
                "priority": {
                  "type": "number",
                  "description": "Higher applies later (on top).",
                  "default": 0
                },
                "layer": {
                  "type": "string",
                  "description": "Edit layer the patch is bound to; \"-Null-\" means unbound.",
                  "default": ""
                },
                "actor": {
                  "type": "string",
                  "description": "Actor label in the outliner.",
                  "default": ""
                },
                "kind": {
                  "type": "string",
                  "description": "height or paint.",
                  "default": ""
                },
                "edit_id": {
                  "type": "string",
                  "description": "Pass to undo_edit.",
                  "default": ""
                }
              }
            },
            "description": "One entry per height or paint patch actor."
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    },
    {
      "description": "Returns extent, height range, material, paint layers and edit layers of the landscape.",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.get_landscape_info",
      "inputSchema": {
        "type": "object",
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "title": "LandscapeInfo",
            "type": "object",
            "properties": {
              "edit_layers": {
                "type": "array",
                "items": {
                  "type": "string"
                },
                "description": "All edit layers as \"name (class)\", in layer order.",
                "default": []
              },
              "patch_layer": {
                "type": "string",
                "description": "Landscape Patch edit layer the edits go to. Empty until the first edit creates one.",
                "default": ""
              },
              "paint_layers": {
                "type": "array",
                "items": {
                  "type": "string"
                },
                "default": []
              },
              "material": {
                "type": "string",
                "default": ""
              },
              "proxy_count": {
                "type": "integer",
                "description": "Loaded proxies of this landscape (World Partition cells).",
                "default": 0
              },
              "max_z": {
                "type": "number",
                "description": "Highest world Z the heightmap can store.",
                "default": 0
              },
              "min_z": {
                "type": "number",
                "description": "Lowest world Z the heightmap can store.",
                "default": 0
              },
              "base_z": {
                "type": "number",
                "description": "World Z of a texel at the landscape's zero height.",
                "default": 0
              },
              "cell_size": {
                "type": "number",
                "description": "Distance between height samples.",
                "default": 0
              },
              "max_y": {
                "type": "number",
                "default": 0
              },
              "max_x": {
                "type": "number",
                "default": 0
              },
              "min_y": {
                "type": "number",
                "default": 0
              },
              "min_x": {
                "type": "number",
                "default": 0
              },
              "landscape_count": {
                "type": "integer",
                "description": "Loaded Landscape actors in the level. Use select_landscape when more than one.",
                "default": 0
              },
              "landscape": {
                "type": "string",
                "description": "Actor label of the Landscape the tools work on.",
                "default": ""
              }
            }
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    },
    {
      "description": "Chooses which Landscape the tools work on when the level holds several.",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.select_landscape",
      "inputSchema": {
        "type": "object",
        "properties": {
          "label": {
            "type": "string",
            "description": "Actor label of a loaded Landscape, as shown in the outliner. Empty selects the first loaded Landscape again."
          }
        },
        "required": [
          "label"
        ],
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "title": "LandscapeInfo",
            "description": "The selected landscape, like get_landscape_info.",
            "type": "object",
            "properties": {
              "edit_layers": {
                "type": "array",
                "items": {
                  "type": "string"
                },
                "description": "All edit layers as \"name (class)\", in layer order.",
                "default": []
              },
              "patch_layer": {
                "type": "string",
                "description": "Landscape Patch edit layer the edits go to. Empty until the first edit creates one.",
                "default": ""
              },
              "paint_layers": {
                "type": "array",
                "items": {
                  "type": "string"
                },
                "default": []
              },
              "material": {
                "type": "string",
                "default": ""
              },
              "proxy_count": {
                "type": "integer",
                "description": "Loaded proxies of this landscape (World Partition cells).",
                "default": 0
              },
              "max_z": {
                "type": "number",
                "description": "Highest world Z the heightmap can store.",
                "default": 0
              },
              "min_z": {
                "type": "number",
                "description": "Lowest world Z the heightmap can store.",
                "default": 0
              },
              "base_z": {
                "type": "number",
                "description": "World Z of a texel at the landscape's zero height.",
                "default": 0
              },
              "cell_size": {
                "type": "number",
                "description": "Distance between height samples.",
                "default": 0
              },
              "max_y": {
                "type": "number",
                "default": 0
              },
              "max_x": {
                "type": "number",
                "default": 0
              },
              "min_y": {
                "type": "number",
                "default": 0
              },
              "min_x": {
                "type": "number",
                "default": 0
              },
              "landscape_count": {
                "type": "integer",
                "description": "Loaded Landscape actors in the level. Use select_landscape when more than one.",
                "default": 0
              },
              "landscape": {
                "type": "string",
                "description": "Actor label of the Landscape the tools work on.",
                "default": ""
              }
            }
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    },
    {
      "description": "Checks whether the open level is ready for landscape edits, without changing anything:\na Landscape is loaded, its height readback works, Play-In-Editor is not running, and which\npatch edit layer and paint layers exist. Call it first and fix the listed issues.",
      "name": "world_ground_toolset.toolsets.landscape_tools.LandscapeTools.check_landscape",
      "inputSchema": {
        "type": "object",
        "additionalProperties": false
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "returnValue": {
            "title": "LandscapeCheck",
            "description": "ready plus the blocking issues and hints.",
            "type": "object",
            "properties": {
              "notes": {
                "type": "array",
                "items": {
                  "type": "string"
                },
                "description": "Non-blocking hints.",
                "default": []
              },
              "issues": {
                "type": "array",
                "items": {
                  "type": "string"
                },
                "description": "Blocking problems. Empty when ready.",
                "default": []
              },
              "edits": {
                "type": "integer",
                "description": "Patch actors of this toolset in the level, see list_edits.",
                "default": 0
              },
              "play_in_editor": {
                "type": "boolean",
                "description": "True while Play-In-Editor runs; edits are refused then.",
                "default": false
              },
              "readback_ready": {
                "type": "boolean",
                "description": "A height read at the landscape centre returned real data.",
                "default": false
              },
              "paint_layers": {
                "type": "array",
                "items": {
                  "type": "string"
                },
                "default": []
              },
              "patch_layer": {
                "type": "string",
                "description": "Existing Landscape Patch edit layer, or empty when the first edit will create one.",
                "default": ""
              },
              "proxy_count": {
                "type": "integer",
                "default": 0
              },
              "landscape_count": {
                "type": "integer",
                "default": 0
              },
              "landscape": {
                "type": "string",
                "default": ""
              },
              "ready": {
                "type": "boolean",
                "description": "True when edits can run right away.",
                "default": false
              }
            }
          }
        },
        "required": [
          "returnValue"
        ]
      },
      "annotations": {
        "accessMode": "execute"
      }
    }
  ]
}
```
