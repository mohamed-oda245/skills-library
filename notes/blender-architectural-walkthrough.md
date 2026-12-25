# NOTE, not a skill. blender-architectural-walkthrough

Status: note, not a skill. Demoted 25 Dec 2026 after the folder test. Kept because the sequence is right; not to be called a skill, and a render must never be promised from a box that has no Blender on it.

## Why it was demoted (test of 25 Dec 2026)

Tested on a plan neither this note nor its sibling had seen: Ora's own ZED West brochure, downloaded fresh from
https://ebrochures.ora-egypt.com/assets/documents/ZED%20West/ZED%20-%20The%20U%20-%20New%20Release.pdf
page 32, unit 1 BED A, printed room dimensions living and dining 3.00 x 8.25, kitchen 2.70 x 2.75, master bedroom 3.20 x 3.80, bathroom 2.30 x 2.40, total area 71 m2.

1. There is no code here. This folder held one 2,784-byte SKILL.md, uploaded twice as SKILL.md and "SKILL (3).md". Nothing runs on a new plan; every step is a person modelling in Blender and FreeCAD by hand.
2. The plan is a picture, not geometry. pdfimages reports the plan on page 32 as a 162 by 199 pixel raster image, and the largest plan image in the 82-page brochure is 710 pixels wide. Walls and openings cannot come out of that without tracing, so the geometry is hand work from the first step.
3. The render half cannot run in the agent environment: no Blender, no FreeCAD, no ezdxf; available are numpy 2.2.6, matplotlib 3.10.9, cairo, PIL, pdftotext, pdftoppm, ffmpeg. The render claim was never tested there and must not be repeated as if it had been.

## The original text, unchanged

---
name: blender-architectural-walkthrough
description: Turn a published floor plan and brochure into a 360 walkthrough, stills and a continuous video, using only free software (Blender, FreeCAD, ezdxf, ffmpeg, a web viewer). Use for real-estate unit tours, building tours, or any client link that has to show a space that does not exist yet.
---

# Architectural walkthrough on free tools

## Rule before anything
The plan is the source of truth. Areas, room names, unit types and dimensions come from the developer's brochure or plan, read with pdftotext. If a number is not printed, it does not go in the model. An invented layout is a whole build thrown away.

## Steps

1. **Read the plan.** `pdftotext brochure.pdf -` and find the unit type, the areas, the room list. Write them into one JSON: floors, units, rooms, dimensions. Everything downstream reads that file, so a correction is one edit, not ten.

2. **Build the geometry.** FreeCAD for walls and openings when the plan gives dimensions, or the headless AutoCAD MCP to write a DXF from the same numbers. Export glTF or DXF.

3. **Import into Blender** and model what the plan does not: ceilings, door swings, window reveals. Keep one unit in one collection so a floor can be duplicated rather than rebuilt.

4. **Materials and light.** Pick one time of day and match it in every room, so the rooms look like one building. Save the camera and the light rig as a scene preset.

5. **Stills.** One fixed camera per room, same lens and height, rendered with Cycles or EEVEE. These are the images the client compares to the brochure.

6. **Dusk pass.** Same scene, same cameras, only the light and the exposure change. Do not move geometry between day and dusk, or the room will look like a different room.

7. **360 panorama.** Render an equirectangular frame per room from the room's centre, or render six cube faces and stitch them. Keep the panorama's horizontal centre on the room's main view, not on a corner.

8. **Video.** A single camera path through the unit, frames to ffmpeg. One continuous move reads as a walk. Cuts read as a slideshow.

9. **Publish.** Pannellum for one panorama, Marzipano or Photo Sphere Viewer for a tour with hotspots, three.js or model-viewer when the client should move through the model. Arabic copy, right to left, and the unit's real areas printed beside it.

## Quality gate
Look at the rendered frame yourself before it ships. Check the room against the plan: every room in the plan exists, no room exists that is not in the plan, and the daylight and dusk frames line up when flipped between.

## Honest limits
One machine renders everything, so a whole building is slow. Free tools have no equivalent of the paid interior asset libraries, so staging is modelled, not dropped in.
