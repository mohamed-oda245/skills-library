# MCP for Blender

Source: https://github.com/ahujasid/mcp-for-blender (fetched 24 Dec 2026, 37,897 stars, GPL-3.0, default branch main, homepage mcp-for-blender.com)
The repo was named blender-mcp and now redirects to mcp-for-blender. It calls itself a community plugin, not affiliated with the Blender Foundation.

## What it connects to
Blender 4.x, through a Blender add-on that opens a socket server inside Blender and executes what the MCP server sends. Blender is free and GPL, so there is no licence to buy.

## Install
1. Blender 4.x from blender.org.
2. uv from its official installer. The README is explicit: not `pip install uv`, because that can leave `uvx` off PATH.
3. `uvx mcp-for-blender setup` does the add-on install and writes the client config. Manual route: `uvx mcp-for-blender install-addon`, then in Blender Edit, Preferences, Add-ons, enable "Interface: MCP for Blender".
4. Client entry:
```
"command": "uvx",
"args": ["mcp-for-blender"]
```
Claude Code: `claude mcp add blender uvx mcp-for-blender`. The older `uvx blender-mcp` still runs the server with no config change.

## Known snag
A client started from a GUI does not inherit the shell PATH, so a bare `uvx` can fail with `spawn uvx ENOENT`. Use the full path from `which uvx`.

## What it is good for
Building and adjusting a scene from a description, setting cameras and light, running Python in Blender, and rendering, which is the whole architectural walkthrough route.

## Limit
Blender has to be open with the add-on listening. It is not a headless render farm.
