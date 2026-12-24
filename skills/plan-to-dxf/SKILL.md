---
name: plan-to-dxf
description: Turn a published floor plan into a real DXF drawing with no CAD licence, using the headless AutoCAD MCP (ezdxf backend) or ezdxf directly. Use when a plan has to become geometry for a 3D build, a quantity takeoff, or a drawing a client can open.
---

# Plan to DXF with no CAD licence

## What this uses
- `autocad-mcp-pro` in headless mode (MIT, https://github.com/U-C4N/Autocad-MCP), engine ezdxf.
- ezdxf directly (MIT, https://github.com/mozman/ezdxf) when a script is simpler than a tool call.

No AutoCAD, no licence, no card.

## Steps

1. **Get the numbers first.** pdftotext the brochure or plan, find the unit type, the internal areas, the wall lengths if they are printed, and the room list. Do not scale off a picture and call it measured.

2. **Set the frame.** Pick the origin (a corner of the unit), the units (millimetres), and the layers you will use: walls, openings, dimensions, labels, furniture. Write them down before drawing.

3. **Draw the walls** as closed polylines on the wall layer, at the printed thickness. Openings as gaps plus a lintel line, not as a filled block, so a later reader can see the door.

4. **Dimension** every wall the plan dimensions. If the plan does not dimension a wall, label it as assumed rather than inventing a number.

5. **Label rooms** with the plan's own names and areas. Arabic labels need a text style with a font that has the glyphs.

6. **Check before export.** Count entities, close all polylines, confirm the drawing extents match the unit's printed area. A DXF whose area does not match the brochure is wrong, whatever it looks like.

7. **Export and hand off.** Save as DXF. FreeCAD opens it, Blender imports it, any CAD package opens it. Keep the JSON of numbers beside the DXF so the geometry can be rebuilt.

## Limits
Headless mode has no 3D solids, no AutoLISP, no DWG, and no rendering without the `[pdf]` extra. For a full construction set, the drawing side is where a paid CAD seat still earns its money.
