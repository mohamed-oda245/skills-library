# AutoCAD MCP, headless DXF mode

Source: https://github.com/U-C4N/Autocad-MCP (fetched 24 Dec 2026, 694 stars, MIT, package `autocad-mcp-pro` on PyPI)
App: none in headless mode. Live mode needs AutoCAD (blocked, see the register).

## What it connects to
240+ tools to draw, edit and read DWG/DXF: mechanical sheets, P&ID, floor plans, pipe and cable takeoffs. Two engines behind one contract: COM for a live AutoCAD on Windows, ezdxf for headless DXF.

## Install
1. `pip install "autocad-mcp-pro"` gives fastmcp, ezdxf and pydantic: headless DXF on any OS, without rendering.
2. Add `[pdf]` for PDF export and headless PNG (matplotlib).
3. `AUTOCAD_MCP_BACKEND=ezdxf` forces headless on Windows; on macOS and Linux headless is the default.
4. Client entry: command `autocad-mcp`. The `uvx --from "autocad-mcp-pro[com,pdf,office]==1.9.0" autocad-mcp` route also installs the server's own skill.

## What headless can do
Draw and edit entities, hatch, annotate, measure, take off quantities, and write a DXF that FreeCAD, Blender or any CAD package opens. The repo publishes 83 deterministic headless checks and reports 47 of 47 attempted tasks passing.

## What headless cannot do
No 3D solids, no AutoLISP, no raw commands, no operator prompts (those are live-only). Rendering needs the `[pdf]` extra. No DWG.

## Verified
Repo page and README read 24 Dec 2026. Star count and licence as shown.
