---
name: venue-3d
description: "Build a ticketing venue as one configuration that drives geometry: 2D seat map, 3D hall, view-from-seat and Blender stills. Verified free toolchain, its limits and its licences (checked 23 Dec 2026)."
---

# Venue and 3D

Use for any work on a venue, hall, seat map, stage, view-from-seat, or a 3D asset for a ticketing or client demo.

## The rule: one config, three outputs

Never hand-build a venue page, and never make "templates" that are separate pages. A venue is a configuration of primitives, and one configuration produces:

1. the 2D seat map (buyer) and the plan editor (organiser),
2. the interactive 3D hall with a per-seat camera,
3. a Blender scene for stills and marketing renders.

Adding a venue is then filling in a configuration, not building a page. A raked theatre, a standing concert floor, a gala with VIP tables, an arena, a cinema, an outdoor festival and a conference hall are all the same engine with different numbers.

## Config schema (adopt this, do not invent a new one)

- **zones**: floor level, raised tier, balcony, side wing, pit.
- **seating mode per zone**: numbered rows | tables with a seat count per table | standing with a capacity per square metre.
- **price tier and capacity per zone**; the ticket, the gate and the report follow it.
- **stage**: width, depth, height, proscenium or open, plus barriers in front of a standing floor.
- **venue record**: which real venue it is, its sources, and what is measured versus estimated.

Model it on what already exists rather than from scratch:

- **venuekit** (npm, MIT, v0.15.0, published 15 Dec 2026). Framework-free core plus `<VenueDesigner />`, `<SeatMap />` and `venuekit/3d` = `<SeatMap3D />` over three.js. Its model already covers numbered seat blocks (straight or curved), round and square tables, general-admission zones, landmarks, lettered or numbered rows, odd/even/centre-out numbering, per-ticket-type capacity and sold-seat safety. Caveat: its declared GitHub repo returns 404 to the API, so the npm package is the only verified artifact, and it is a single-author v0.x. Adopt the data model; do not bet the product on the package surviving.
- **@wix/seating-3d-viewer** (npm, MIT, 1.0.19, created 3 Dec 2026, ~2,200 weekly downloads). States the right architecture: "the plan owns the data; the model owns only geometry" - a venue GLB plus one chair anchor per seat, chairs coloured from live stock, and the buyer looks around the hall and sees the stage from a seat before paying. Bound to Wix's seating schema and React 18/19, so use it as the reference implementation, or adopt it with `@wix/seatings` as the model.

## Runtime

- **three.js** (MIT, 0.188.0 on 21 Dec 2026) for the hall; `@react-three/drei` (MIT) if the page is React.
- **Instanced meshes for seats.** A hall of 800 seats is one InstancedMesh with a per-instance colour, never 800 meshes.
- **glTF-Transform CLI** (MIT, 4.5.1) to compress the shell and props: Draco or meshopt geometry, KTX2 textures.
- **View from a seat is a live camera inside the model**: about 1.2 m eye height, about 60 degree FOV, one anchor per seat. Never pre-render an image per seat - it cannot scale and it cannot follow a price or availability change.
- **seatlayer SDKs** (MIT) are worth reading for seat holds and best-available logic, but their service is paid: 10 cents per sold seat after 100 free a month. `seatmap-canvas` is MIT but no longer developed.

## Free assets beat generation for furniture

- **Poly Haven** - CC0 HDRIs, textures and models, no signup, commercial use allowed.
- **Quaternius** - CC0 furniture and prop packs (FBX/OBJ/Blend/GLB).
- **Poly Pizza** - free CC0/CC-BY GLB props.

Thin furnishing is what makes a hall read as a model. Fill rooms from these libraries first; generate only hero props.

## Image to 3D, what actually works free (23 Dec 2026)

| Path | Measured on a free account, 23 Dec 2026 | Licence | Verdict |
|---|---|---|---|
| HF Space `tencent/Hunyuan3D-2.1`, `/shape_generation` | **works**: two runs, 23.7 s and 64.6 s wall, ~21 s of GPU each, a 4.0 MB untextured GLB | Tencent community licence: not valid in the EU/UK/South Korea, 1M-MAU clause, provider disclosure if offered as a service | **the pick** for free: ~13 assets a day |
| HF Space `tencent/Hunyuan3D-2.1`, `/generation_all` (shape + texture) | **refused**: asks for a 270 s GPU block in one go, 90% of the daily free quota | as above | only on a fresh day, one asset |
| HF Space `microsoft/TRELLIS.2` | **unusable free**: asks for a 360 s GPU block, above the free per-task cap ("Subscribe to PRO") | MIT | needs PRO, so out |
| HF Space `stabilityai/stable-fast-3d` | upstream exception on every call | Stability community licence | broken |
| Meshy free | 100 credits/month, 10 assets, GLB with textures | CC BY 4.0 = commercial **with attribution** | ~10 hero props |
| Tripo free | 200 credits/month | non-commercial only; commercial needs a paid plan | out for anything sold |
| local TripoSR / Hunyuan3D / TRELLIS | 6-29 GB VRAM | - | out without a GPU |

**ZeroGPU quota, measured 23 Dec 2026 on the free account `mohamed-oda245`:** 300 s of GPU a day. Two Hunyuan shape runs left 257 s, so a shape costs about 21 s of GPU; that is roughly 13 assets a day. Unauthenticated the allowance is 2 minutes a day per IP, shared, and TRELLIS's 90 s block ate it in one attempt. A free account's per-task cap is below 360 s, which is why TRELLIS cannot run at all. The token goes in as `HF_TOKEN`; call the Space with `gradio_client` (`/start_session`, `/preprocess_image`, `/shape_generation` for Hunyuan; note TRELLIS.2's live endpoints are `/start_session`, `/preprocess_image`, `/start_generation`, `/generate_glb`, not the older `/image_to_3d`). A generated shape arrives as a ~4 MB GLB; run it through glTF-Transform before it goes on a page.

## The one endpoint a lane should call (live, 23 Dec 2026)

`POST https://hf-relay.mohamed-sayedoda.workers.dev/hf/hunyuan-shape` - the image bytes as the body with `content-type: image/png` or `image/jpeg` (or multipart with an `image` file field). It uploads, queues and waits server-side, and returns the mesh as `model/gltf-binary`, with `x-elapsed-seconds` and `x-glb-bytes` headers. Errors come back as JSON carrying the upstream text. The Hugging Face token lives only in that worker's `HF_TOKEN` secret; callers never hold it. Only three Spaces are whitelisted and only Hunyuan shape generation is wired.

```bash
curl -s -X POST "https://hf-relay.mohamed-sayedoda.workers.dev/hf/hunyuan-shape" \
  -H "content-type: image/png" --data-binary @seat.png -o seat.glb
```

**The single-object rule.** Feed it one framed object, never a room or a hall. A 2048x1024 bedroom render came back as a wide, shallow diorama (5.09 MB, 282,750 tris, bbox 2.0 x 0.55 x 1.39) - the correct output for a 2:1 photo and useless as a room. A single chair, table or lectern against a plain background is what this model is for.

**Cost, measured.** About 17.5 s of GPU per shape (remove background 0.9 s, shape 16.5 s, export 0.06 s; 19.1 s wall end to end). A free Hugging Face account has 300 s of GPU a day **and a separate cap on the number of runs**: on 23 Dec the account hit "You have exceeded your ZeroGPU runs limit" after four generations, with about 200 s of the daily seconds still unused. Budget runs, not just seconds.

**Then decimate before anything ships.** `npx @gltf-transform/cli optimize in.glb out.glb --compress draco --texture-compress webp` took the 5.09 MB mesh to 120 KB and 282,750 tris to 77,990. Draco needs `DRACOLoader` in three.js; use `--compress meshopt` with `MeshoptDecoder` if the page would rather not ship a decoder.

## Images

- **The Gemini API has no free tier for any image model.** `gemini-nano-banana-3`, `nano-banana-2.1`, `3.1-flash-image`, `3.1-flash-lite-image`, `3-pro-image` and `2.5-flash-image` all read "Free Tier: Not available"; paid output is about $0.034-$0.134 per image. `gemini-2.5-flash-image` shuts down 15 Mar 2027.
- Free routes: the **Gemini web app** on the user's Google sign-in (free tier is Nano Banana 3), and **Cloudflare Workers AI** at 10,000 Neurons a day free (`@cf/black-forest-labs/flux-1-schnell`, FLUX 2 klein/dev, FLUX 3.1) - the right path when code needs to generate an image.
- **Gaussian splats** (`sparkjsdev/spark` MIT, `Gaussian-Splat-Lite` Apache-2.0) are renderers, not generators: they need a capture of the real hall. Useful only after someone films the venue.

## Blender

- **`ahujasid/mcp-for-blender`** (GPL-3.0, ~41k stars) **refuses to run under `blender -b`**: commit 2f973e9 fails fast in background mode and issue #251 documents every command hanging. It needs a GUI Blender; under Xvfb it can work, but it is not a dependency.
- For config-driven geometry a plain `bpy` script beats an MCP: reproducible, no model in the loop per object. MCP earns its place only for ad-hoc "move that wall" edits.
- `wrong-nebula/sculta` (GPL-3.0, Rust, B-rep, CLI + MCP) is the headless-native alternative; unproven for anything visual.
- Blender's current release is 5.3; 4.2 is two majors behind.

## Building the page

- **Google Antigravity** is the free agentic builder: free plan includes the app, CLI, IDE extensions and Python SDK on Gemini 4 Hydrogen with a weekly quota. `curl -fsSL https://antigravity.google/cli/install.sh | bash` installs `agy`, and `agy -p "..."` runs headless on Linux using cached credentials, so it needs one interactive sign-in first.
- Gemini CLI no longer accepts a personal Google login (since 18 Jun 2026); it needs an API key or a Code Assist licence. Codex/ChatGPT CLI is paid.

## Machine limits that change the method

A box with 1 CPU core, 1 GB RAM and no GPU: no local 3D or image model, and **do not tile a render** to get around a time limit, because tiles multiply memory. Lower the resolution and denoise instead.

## Hosting

GitHub Pages: 1 GB published site, 100 GB/month soft bandwidth, 10-minute deploy timeout, and its terms forbid running an e-commerce site on it. Right for a demo page, the QR and the gate; wrong for real money.

## Sources

- https://www.npmjs.com/package/venuekit , https://www.npmjs.com/package/@wix/seating-3d-viewer
- https://github.com/seatlayer/seatlayer-sdk , https://seatlayer.io/pricing/
- https://github.com/microsoft/TRELLIS.2 , https://huggingface.co/api/spaces/microsoft/TRELLIS.2
- https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1 (LICENSE, model zoo)
- https://huggingface.co/docs/hub/spaces-gpus (ZeroGPU tiers)
- https://github.com/ahujasid/mcp-for-blender (issue #251, commit 2f973e9)
- https://ai.google.dev/gemini-api/docs/pricing
- https://developers.cloudflare.com/workers-ai/platform/pricing/
- https://antigravity.google/pricing/ , https://antigravity.google/docs/cli/headless/
- https://polyhaven.com/license , https://quaternius.com , https://poly.pizza
- https://help.meshy.ai/en/articles/15696428 , https://www.tripo3d.ai/pricing
- https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
- https://download.blender.org/release/
