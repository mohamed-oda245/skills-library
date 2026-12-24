# FreeCAD MCP

Source: https://github.com/neka-nat/freecad-mcp (fetched 24 Dec 2026, 3,632 stars, MIT)
App: FreeCAD 1.x, free, LGPL-2.1 (freecad.org, github.com/FreeCAD/FreeCAD).

## What it connects to
FreeCAD, over a connection into a running FreeCAD. Creates and edits models, runs Python scripts, inspects documents, runs FEM analyses.

## Install
1. FreeCAD 1.x from freecad.org.
2. uv / uvx.
3. Client entry:
```
"command": "uvx",
"args": ["freecad-mcp"]
```
Platform specifics are in the repo's docs/installation.md. The repo also documents GUI execution, background jobs and headless scripts (docs/execution.md).

## What it is good for
Plans and dimensions, parametric units, and reading a published plan into real geometry rather than an invented one. This is the free stand-in for AutoCAD on the drawing side.

## Limit
FreeCAD must be running. The UI is slower than AutoCAD for pure 2D drafting, and it does not open DWG natively.
