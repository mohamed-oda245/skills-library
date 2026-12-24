# OpenSCAD MCP Server

Source: https://github.com/fboldo/openscad-mcp-server (fetched 24 Dec 2026, 9 stars, MIT, npm `openscad-mcp-server`)
App: OpenSCAD (free, openscad.org). The server can render through a WASM build, with some features missing.

## What it connects to
Turns SCAD source into PNG previews and STL geometry, so an agent can generate a shape, look at it, and correct it over several turns. The repo ships a matching skill, `openscad-iterative-modeling`.

## Install
```
"command": "npx",
"args": ["-y", "openscad-mcp-server"]
```
HTTP mode: `MCP_PORT=3000 npx -y openscad-mcp-server --http`. The skill alone: `npx skills add fboldo/openscad-mcp-server --skill openscad-iterative-modeling`.

## What it is good for
Simple dimensioned parts and quick massing, where the point is a number, not a finish. Small project, small star count: treat it as a helper, not a foundation.

## Alternatives checked
- https://github.com/petrijr/openscad-mcp (MIT, 4 stars): Python server, drives the OpenSCAD CLI.
- https://github.com/jhacksman/OpenSCAD-MCP-Server: images then 3D reconstruction, different approach, not evaluated.
