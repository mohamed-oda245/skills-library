# rust-blender-mcp

- Source: https://github.com/EL4CTEO/rust-blender-mcp
- License: Apache-2.0
- Version checked: v0.7.0, 24 Dec 2026
- Decision: **PARK**. The server installs and responds to MCP tool discovery, but the test environment had no Blender executable, so no Blender operation or room-build comparison was run.

## What it is

A Rust MCP server plus a native bridge extension loaded inside Blender. The server exposes structured tool schemas; the bridge calls Blender's API in-process over local IPC. It still uses Blender's Python API, and includes a guarded Python `exec` tool. It is a control layer for Blender, not a replacement for Blender or Python's ability to use `bpy`.

The practical difference from a plain Python script is the agent-facing interface: typed operations for objects, mesh edits, materials, scene inspection, rendering and files; validation before a batch; scene revisions and diffs; and a default atomic batch of up to 200 steps with one undo step and rollback on failure. A Python script can build the same geometry and can implement its own checks and undo logic, but those pieces are not supplied as a typed MCP interface by a script alone. A rollback cannot undo a file already saved to disk.

## Run requirements

- Blender 4.2 or newer, including a separate headless session if needed.
- Node.js 18 or newer for the published npm package. `npm install -g @el4cteo/rust-blender-mcp` installs a platform binary, so Cargo is not required for that route.
- Or Rust/Cargo to compile from source with `cargo install rust-blender-mcp` / `cargo build --release`. `cargo install` builds the server only; on first use it downloads the matching Blender bridge and checks its SHA-256 before loading it.
- No GPU is required for basic geometry operations; rendering can be CPU-bound. Optional model-library imports use their own keys, but are not required for ordinary room modelling.

## Speed evidence

The repository page still says 20x while the README headline says 30x. Its own benchmark used Blender 5.3 on Windows 11 against `mcp-for-blender` 2.4.1. The chart reports different speedups by operation, not one universal result: 53x server-to-tool-list startup, 42x trivial script call, 212x scene summary, 8.5x viewport capture, and 12x for 100 object builds. The 100-cube comparison is Rust batch (246 ms) versus 100 typed Rust calls (540 ms), a 2.2x batch gain, not a Rust-versus-Python comparison. The author notes some rows were remeasured for a later release while the screenshot and Python rows came from an earlier run. The benchmark script launches Rust with `--exec full` and starts the Python comparator via `uvx`, so its headline is not a direct estimate of a full agent modelling job. This evaluation did not reproduce the timings.

## Local test

Installed npm v0.7.0 in an isolated test location with package scripts disabled. The binary reported v0.7.0 and completed MCP initialization plus `tools/list`, returning 21 tools. It emitted a nonfatal GLIBC 2.39 weak-version warning on this host, which runs GLIBC 2.35, but the server handshake succeeded. Blender was absent; an attempt to install an official Blender 4.5.18 build did not complete. No scene was opened or modified, and no box-room or timing result is claimed.

## Verdict

**Park** until a separate headless Blender instance can complete the room-build test and an apples-to-apples timing comparison against a plain `bpy` script.

Sources: [project repository](https://github.com/EL4CTEO/rust-blender-mcp), [workspace manifest](https://github.com/EL4CTEO/rust-blender-mcp/blob/main/Cargo.toml), [benchmark harness](https://github.com/EL4CTEO/rust-blender-mcp/blob/main/docs/bench.mjs), [benchmark chart data](https://github.com/EL4CTEO/rust-blender-mcp/blob/main/docs/speed_chart.py), [v0.7.0 release](https://github.com/EL4CTEO/rust-blender-mcp/releases/tag/v0.7.0), [npm package](https://www.npmjs.com/package/%40el4cteo/rust-blender-mcp), [Blender extension manual](https://docs.blender.org/manual/en/4.5/advanced/extensions/getting_started.html), [Python MCP comparator](https://github.com/ahujasid/mcp-for-blender).
