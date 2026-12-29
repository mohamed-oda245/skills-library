# Parked, not removed: every row is either routed or waiting

Companion to ROUTING.md. A row is either wired to a task type there, or parked here with one line saying why it is not routed today. **Nothing is deleted and nothing is removed.** A parked row stays in the library and comes back the moment a task needs it: search the whole library before concluding that nothing applies, and if a parked row is the right tool, route it and say so.

Totals: **346 numbered rows**, five of which (77-81) are used twice in the index, so 341 distinct items. **222 routed, 124 parked.** Parked means not routed today, with the reason on the record. The row stays in the library.

How these are counted, since the old line did not say and drifted: on 27 Dec 2026 a script took every `| N |` row across `catalog/part-1..9.md`, dropped the ten rows in part 9 that number the carousel's own slides rather than library rows, and found 342 rows, highest 342, 337 distinct because 77-81 appear twice. It then read every number in every `Rows:` line of `ROUTER.md`: 218 of them land on a real row, and every one of the 218 lands somewhere. The difference, 124, is parked. The previous line read 331 rows, 212 routed, 119 parked and was correct for rows 1-331; this recount is needed because parts 6, 8 and 9 and five rows at the end of part 1 were added or renumbered since. Recounted again on 27 Dec 2026 after rows 343-344 went in: 344 rows, 339 distinct, 220 routed by the same script and the same `Rows:` parse, 124 parked. Recounted 28 Dec 2026 after row 345: 345 rows, 340 distinct, 221 routed, 124 parked. Recounted 29 Dec 2026 after row 346: 346 rows, 341 distinct, 222 routed, 124 parked. 342 is the one row added since the last count that is not routed, which is why the parked number did not move.

## Block by block

**Rows 255-282, the six-category import, 24 Dec 2026.** What it contains: the plugins, skills, coding agents, MCP servers and editors named by five sources, imported on his order to search and import tools, skills, ready-made agents, MCP servers, LLMs and IDEs. 22 wired: the plugin and skill sets (255-258), the agent CLIs (260-265), the MCP servers for services we already touch (269-277), the two editors (279-280).
Parked here: 259, 266, 267, 268, 281, 282. Reason: 259 Supabase Postgres skills, licence not read; 266 Copilot, 267 Cursor, 268 Amp, 281 Windsurf, 282 JetBrains AI, all paid beyond a free tier. Nothing in this block is archived: every repository checked on 24 Dec was live.

**Rows 283-299, models, routers and catalogs, 24 Dec 2026.** What it contains: the model families and the gateways in section Y5, and the seven catalogs and registries in Y7. 12 wired: 285 Gemini (the free benchmark), 286 Llama, 290 OpenRouter, 291 LiteLLM, 292 Portkey, and the seven catalogs 293-299.
Parked here: 283, 284, 287, 288, 289. Reason: 283 Claude, 284 GPT, 288 DeepSeek and 289 Mistral are paid APIs that need a card, which breaks the nothing-spent-before-profit rule; 287 Qwen is parked because its free quota could not be verified today, and an unverified free tier is not called free.


**Rows 1-48, the 12 Dec carousel, 48 skill packs.** What it contains: frontend and canvas design, copywriting, SEO and CRO, offers and messaging, product-management and jobs-to-be-done, resumes and documents, MCP building and web-app testing. This block does earn its place: it is the largest usable block in the library, and it sat unused only because nobody routed it. 19 rows are now wired into page build, cold email, proposal, CV, video, research and competition routes.

Parked here: 3, 5, 7, 9, 12, 13, 14, 15, 17, 21, 22, 25, 27, 28, 29, 30, 31, 33, 35, 36, 37, 38, 41, 42, 43, 44, 46, 47, 48. Reason: prompt packs for work we do not do (tweets, ad buying, PM rituals, diagramming we already have) or duplicates of a routed row.

**Rows 49-76, the earlier Instagram posts, 5-11 Dec.** What it contains: unslop, UI/UX Pro Max, diagram and PPT packs, scroll and motion packs, AutoClip and VoiceStudio, the Google Workspace CLI, a long tail of agent frameworks, Ollama, free-for-dev, Pipecat, Cline, Postiz, AnythingLLM and a few one-off design tools. 9 wired: 49 unslop and 50 UI/UX Pro Max (page build), 51 Diagram Design and 53 PPT Master (presentation), 56 Hyperframes and 57 Scrollcraft (page motion), 62 VoiceStudio (video), 63 Google Workspace CLI (admin), 54 Grill Me (competition).

Parked here: 52, 55, 58, 59, 60, 61, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76. Reason: 64-66, 69, 72-76 agent frameworks and local model runners: we build with skill files and the tools CLI, and a framework adds a runtime no lane asks for. 70 Postiz: we do not post. 68 Pipecat: voice agents are not a lane we run. 67 free-for-dev: a directory, not a tool. The rest duplicate something routed.

**Rows 77-90, MCP servers, 14.** What it contains: MCP wrappers for GitHub, Playwright, Chrome DevTools, Context7, filesystem, Supabase, Cloudflare, Notion, Firecrawl, Exa, Stripe, Figma, n8n, Postgres. 5 wired: 78 Playwright MCP and 79 Chrome DevTools MCP (page verification), 80 Context7 (current API questions), 85 Firecrawl MCP and 86 Exa MCP (research).

Parked here: 77, 81, 82, 83, 84, 87, 88, 89, 90. Reason: each is already covered by a connected integration in the tools CLI (GitHub, Cloudflare) or a service we do not run.

**Rows 91-100, agent frameworks, 10.** What it contains: LangGraph, CrewAI, PydanticAI, OpenAI Agents SDK, Google ADK, Mastra, Agno, smolagents, n8n, Vercel AI SDK. None wired.

Parked here: 91, 92, 93, 94, 95, 96, 97, 98, 99, 100. Reason: we build agents from skill files and the tools CLI; every framework here adds a runtime we would maintain for no lane that asks for it.

**Rows 101-108, research tooling, 8.** What it contains: gpt-researcher, STORM, deep-research (dzhng), Firecrawl, Tavily, Exa, Jina Reader, paper-search-mcp. 4 wired: 104 Firecrawl, 105 Tavily, 106 Exa, 107 Jina Reader.

Parked here: 101, 102, 103, 108. Reason: 101-103 are archived or dormant (section G already records it); 108 reads papers by search, which no lane does.

**Rows 109-114, developer tools, 6.** What it contains: DuckDB, Playwright, Tesseract, Penpot, Docling, Marker. All 6 wired: DuckDB (data job), Playwright (page checks), Tesseract (scans), Penpot (diagrams), Docling and Marker (documents to tables).

**Rows 115-120, the GTM sets, 6.** What it contains: Sales Skills, Outbound Kit, Lead Generation Skills, AI Sales Team, GTM Skills, Claude Outreach. All 6 wired into client reply, cold email and proposal routes.

**Rows 121-126, the first import batch, 6.** What it contains: Impeccable, css-doodle, Spectral.js, Motion, anime.js, and one combined papers row. 5 wired; 126 pruned because 127-137 replaced it with one row per paper.

Parked here: 126. Reason: superseded by rows 127-137.

**Rows 127-137, the 11 papers.** What it contains: Attention, scaling laws, GPT-3, Chinchilla, chain-of-thought, InstructGPT, Constitutional AI, RAG, ReAct, LoRA, DPO. All 11 wired to the competition and research routes; 133 also to admin and rules writing.

**Rows 138-164, the taste and video items, 27.** What it contains: GSAP, 13 visual-asset libraries, Three.js, Theatre.js, React Three Fiber, Blender MCP, Babylon.js, four video-generation models, five UI kits. 9 wired: 138 GSAP (reference until its licence is read), 140 Canvas UI (reference only, no-resale), 143 Tegaki, 148 Three.js, 152 Theatre.js, 153 React Three Fiber, 161 EvilCharts.

Parked here: 139, 141, 142, 144, 145, 146, 147, 151, 154, 155, 156, 157, 158, 159, 160, 162, 163, 164. Reason: 139-151 visual-asset libraries with no page in our set that needs them; 154 Blender MCP (Blender is not installed where we run); 155 Babylon.js (duplicates Three.js); 156-159 GPU compute we do not pay for; 160, 162-164 named only inside a post whose links sit behind a DM gate, so they are names, not tools.

**Rows 165-176, MengTo/Skills, 12.** What it contains: the repo, its five named 3D scenes, and six skill categories. All 12 wired: scenes to demo build, video-editing and procedural-film and media to video, ui and web-design to page build, workflow to admin and agent building.

**Row 177, the seventh link, 23 Dec.** Freefall, the voice and screen agent (MIT, 40,131 stars). Parked here: it is a desktop app for macOS, and our lanes run in a headless sandbox with no desktop to drive; running it also needs a model, local or a key. It comes back the day a task needs to operate his own Mac.

**Rows 199-208, the five-directory mining round, 23 Dec, 10.** What it contains: cold-email, copy-editing and seo-audit from one MIT repo (67.9k stars), a landing-page conversion audit, an AntV chart MCP, the Kaggle skill, marimo notebooks, a job-application optimiser, an ATS keyword matcher and Reactive Resume. 5 wired: 199 and 200 to cold email, 201 to page build, 204 to competitions, 206 to CV.

Parked here: 202, 203, 205, 207, 208. Reason: each is a candidate rather than a route - 202 has 12 stars and its ranking needs reading before I trust it, 203 is only useful inside an analysis loop, 205 needs a judge to re-run the entry, 207 was last pushed in June, and 208 is a self-hosted app, not a skill.

**Rows 209-211, the floor-plan-to-3D round, 23 Dec, 11.** What it contains: two open-source converters that turn a 2D floor plan into a 3D model, and one Blender-based converter that is now stale. 0 wired: none of the three has run yet, and the post that prompted them sells the finished page, not the converter.

Parked here: 209 planTo3D, 210 floorplan-to-3d, 211 FloorplanToBlender3d. Reason: 209 and 210 are candidates that need a real plan to test on before anything is promised to a client, and 211 needs Blender installed where we run (row 154 is parked for the same reason) and was last pushed in October 2024.

**Rows 212-219, the eight personas, 23 Dec, 11.** What it contains: eight frameworks built from their own published material rather than from the DM the post gated. 6 wired: 212 and 217 to the client hunt, 213 to LinkedIn, 214 to offers, 215 to any single page or email, 216 to cold email and replies.

Parked here: 218 Belfort, 219 Robbins. Reason: the straight line is built for a live voice and our lanes are written; the six needs add vocabulary to objection handling that 216 and 218 already handle mechanically.

**Rows 220-237, the volume round, 23 Dec, 11.** What it contains: 12 rows on floor plans, 3D, panorama and upscaling, and 6 that make the running lanes better. 5 wired: 220 and 221 and 225 into the property-tour route, 232 into the page gate, 233 into the BI build.

Parked here: 224 FloorplanTransformation (research code, no push since 2022), 226 SuperSplat (edits a splat we cannot capture), 227 gsplat (needs CUDA), 229 Upscayl (AGPL and a GPU for anything fast).

**Rows 238-244, the 360 tour methods, 24 Dec, 01.** What it contains: the four production and viewer methods for a 360 tour - the three.js example, Pannellum's tutorial, egjs-view360, the BlenderNation panorama method and two videos, one on producing the panorama and one on making a render look photographic. 6 wired into the 360 tour route.

Parked here: 240 simple-marzipano-viewer. Reason: no licence stated on the repository and no push since June 2018, so it is a wiring example to read, not code to ship.

**Rows 245-254, the 360 tour second batch, 24 Dec, 01.** What it contains: PSV's tour plugin, Marzipano's documentation, Pannellum's multires tiling, two self-hosted platforms (andarama, Tourbine), Spacery, two written comparisons and two production courses. 7 wired into the 360 tour route.

Parked here: 249 Spacery (paid hosting - free to try, from 5 USD a month - and the viewer it links states no licence), 248 andarama (EUPL, 1 star, alive but untested by anyone), 250 Tourbine (GPL-3.0, 2 stars, alive and copyleft, so not for a client deliverable).

**Rows 318-320, the BI lane's tooling, 26 Dec 2026.** What it contains: Evidence (BI as code, SQL and markdown to a static site), Observable Framework (the same idea from Observable), and Great Expectations (rule-based validation of an export, repository moved to fivetran/). 1 wired: 318 into the dashboard route, because it would replace the pattern every board here uses rather than add to it.

Parked here: 319 and 320. Reason: 319 is the alternative to 318 and keeping both would mean two ways to build the same page; 320 is machinery for a pipeline we do not run, where 315 already answers the profiling question in one line.

**Rows 314-317, the clinic lane's own data, 25 Dec 2026.** What it contains: the four things the morning's no-show page could not do - 314 statsforecast (forecast the rate rather than describe the history), 315 ydata-profiling (what the clinic's export is missing before anything is built on it), 316 CAMeL Tools (Arabic names and messages before any matching), 317 python-holidays (public holidays and the Friday-Saturday weekend out of the baseline). All four wired, into the new clinic appointment-data route.

**Rows 300-313, the tour and lane imports of 24-25 Dec 2026.** What it contains: two splat viewers and a third (300 SuperSplat, 301 Spark, 302 Reall3dViewer), a pixel-diff page gate (303), two Arabic bidi linters (304, 305), two floor-plan segmenters (306 Raster-to-Graph, 307 TF2DeepFloorplan), and today's six: 308 HorizonNet and 309 HoHoNet (room geometry from a 360 photo), 310 Real-ESRGAN (upscaling), 311 BlenderProc (photorealistic interiors), 312 CubiCasa5K (the non-commercial dataset), 313 crawl4ai (a second crawler). 5 wired: 300, 301, 308, 309, 310, all into the property tour or the 360 tour.

Parked here: 302, 303, 304, 305, 306, 307, 311, 312, 313. Reason: 302 is the third splat viewer when two are already wired; 303 needs a host we do not have; 304 and 305 are 0-1 star and unproven; 306 and 307 are blocked on locating their pretrained weights; 311 needs a GPL Blender toolchain plus a GPU for anything photographic; 312 is CC BY-NC, so nothing trained on it goes near a client deliverable; 313 is a second crawler while our fetch path is settled.

**Rows 343-344, the 27 Dec import pair.** What it contains: Basalt, a local inference engine for Blackwell cards (343), and human-structure, our own pre-send shape check written from the StoryScope paper (344). Both wired: 343 into the new on-premise-AI offer route, 344 into cold email, page copy and LinkedIn routes. Nothing parked in this pair, and neither is a build we can run today: 343 needs a Blackwell card, and 344's evidence is a one-off pass over 18 messages that cannot be repeated.

**Row 345, SimPy, 28 Dec 2026.** Wired into the clinic appointment-data route, because the wait model behind the walk-in page cannot express priority or a room that opens mid-morning without an event loop. Not parked: it is the one row added today and the lane it serves was built this morning.

**Row 346, Babel, 29 Dec 2026.** Wired into a new billing-document route, because today's invoice page formats every amount by hand and an Arabic reader should see the Arabic currency symbol and direction marks. Not parked: it is the one row added today and the lane it serves was built this morning.

## What this means

The library stops being a count and becomes a set of decisions: 222 rows reachable from a task today, 124 parked with a reason on the record and ready when a task needs them. The duplicate numbering at 77-81 is a defect in the index itself, to fix on the next pass rather than paper over.
