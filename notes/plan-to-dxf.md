# NOTE, not a skill. plan-to-dxf

Status: note, not a skill. Demoted 25 Dec 2026 after the folder test. Kept because the method is still right; not to be called a skill or promised as an automated pipeline.

## Why it was demoted (test of 25 Dec 2026)

Tested on a plan neither this note nor its sibling had seen: Ora's own ZED West brochure, downloaded fresh from
https://ebrochures.ora-egypt.com/assets/documents/ZED%20West/ZED%20-%20The%20U%20-%20New%20Release.pdf
page 32, unit 1 BED A, which prints its room dimensions (living and dining 3.00 x 8.25, kitchen 2.70 x 2.75, master bedroom 3.20 x 3.80, bathroom 2.30 x 2.40, total area 71 m2, garden avg 23 m2).

1. There is no code here. This folder held one 2,015-byte SKILL.md of prose steps. On a new plan there is nothing to run: the walls are placed by a person reading the plan, which is the fail condition the test set.
2. The plan is a picture, not geometry. pdfimages on page 32 reports the plan as a 162 by 199 pixel raster image, and the largest plan image anywhere in that 82-page brochure is 710 pixels wide. No wall or opening can be extracted from a 162-pixel plan without someone tracing it by hand. That single fact is why the approach is manual and why it will stay manual on this class of source.
3. The printed numbers can be read automatically with pdftotext, and everything after that is hand work.

The render half of the sibling note cannot run in the agent environment at all: no Blender, no FreeCAD, no ezdxf, only numpy, matplotlib, cairo, PIL, pdftotext, pdftoppm and ffmpeg.

## The original text, unchanged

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
