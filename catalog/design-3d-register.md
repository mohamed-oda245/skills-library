# Design and 3D MCP register

Compiled 24 Dec 2026 for Mohamed. Every repo URL below was fetched and read that day; star counts and licences are what the page showed. Prices were read from the vendor's own page on the same day, and where a page would not give a number that is said plainly instead of filled in.

Standing rule applied: free only. Nothing here needs a card. Everything in the working list runs with no commercial software installed.

- Working list: 17 entries, runs with no paid software.
- Blocked: 6 MCP servers that need a commercial app or a metered paid service, plus the live AutoCAD mode.
- Claude design skills and add-ons: 11 entries, section 6.
- Free alternatives to the paid apps: section 3, with the honest limits.

---

## 1. Working list: runs with no commercial software

| # | Name | What it does | App it needs | App cost | Code licence | Repo | No paid software needed? |
|---|---|---|---|---|---|---|---|
| 1 | MCP for Blender | Drives Blender from Claude: create and edit objects, materials, cameras, run Python, render | Blender 4.x | Free (GPL, blender.org) | GPL-3.0 | https://github.com/ahujasid/mcp-for-blender | Yes |
| 2 | FreeCAD MCP | Controls FreeCAD: build and edit parametric models, run scripts, inspect documents, FEM | FreeCAD 1.x | Free (LGPL-2.1, freecad.org) | MIT | https://github.com/neka-nat/freecad-mcp | Yes |
| 3 | AutoCAD MCP (headless mode) | 240+ drawing tools: draw, edit, read DWG/DXF, floor plans, takeoffs. Runs on ezdxf with no AutoCAD | None in headless mode | Free in headless mode | MIT | https://github.com/U-C4N/Autocad-MCP | Yes, headless only (see note) |
| 4 | ezdxf | Python library that reads and writes DXF; the engine under the headless AutoCAD MCP | None | Free | MIT | https://github.com/mozman/ezdxf | Yes |
| 5 | OpenSCAD MCP Server | Renders PNG previews and STL from OpenSCAD source, so the agent can see the shape and iterate | OpenSCAD (ships a WASM build) | Free (openscad.org) | MIT | https://github.com/fboldo/openscad-mcp-server | Yes |
| 6 | OpenSCAD | Script-driven solid modelling; good for simple, dimensioned parts | None | Free | GPL (repo says Other, see LICENCE) | https://github.com/openscad/openscad | Yes |
| 7 | Sverchok | Node-based parametric modelling inside Blender; the free answer to Grasshopper | Blender | Free | GPL-3.0 | https://github.com/nortikin/sverchok | Yes |
| 8 | rhino3dm | Reads and writes Rhino .3dm and other 3D formats in Python, JS and .NET, with no Rhino installed | None | Free | MIT | https://github.com/mcneel/rhino3dm | Yes |
| 9 | glTF-Transform | Cleans, compresses and repacks glTF/GLB for the web viewer | None | Free | MIT | https://github.com/donmccurdy/glTF-Transform | Yes |
| 10 | three.js | The 3D engine our walkthrough pages already run on | None | Free | MIT | https://github.com/mrdoob/three.js | Yes |
| 11 | model-viewer | One web component for a 3D model on a page, with AR on phones | None | Free | Apache-2.0 | https://github.com/google/model-viewer | Yes |
| 12 | A-Frame | Declarative WebXR scenes; fastest way to put a scene in a browser or headset | None | Free | MIT | https://github.com/aframevr/aframe | Yes |
| 13 | Marzipano | 360 panorama and tour viewer, Google's; hotspot tours | None | Free | Apache-2.0 | https://github.com/google/marzipano | Yes |
| 14 | Pannellum | Lightweight 360 viewer, one file, embeddable | None | Free | MIT | https://github.com/mpetroff/pannellum | Yes |
| 15 | Photo Sphere Viewer | 360 and virtual tour viewer with a plugin set (markers, maps, video) | None | Free | MIT | https://github.com/mistic100/Photo-Sphere-Viewer | Yes |
| 16 | ComfyUI + comfy-mcp | Local image generation and img2img; the MCP lets an agent run workflows and get images back | ComfyUI (local, needs a GPU) | Free | ComfyUI GPL-3.0, comfy-mcp dual-licensed | https://github.com/Comfy-Org/ComfyUI and https://github.com/Comfy-Org/comfy-mcp | Yes |
| 17 | Unreal Engine 5 + unreal-mcp | Real-time walkthroughs at the top end; MCP drives the editor over Python remote execution | Unreal Engine | Free, 5% royalty only above $1M lifetime gross per product (unrealengine.com/en-US/license) | MIT (the MCP) | https://github.com/runreal/unreal-mcp | Yes, but needs a heavy workstation |

Note on #3: the same package also has a live mode that drives an installed AutoCAD over COM on Windows. Live mode is blocked (see section 2). On macOS and Linux it edits DXF with no AutoCAD at all; on Windows set `AUTOCAD_MCP_BACKEND=ezdxf`. Headless does not render unless the `[pdf]` extra is installed.

---

## 2. Blocked by commercial licence

These are listed so the cost is known the day there is money. None of them can be used today.

| # | Name | What it does | App it needs | Cost read from the vendor | Code licence | Repo |
|---|---|---|---|---|---|---|
| 1 | 3ds Max MCP | Drives 3ds Max: scene, modelling, materials, render setup | 3ds Max 2023 to 2027, Windows only | Not verified. The Autodesk page served template placeholders (`{{PRICE}}`) instead of numbers, so no figure is quoted here | MIT | https://github.com/cl0nazepamm/3dsmax-mcp |
| 2 | Rhino MCP (RhinoAI) | Drives Rhino 8 from Claude | Rhino 8 | US$995 for one commercial seat (rhino3d.com/sales, 24 Dec 2026) | MIT | https://github.com/mcneel/RhinoAI (RhinoMCP redirects here) |
| 3 | SketchUp MCP | Drives SketchUp through a Ruby extension | SketchUp Pro desktop | Go US$10.75 and Pro US$33.25 per user per month billed annually (sketchup.com plans page). Extensions are listed under Pro only, and the MCP is an extension | No licence file in the repo | https://github.com/mhyrr/sketchup-mcp |
| 4 | Revit MCP | Drives Revit; needs the companion plugin | Revit | Starting at US$251 per month (autodesk.com Revit overview) | MIT | https://github.com/mcp-servers-for-revit/revit-mcp |
| 5 | Archicad MCP | Drives Archicad | Archicad | Not verified | MIT | https://github.com/joacos/archicad-mcp |
| 6 | AutoCAD MCP, live mode | Same server, COM mode against installed AutoCAD | AutoCAD | Starting at US$175 per month (autodesk.com AutoCAD overview) | MIT | https://github.com/U-C4N/Autocad-MCP |
| 7 | Meshy MCP | Text and image to 3D model, textures, rigging | None, but it calls a metered service | Needs a Meshy account with paid credits; the credit price was not checked | MIT (the server) | https://github.com/meshy-dev/meshy-mcp-server |

Student and education licences exist for Autodesk and SketchUp, and they are free, but they are tied to eligibility verification and they forbid commercial use, so they are not a route to client work.

---

## 3. Free alternatives to the paid apps

The mapping, with what each one actually does and where it stops.

### AutoCAD becomes FreeCAD, plus the headless AutoCAD MCP, plus Sweet Home 3D

- **FreeCAD** (free, LGPL-2.1): parametric modelling with a real constraint sketcher, dimensions that drive the model, and a TechDraw page for 2D drawings. This is the closest free equivalent for plans and dimensions. Limit: the sketcher and the drawing workbench are slower than AutoCAD for pure 2D drafting, the UI is not forgiving, and drawing a full construction set in it is a day's work, not an hour's. It does not open DWG natively.
- **AutoCAD MCP in headless mode** (MIT, ezdxf): produces DXF, which every CAD package opens. Limit: no DWG, no 3D solids, no AutoLISP, no rendering unless the `[pdf]` extra is installed.
- **Sweet Home 3D** (free, sweethome3d.com): drag walls, drop furniture, walk the result in 3D, export a plan and a photo. Limit: it is a furniture and layout tool, not a modelling tool. No custom geometry, no materials worth showing a client, no parametric control. Use it when the shape is a simple box and the point is speed.

### 3ds Max becomes Blender

- **Blender** (free, GPL, blender.org): modelling, UV, materials, Cycles and EEVEE rendering, camera animation, and video output through ffmpeg. This covers the whole 3ds Max job for our work. Limit: the asset libraries and the third-party render plugins that make 3ds Max fast for interiors (V-Ray, Corona, Forest Pack) do not exist for Blender in the same form. Cycles is good but slower to a clean interior without practice, and there is no one-click interior staging library.

### Rhino becomes Blender with Sverchok, plus FreeCAD, plus rhino3dm

- **Sverchok** (free, GPL-3.0): node graph modelling inside Blender, the Grasshopper way of working. Limit: it is a community project with a thinner node set than Grasshopper, and the learning curve is real.
- **FreeCAD**: for the precision and drawing side that Rhino users keep Rhino for.
- **rhino3dm** (MIT): opens and writes .3dm files without a Rhino licence, so a client's Rhino model is not a dead end.
- Limit overall: NURBS modelling of the Rhino kind is the one thing none of these do as well. FreeCAD does NURBS, but slowly and without Rhino's surface tools.

### SketchUp becomes SketchUp Free (verified) and Blender

SketchUp Free was checked on Trimble's own page on 24 Dec 2026 (sketchup.com/en/plans-and-pricing/sketchup-free). What the page says it includes:

- The core 3D modeller running in the browser (SketchUp for Web).
- Import SKP, JPG and PNG. Export SKP, PNG and STL.
- 10 GB of Trimble Connect cloud storage.

What that means in practice:

- It exists and it is genuinely free, with no card. It runs at app.sketchup.com, and projects live in Trimble Connect, so it needs a free Trimble account sign-in.
- It is web only. The paid plans page lists the desktop modeller, LayOut, PreDesign and "1000+ extensions" under Pro, so none of that is in Free. The SketchUp MCP is a Ruby extension, so it cannot run on SketchUp Free at all.
- No DWG import or export on Free, and no LayOut, so no drawing set out of it.
- For our work: useful for a fast massing check or opening a client's .skp, not for producing a walkthrough.

**Blender is the stronger free option** for anything we would show: it models, textures, lights, renders and animates, and it is the same app the rest of the route runs on.

### Panorama and tour viewers

All free and open source, all verified: Pannellum (MIT, 4.9k stars, one file), Marzipano (Apache-2.0, 2.3k, hotspot tours), Photo Sphere Viewer (MIT, 2.4k, the richest plugin set). These are what a client link should be built on. For a model rather than a photo, three.js, model-viewer or A-Frame.

---

## 4. Setup on a machine with no paid software

Full steps are in `mcp/` next to this file. The short version:

**Blender + MCP for Blender**
1. Install Blender 4.x from blender.org (free, GPL).
2. Install uv with its official installer (not `pip install uv`).
3. `uvx mcp-for-blender setup` does the add-on install and the client config. Manually: `uvx mcp-for-blender install-addon`, then Edit, Preferences, Add-ons, enable "Interface: MCP for Blender".
4. Client entry: command `uvx`, args `["mcp-for-blender"]`. If the client was started from a GUI it may not see `uvx` on PATH; use the full path.

**FreeCAD + FreeCAD MCP**
1. Install FreeCAD 1.x from freecad.org (free, LGPL-2.1).
2. Install uv.
3. Client entry: command `uvx`, args `["freecad-mcp"]`.
4. FreeCAD must be running with the add-on listening; the repo's docs/installation.md covers the platform specifics.

**AutoCAD MCP, headless only**
1. `pip install "autocad-mcp-pro"` for headless DXF, or add `[pdf]` for PDF and PNG export.
2. Set `AUTOCAD_MCP_BACKEND=ezdxf` on Windows. On macOS and Linux headless is the default.
3. Client entry: command `autocad-mcp`. There is also a `uvx --from "autocad-mcp-pro[com,pdf,office]==1.9.0" autocad-mcp` route that installs the server with its skill.

**OpenSCAD MCP**
1. `npx -y openscad-mcp-server`. No global install, no paid anything.
2. Install OpenSCAD itself from openscad.org if you want the full feature set; the package can render through a WASM build with some features missing.

**Sweet Home 3D**
1. Download from sweethome3d.com (free). Java is bundled on the installers.
2. No MCP. It is a manual tool: draw walls, place furniture, export the plan and a 3D photo.

**Sverchok**
1. In Blender: Edit, Preferences, Add-ons, Install from the repo zip, enable Sverchok.

**Viewers**
1. Pannellum: download the build, one script tag, point it at an equirectangular JPEG.
2. Marzipano and Photo Sphere Viewer: same idea with an npm or CDN build.
3. three.js and model-viewer: what our pages already use.

---

## 5. The render to walkthrough route, and which entry helps where

This is the part we actually sell, so the register is ordered by that route.

1. **Plan and dimensions**: FreeCAD for the real geometry, or the headless AutoCAD MCP to write a DXF from a published plan. Sweet Home 3D if the plan only needs to be quick.
2. **Model**: Blender, driven by MCP for Blender so the agent builds and adjusts the scene. Sverchok if the shape is parametric.
3. **Materials and light**: Blender. ComfyUI locally if a material or a staging image has to be generated.
4. **Stills**: Blender Cycles or EEVEE, at a fixed camera per room.
5. **360 panorama**: Blender's panoramic camera to an equirectangular frame, or six cube faces stitched with our own cube2equi step.
6. **Video**: Blender camera animation, frames to ffmpeg. One continuous move if the brief asks for a walk.
7. **Delivery**: a Pannellum, Marzipano or Photo Sphere Viewer page for the 360 tour; three.js or model-viewer if the client should move through the model itself.

What is missing from the free set: a proper render farm. All of the above renders on one machine, which is fine for a single unit and slow for a building.

---

## 6. The rest of the Claude design stack: skills, plugins and add-ons

The carousel named more than CAD. These are the design-side skills and add-ons that are free, each with a repo fetched on 24 Dec 2026. All run with no paid software except where a line says otherwise.

| # | Name | What it does | Where it fits | Licence | Stars | Repo |
|---|---|---|---|---|---|---|
| 1 | Blender Skills (arjun988) | Skill pack for Claude Code, Cursor, Kiro and Codex that drives Blender through Blender MCP: modelling, scene building, render | The main skill layer on top of MCP for Blender | MIT | 9,287 | https://github.com/arjun988/blender-skills |
| 2 | Blender Kiln | Claude Code plugin: describe an object or show a photo and Claude builds a clean model; animates characters; Kiln Studio is a local page to check and fix models | Object and prop modelling, staging pieces | MIT | 287 | https://github.com/elithril/blender-kiln |
| 3 | dcc-mcp-blender | Typed MCP tools for a live Blender session: model, unwrap, rig, shade, render, inspect and edit the scene | An alternative to MCP for Blender when typed tools beat free-form Python | MIT | 93 | https://github.com/dcc-mcp/dcc-mcp-blender |
| 4 | AI-Render | Renders the Blender scene through Stable Diffusion from a text prompt, inside Blender. This is the "AI Render" from the carousel | Concept passes and mood frames before a Cycles render | MIT | 1,236 | https://github.com/benrugg/AI-Render |
| 5 | ArchLang | Floor plans as code: the model writes ArchLang, the compiler draws a dimensioned plan as SVG, DXF or PDF and reports what is wrong | The plan step, feeding the DXF route | MIT | 465 | https://github.com/ChanMeng666/archlang |
| 6 | claudedesignskills | Collection of Claude Code skills for web 3D, animation and interactive pages | The browser side: three.js, model-viewer, A-Frame work | MIT | 1,572 | https://github.com/freshtechbro/claudedesignskills |
| 7 | awesome-3d-skills | Curated index of MCP servers and skills for Blender, Unity, Godot, Unreal, CAD, three.js and 3D generation, each security-graded | The map to check before adding anything new in this category | Other, read the repo | 53 | https://github.com/zhuyansen/awesome-3d-skills |
| 8 | some_claude_skills | Skill collection that includes interior-design-expert | Interior styling and layout critique | MIT | 291 | https://github.com/curiositech/some_claude_skills |
| 9 | roomsense | Interior design skill with real clearance numbers, three directions instead of one, Socratic diagnosis | Interior styling for a real room, not a render | MIT | 0 | https://github.com/mnm500/roomsense |
| 10 | floorplan-agent-skill | Turns a room description or a reference picture into a structured floor plan and an editable Sweet Home 3D project | Fast plan from a description, straight into Sweet Home 3D | No licence file in the repo | 2 | https://github.com/kobinkempe/floorplan-agent-skill |
| 11 | blender-skill (cuppacodes) | Blender 5.x modelling, rendering, PBR, UV, baking, export | Narrower than Blender Skills, useful as a second opinion | GPL-3.0 | 2 | https://github.com/cuppacodes/blender-skill |

Note on AI-Render: the add-on is free, but it needs a Stable Diffusion backend. Local Stable Diffusion or ComfyUI is free and needs a GPU. A hosted image API would cost money, so it stays out.

Camera work: no separate camera skill earned a place. Camera setup and moves are covered by MCP for Blender and the Blender Skills pack, and the walkthrough skill in `skills/blender-architectural-walkthrough` sets the camera rule.

## 7. Rows to add to INDEX.md

Paste these in the library's INDEX.md format. Everything is free to use; the last column says whether files can be copied or only linked.

| Name | What it does | Source | Installable | Licence | Files |
|---|---|---|---|---|---|
| MCP for Blender | Drives Blender from Claude | https://github.com/ahujasid/mcp-for-blender | Yes, uvx mcp-for-blender | GPL-3.0 | Setup note only |
| FreeCAD MCP | Drives FreeCAD | https://github.com/neka-nat/freecad-mcp | Yes, uvx freecad-mcp | MIT | Setup note only |
| AutoCAD MCP headless | DXF drawing with no AutoCAD | https://github.com/U-C4N/Autocad-MCP | Yes, pip install autocad-mcp-pro | MIT | Setup note only |
| OpenSCAD MCP | PNG and STL from SCAD | https://github.com/fboldo/openscad-mcp-server | Yes, npx -y openscad-mcp-server | MIT | Setup note only |
| Blender Skills | Blender skill pack for Claude Code | https://github.com/arjun988/blender-skills | Yes, copy the skill folders | MIT | Copy allowed |
| Blender Kiln | Plugin that builds models in Blender | https://github.com/elithril/blender-kiln | Yes | MIT | Copy allowed |
| dcc-mcp-blender | Typed MCP tools for Blender | https://github.com/dcc-mcp/dcc-mcp-blender | Yes | MIT | Copy allowed |
| AI-Render | Stable Diffusion render inside Blender | https://github.com/benrugg/AI-Render | Blender add-on | MIT | Link and copy allowed |
| ArchLang | Plans as code to SVG, DXF, PDF | https://github.com/ChanMeng666/archlang | Yes | MIT | Copy allowed |
| claudedesignskills | Web 3D and animation skills | https://github.com/freshtechbro/claudedesignskills | Yes | MIT | Copy allowed |
| awesome-3d-skills | Index of 3D MCPs and skills | https://github.com/zhuyansen/awesome-3d-skills | Index only | Other | Link only |
| some_claude_skills | Skills including interior design | https://github.com/curiositech/some_claude_skills | Yes | MIT | Copy allowed |
| roomsense | Interior design skill | https://github.com/mnm500/roomsense | Yes | MIT | Copy allowed |
| floorplan-agent-skill | Plan plus Sweet Home 3D project | https://github.com/kobinkempe/floorplan-agent-skill | Yes | No licence file | Link only |
| Blender walkthrough skill | Plan to 360 tour on free tools | In this folder | Yes | ours | Copy allowed |
| Plan to DXF skill | Plan to DXF with no CAD licence | In this folder | Yes | ours | Copy allowed |

## 8. What could not be verified

- **3ds Max price**: the Autodesk page returns `{{PRICE}}` placeholders to a fetcher. Ask a reseller or read it in a browser before quoting a number.
- **Archicad price**: no vendor figure read.
- **Meshy credit cost**: the repo does not price the service, so no figure is quoted. Nothing in the free set depends on it.
- **SketchUp MCP licence**: the repo ships no licence file, so it is viewable but not licensed to redistribute.
- **anthropics/skills** (205.9k stars, the reference for the skill format): no licence file in the repo either. Read it, do not copy it into a library.
