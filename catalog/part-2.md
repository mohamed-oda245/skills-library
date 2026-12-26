# Catalogue part 2 of 8: rows 91-176

Agent frameworks, research tooling, developer tools, what was rejected, the GTM sets and the six-link import.

Read ROUTER.md first: it names the rows for your task type, and this file is the detail behind them. Row numbers continue across the eight parts, so a row keeps its number wherever it lives.

## D. Agent frameworks and templates

| # | Name | What it does | Source | Installable | Licence | Status | Folder |
|---|---|---|---|---|---|---|---|
| 91 | LangGraph | Stateful agent graphs with durable execution and human-in-the-loop. | https://github.com/langchain-ai/langgraph | framework | MIT | VERIFIED | `langgraph/` |
| 92 | CrewAI | Role-based multi-agent crews with tasks and delegation. | https://github.com/crewAIInc/crewAI | framework | MIT | VERIFIED | `crewai/` |
| 93 | PydanticAI | Typed, validated agent framework in the Pydantic style. | https://github.com/pydantic/pydantic-ai | framework | MIT | VERIFIED | `pydanticai/` |
| 94 | OpenAI Agents SDK | OpenAI's own lightweight agents, handoffs and guardrails SDK. | https://github.com/openai/openai-agents-python | framework | MIT | VERIFIED | `openai-agents-sdk/` |
| 95 | Google ADK | Google's Agent Development Kit for building and evaluating agents. | https://github.com/google/adk-python | framework | Apache-2.0 | VERIFIED | `google-adk/` |
| 96 | Mastra | TypeScript agent framework: workflows, memory, evals. | https://github.com/mastra-ai/mastra | framework | NOASSERTION | VERIFIED | `mastra/` |
| 97 | Agno | Fast multi-modal agent framework with memory and knowledge. | https://github.com/agno-agi/agno | framework | Apache-2.0 | VERIFIED | `agno/` |
| 98 | smolagents | Minimal code-writing agents from Hugging Face. | https://github.com/huggingface/smolagents | framework | Apache-2.0 | VERIFIED | `smolagents/` |
| 99 | n8n | Self-hostable workflow automation with 400+ integrations. | https://github.com/n8n-io/n8n | framework | NOASSERTION | VERIFIED | `n8n/` |
| 100 | Vercel AI SDK | TypeScript toolkit for streaming AI apps and tool calls. | https://github.com/vercel/ai | framework | NOASSERTION | VERIFIED | `vercel-ai-sdk/` |

## E. Research sources and deep-research tooling

| # | Name | What it does | Source | Installable | Licence | Status | Folder |
|---|---|---|---|---|---|---|---|
| 101 | gpt-researcher | Autonomous research agent that produces a cited report from many sources. | https://github.com/assafelovic/gpt-researcher | research | Apache-2.0 | VERIFIED | `gpt-researcher/` |
| 102 | STORM | Stanford's research-and-write system that builds a cited long article from scratch. | https://github.com/stanford-oval/storm | research | MIT | VERIFIED | `storm/` |
| 103 | deep-research (dzhng) | Small recursive deep-research loop with breadth and depth controls. | https://github.com/dzhng/deep-research | research | MIT | VERIFIED | `deep-research-dzhng/` |
| 104 | Firecrawl | Turns any site into clean markdown or structured data for research. | https://github.com/firecrawl/firecrawl | research | AGPL-3.0 | VERIFIED | `firecrawl/` |
| 105 | Tavily Python | Search API built for agents, returns extracted content and citations. | https://github.com/tavily-ai/tavily-python | research | MIT | VERIFIED | `tavily-python/` |
| 106 | Exa Python | Neural search client: find pages by meaning, get contents back. | https://github.com/exa-labs/exa-py | research | MIT | VERIFIED | `exa-python/` |
| 107 | Jina Reader | Converts any URL to LLM-ready text with one prefix. | https://github.com/jina-ai/reader | research | Apache-2.0 | VERIFIED | `jina-reader/` |
| 108 | paper-search-mcp | Searches arXiv, PubMed and Semantic Scholar and returns papers with metadata. | https://github.com/openags/paper-search-mcp | research | MIT | VERIFIED | `paper-search-mcp/` |

## F. Developer tools

| # | Name | What it does | Source | Installable | Licence | Status | Folder |
|---|---|---|---|---|---|---|---|
| 109 | DuckDB | Query CSV, Parquet and JSON files with SQL, no server. | https://github.com/duckdb/duckdb | dev tool | MIT | VERIFIED | `duckdb/` |
| 110 | Playwright | Headless browser automation for scraping, testing and monitoring. | https://github.com/microsoft/playwright | dev tool | Apache-2.0 | VERIFIED | `playwright/` |
| 111 | Tesseract OCR | Pulls text and totals out of invoices, receipts and screenshots. | https://github.com/tesseract-ocr/tesseract | dev tool | Apache-2.0 | VERIFIED | `tesseract-ocr/` |
| 112 | Penpot | Open-source design and prototyping tool, self-hostable. | https://github.com/penpot/penpot | dev tool | MPL-2.0 | VERIFIED | `penpot/` |
| 113 | Docling | Parses PDFs, DOCX and slides into structured text and tables for RAG. | https://github.com/docling-project/docling | dev tool | MIT | VERIFIED | `docling/` |
| 114 | Marker | Converts PDFs to markdown with tables and equations intact. | https://github.com/datalab-to/marker | dev tool | Apache-2.0 | VERIFIED | `marker/` |

## G. Marked, not recommended

Opened, then rejected: archived or dormant. They are listed so nobody re-adds them as new.

| Name | Source | Licence | Why not |
|---|---|---|---|
| Flowise | https://github.com/FlowiseAI/Flowise | NOASSERTION | Repo archived (last push 2026-08-13): read-only, no fixes coming |
| open_deep_research | https://github.com/langchain-ai/open_deep_research | MIT | Repo archived (last push 2026-08-10): read-only, no fixes coming |
| STORM | https://github.com/stanford-oval/storm | MIT | Last push 2025-09-30, 14 months dormant: usable code, unmaintained |
| deep-research (dzhng) | https://github.com/dzhng/deep-research | MIT | Last push 2026-04-11, 8 months quiet: the idea is good, the repo is not maintained |

## H. GTM skill sets evaluated 22 Dec 2026

Read for the three gaps in the client-getting machine: scoring a business before we spend effort, deliverability and verification, and reply triage. Licence read from each repo's own file. Nothing here is copied into `skills/` yet; the row records the verdict and the reason, which is what the backlog is for.

| # | Name | What it does | Source | Installable | Licence | Status | Folder |
|---|---|---|---|---|---|---|---|
| 115 | Sales Skills (manypicom) | 31 outbound skills as of 26 Dec 2026, no paid tooling claimed: email-verification, email-deliverability, spf-dkim-dmarc-setup, inbox-rotation-scaling, email-warmup, bounce-recovery, catch-all-risky-emails, spam-filter-triggers, lead-scoring-qualification, icp-definition, job-posting-signals, technographic-signals, reply-handling, cold-email-copywriting, suppression-list-management, outbound-compliance. README states dig, curl, a spreadsheet and patience cover it. | https://github.com/manypicom/sales-skills | collection | MIT | VERIFIED | none (link only, not copied) |
| 116 | Outbound Kit (KrishnaShuk) | 8 skills as of 26 Dec 2026, one job each: hiring-radar (hiring-signal outreach), icp-radar, lead-hunter, rival-xray, call-dossier, dial-ready, talent-scout, zero-slop-email. | https://github.com/KrishnaShuk/outbound-kit | collection | MIT | VERIFIED | none (link only, not copied) |
| 117 | Lead Generation Skills (Arsh-Singh1) | 11 skills as of 26 Dec 2026, no API keys: ideal-customer-profile, lead-scoring, reply-handling, email-deliverability, cold-email, cold-email-sequence, lead-enrichment, outreach-tracker. Discovery sources are OpenStreetMap, the App Store and the business's own site. | https://github.com/Arsh-Singh1/lead-generation-skills | collection | MIT | VERIFIED | none (link only, not copied) |
| 118 | AI Sales Team (zubair-trabzada) | 14 skills and 5 parallel agents as of 26 Dec 2026: sales-qualify (BANT and MEDDIC), sales-prospect, sales-research, sales-contacts, sales-outreach, sales-objections, sales-prep, sales-proposal, sales-report-pdf. Python deps are reportlab, beautifulsoup4, requests: no paid API. | https://github.com/zubair-trabzada/ai-sales-team-claude | collection | MIT | VERIFIED | none (link only, not copied) |
| 119 | GTM Skills (LeadMagic) | 211 skills across 25 categories as of 26 Dec 2026 with a skill lockfile and CI validation. The playbooks are plain markdown; the enrichment skills call LeadMagic and need its key. | https://github.com/LeadMagic/gtm-skills | collection | MIT | VERIFIED | none (link only, not copied) |
| 120 | Claude Outreach (emelia-io) | 16 sub-skills and 5 sub-agents: outreach-icp, outreach-offer, outreach-replies, outreach-deliverability, outreach-verify, outreach-find-email, outreach-find-phone, outreach-sequence, outreach-audit. The sourcing, finding and sending path connects the Emelia MCP server and needs an Emelia account; the ICP, offer and reply sub-skills are prompt text. | https://github.com/emelia-io/claude-outreach | collection | MIT | VERIFIED | none (link only, not copied) |

**Rejected the same day, with the reason:**

| Name | Source | Licence | Why not |
|---|---|---|---|
| Cargo Skills | https://github.com/getcargohq/cargo-skills | MIT | Every skill runs on the Cargo CLI, which is paid |
| Leadsets Skills | https://github.com/leadsets/leadsets-skills | MIT | Each skill calls Leadsets tools and needs a Leadsets account |
| RouterGrowth skills | https://github.com/RouterGrowth/skills | MIT | Pay per call, no free tier |
| MisarReach MCP | https://github.com/Misar-AI/misarreach-mcp | MIT | An MCP server that needs an account to do anything |
| intent-outreach | https://github.com/jeremylongshore/intent-outreach | not read | Drafts only, needs your own data-provider keys |
| claude-skills-linkedin | https://github.com/claude-dev-code/claude-skills-linkedin | not read | Needs LinkupAPI |
| outreach-agent | https://github.com/Abhipaddy8/outreach-agent | not read | Needs Prospeo or Apollo credits |
| ColdIQ GTM Skills | https://github.com/Cold-IQ/ColdIQ-s-GTM-Skills | none (no licence file) | No licence file, and every skill executes on ColdIQ's paid API |
| Extruct gtm-skills | https://github.com/extruct-ai/gtm-skills | none (no licence file) | No licence file, and it needs Extruct, Perplexity, Prospeo, Fullenrich and Instantly keys |
| agent-gtm-skills | https://github.com/chadboyda/agent-gtm-skills | none (no licence file) | No licence file: 18 good playbooks, nothing licensed to copy, no paid account needed either |

## I. From three Instagram links, 22 Dec 2026

Intake from three posts he sent that night. Each item read on the open web, licence read where a licence file was reachable, and one of them run against our own live page.

| # | Name | What it does | Source | Installable | Licence | Status | Folder |
|---|---|---|---|---|---|---|---|
| 121 | Impeccable | Design anti-pattern detector: runs against a live URL and names concrete defects (nested cards, unbalanced headings, contrast, spacing). `npx -y impeccable detect <url>`. | https://github.com/pbakaus/impeccable | npx, no account | Apache-2.0 | VERIFIED (LICENSE read) and RUN on /offer/ 22 Dec | none (npx, not copied) |
| 122 | css-doodle | Generative CSS patterns and backgrounds, no image files. | https://github.com/css-doodle/css-doodle | script tag / npm | MPL-2.0 | guide-read, LICENSE not read | none (link only) |
| 123 | Spectral.js | Pigment-style colour mixing, so palettes blend the way paint does. | https://github.com/rvanwijnen/spectral.js | npm / script tag | MIT | guide-read, LICENSE not read | none (link only) |
| 124 | Motion | Animation library; the maintained successor to Framer Motion. | https://github.com/motiondivision/motion | npm / script tag | MIT | VERIFIED (repo page) | none (link only) |
| 125 | anime.js | Small animation library for timelines and SVG. | https://github.com/juliangarnier/anime | npm / script tag | MIT | VERIFIED (repo page) | none (link only) |
| 126 | 11-paper LLM reading list | The papers under every LLM tool, with arXiv IDs, listed below. | https://www.instagram.com/p/DhDMZ5RDHg1/ | reading | n/a | VERIFIED: all 11 titles checked against the arXiv API 22 Dec | none (link only) |

**Run proof, row 121.** `npx -y impeccable detect https://the5vs-clinic-demos.pages.dev/offer/` returned 2 anti-patterns (`nested-cards` x2) and 1 advisory (`unbalanced-heading`, last line 21% width). Real defects on a page we published.

**The 11 papers (titles read from the slides, each one matched to its arXiv record):**

1. Attention Is All You Need, 2017, Google. https://arxiv.org/abs/1706.03762
2. Scaling Laws for Neural Language Models, 2020, OpenAI. https://arxiv.org/abs/2001.08361
3. Language Models are Few-Shot Learners, 2020, OpenAI. https://arxiv.org/abs/2005.14165
4. Training Compute-Optimal Large Language Models, 2022, DeepMind. https://arxiv.org/abs/2203.15556
5. Chain-of-Thought Prompting Elicits Reasoning in Large Language Models, 2022, Google. https://arxiv.org/abs/2201.11903
6. Training Language Models to Follow Instructions with Human Feedback, 2022, OpenAI. https://arxiv.org/abs/2203.02155
7. Constitutional AI: Harmlessness from AI Feedback, 2022, Anthropic. https://arxiv.org/abs/2212.08073
8. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks, 2020, Meta AI. https://arxiv.org/abs/2005.11401
9. ReAct: Synergizing Reasoning and Acting in Language Models, 2022, Princeton and Google. https://arxiv.org/abs/2210.03629
10. LoRA: Low-Rank Adaptation of Large Language Models, 2021, Microsoft. https://arxiv.org/abs/2106.09685
11. Direct Preference Optimization: Your Language Model is Secretly a Reward Model, 2023, Stanford. https://arxiv.org/abs/2305.18290

The post's own PDF bundle sits behind a "comment PAPERS" gate. The titles are on the public slides, so nothing was taken from the gate.

**Rejected, with the reason:**

| Name | Source | Licence | Why not |
|---|---|---|---|
| Canvas UI | https://github.com/DavidHDev/canvas-ui | no-resale terms | Our pages are commercial work; the licence forbids resale |
| ComfyUI, Wan 2.1, HunyuanVideo, LTX-Video | link 3 caption | mixed | GPU-bound video generation; nothing in this lane can run them without paid compute |
| Theatre.js, React Three Fiber, Babylon.js, Blender MCP | link 3 caption | mixed | 3D stack with no current use in our page set |
| Liquid Glass, Looseleaf, Tegaki, Hairline, ascii.rest, GLSL Studies, MapToPoster, Pixelcore, Anatomy, Cloud Lab, Dimensional Drawing | https://novitckii.com/resources/ai-taste-repos/ | mostly MIT | Visual-asset libraries; parked as a group, nothing in the current page set needs them |

## J. Every item from six links, with a lane and a first use (22-23 Dec 2026)

His rule, 22 Dec: everything imported, nothing dropped, each row carrying the lane it serves and the first real use. Licence column read from the repo's own licence field through the GitHub API on 22 Dec, not from a post. "Free" means free to run here with no paid account; it does not mean free to ship.

| # | Name | What it does | Source | Licence | Free | Lane | First use |
|---|---|---|---|---|---|---|---|
| 127 | Attention Is All You Need (2017) | The transformer paper. | https://arxiv.org/abs/1706.03762 | arXiv licence, free to read | yes | AI positioning, AlphaNova write-ups | none yet: read, not cited. The one line it changes is "we build on transformer-era work", which is already implied |
| 128 | Scaling Laws for Neural Language Models (2020) | Loss falls as a power law in size, data and compute. | https://arxiv.org/abs/2001.08361 | arXiv, free | yes | AlphaNova measurement | none yet: the compute/loss tradeoff is not what we write about |
| 129 | Language Models are Few-Shot Learners (2020) | In-context learning from a few examples. | https://arxiv.org/abs/2005.14165 | arXiv, free | yes | prompt craft, all lanes | none yet: practised, not written up |
| 130 | Training Compute-Optimal LLMs (Chinchilla, 2022) | Data and parameters should scale together. | https://arxiv.org/abs/2203.15556 | arXiv, free | yes | AlphaNova measurement | none yet |
| 131 | Chain-of-Thought Prompting (2022) | Worked steps beat answer-only prompting. | https://arxiv.org/abs/2201.11903 | arXiv, free | yes | prompt craft | none yet |
| 132 | InstructGPT / RLHF (2022) | Human rankings turn a completion engine into an assistant. | https://arxiv.org/abs/2203.02155 | arXiv, free | yes | AI positioning | none yet |
| 133 | Constitutional AI (2022) | The model critiques itself against written rules. | https://arxiv.org/abs/2212.08073 | arXiv, free | yes | how we write agent rules files | USED: it is the reason every rules file we write is a short written constitution rather than a list of preferences. Applied in the library gate tonight |
| 134 | RAG (2020) | Retrieve first, then generate. | https://arxiv.org/abs/2005.11401 | arXiv, free | yes | clinic assistant, AlphaNova | none yet: the clinic bot already answers from clinic data, which is RAG-shaped, but no write-up names it |
| 135 | ReAct (2022) | Reason and act in a loop, using tools. | https://arxiv.org/abs/2210.03629 | arXiv, free | yes | agent design, all lanes | none yet |
| 136 | LoRA (2021) | Freeze the model, train small matrices. | https://arxiv.org/abs/2106.09685 | arXiv, free | yes | AlphaNova | none yet |
| 137 | DPO (2023) | Preference pairs without a reward model. | https://arxiv.org/abs/2305.18290 | arXiv, free | yes | AlphaNova | none yet |
| 138 | GSAP | High-performance JS animation. | https://github.com/greensock/GSAP | own free licence (not OSI) | yes | site and demos | none yet: we animate in CSS today. Licence needs reading before we ship it |
| 139 | Dimensional Drawing | Apple-style dimensional drawings of UI components. | https://github.com/enesozturk/dimensional-drawing | MIT | yes | design assets | none yet |
| 140 | Canvas UI | Creative canvas components with WebGL over real HTML. | https://github.com/DavidHDev/canvas-ui | NOASSERTION: no-resale terms | yes to read and learn | design reference | none, and it will stay none: its licence forbids the commercial use our pages are for |
| 141 | Liquid Glass | Refracting glass controls for React. | https://github.com/bilalgursen/liquid-glass | MIT | yes | design assets | none yet |
| 142 | Looseleaf | 123 hand-drawn-looking React components. | https://github.com/kevintngo/looseleaf | MIT | yes | design assets | none yet |
| 143 | Tegaki | Handwriting animation for any font. | https://github.com/gkurt/tegaki | MIT | yes | video and editing | none yet: a strong candidate for the Arabic title cards |
| 144 | Hairline | Isometric line figures that answer the pointer. | https://github.com/lucasmarkes/hairline | MIT | yes | site and demos | none yet |
| 145 | ascii.rest | Animated ASCII art for the web. | https://github.com/bas3line/ascii | MIT | yes | design assets | none yet |
| 146 | GLSL Studies | 1000 procedural graphics studies for WebGL2. | https://github.com/gokayfem/glsl-studies | MIT | yes | design reference | none yet |
| 147 | MapToPoster | City map art. | https://github.com/originalankur/maptoposter | MIT | yes | design assets | none yet: needs map data, no lane use |
| 148 | Three.js | The 3D library. | https://github.com/mrdoob/three.js | MIT | yes | site and demos | none yet |
| 149 | Pixelcore | Agent skill for pixel-art games and animation. | https://github.com/xikhar/pixelcore | MIT | yes | video and editing | none yet |
| 150 | Anatomy | Agent skill for isometric illustrations of machines. | https://github.com/wheresryan22/anatomy | MIT | yes | design assets | none yet |
| 151 | Cloud Lab | Volumetric clouds in WebGL2. | https://github.com/lovisdotio/cloud-lab | MIT | yes | design reference | none yet |
| 152 | Theatre.js | Motion design editor for the web. | https://github.com/theatre-js/theatre | Apache-2.0 | yes | video and editing | none yet: last push Aug 2024 |
| 153 | React Three Fiber | React renderer for Three.js. | https://github.com/pmndrs/react-three-fiber | MIT | yes | site and demos | none yet |
| 154 | Blender MCP | Drives Blender from an agent. | https://github.com/ahujasid/mcp-for-blender - the old ahujasid/blender-mcp URL redirects here (checked 26 Dec 2026) | **GPL-3.0**, 41,447 stars, pushed 21 Dec 2026 (GitHub API, 26 Dec 2026) | yes | design and 3D | none, and not soon: needs Blender installed. **Copyleft: GPL-3.0, so no code from it goes inside a client deliverable** |
| 155 | Babylon.js | Full 3D engine. | https://github.com/BabylonJS/Babylon.js | Apache-2.0 | yes | site and demos | none yet |
| 156 | ComfyUI | Node-based image and video generation. | https://github.com/Comfy-Org/ComfyUI | GPL-3.0 | yes to run, needs a GPU | video and editing | none, and cannot be: needs GPU compute we do not pay for |
| 157 | Wan 2.1 | Open video generation model. | https://github.com/Wan-Video/Wan2.1 | Apache-2.0 | weights free, needs a GPU | video and editing | none, same reason: GPU compute |
| 158 | HunyuanVideo | Large video generation framework. | https://github.com/Tencent-Hunyuan/HunyuanVideo | Tencent licence, NOASSERTION | weights free, needs a GPU | video and editing | none, same reason |
| 159 | LTX-Video | Fast video generation. | https://github.com/Lightricks/LTX-Video | Apache-2.0 | weights free, needs a GPU | video and editing | none, same reason |
| 160 | mapcn | Map components for product screens. | https://github.com/AnmolSaini16/mapcn - found on 26 Dec 2026; the carousel named it and the repo was behind a DM gate | MIT, 12,413 stars (GitHub API, 26 Dec 2026). Free, no key: MapLibre GL with CARTO basemap tiles free to 1M requests a month with attribution | yes | site and demos | ready: store locator, delivery tracker, choropleth and heatmap blocks, each one shadcn install command |
| 161 | EvilCharts | Chart layer for product screens. | https://github.com/legions-developer/evilcharts - found on 26 Dec 2026, same post named it | MIT, 3,355 stars (GitHub API, 26 Dec 2026). Free, no key; every chart ships twice, once on Recharts and once on ECharts, one engine installed per chart | yes | data and BI delivery | ready: the chart layer for a dashboard build when the chart has to look designed rather than default |
| 162 | Kibo UI | Product block kit for real screens. | https://www.kibo-ui.com/ - page read 26 Dec 2026 | "Free and open source, forever" in its own words; the licence file was not opened, so the exact licence is unverified | yes | site and demos | ready: shadcn registry components - colour picker, QR code, code block, dropzone, marquee, image zoom |
| 163 | ReUI | Product block kit, second option. | https://reui.io/ - page read 26 Dec 2026 | "1,265 free shadcn components" plus a free MCP, per its own page; licence file not opened | yes | site and demos | ready, second option to 162 |
| 164 | Motion Primitives | Motion layer for small interactions. | https://github.com/ibelick/motion-primitives - page and repo read 26 Dec 2026 | MIT, 7,344 stars, last push 28 Sep 2026 (GitHub API, 26 Dec 2026) | yes | site and demos | ready but quiet: three months without a push, re-check before adopting |
| 165 | MengTo/Skills | 294 SKILL.md files as of 26 Dec 2026, for 3D web pages, Codex and Claude. | https://github.com/MengTo/Skills | MIT | yes | site and demos, video | none yet |
| 166 | Scene: cursor robot, rain on glass buttons | A skill for a robot that follows the cursor. | https://github.com/MengTo/Skills (RAIN-HOLLOW.md) | MIT | yes | site and demos | none yet |
| 167 | Scene: 3D objects dissolving into particles | Particle dissolve skill. | same repo, agent-skills/3d | MIT | yes | site and demos | none yet |
| 168 | Scene: ink drawings that reveal on hover | Illustration reveal skill. | same repo, agent-skills/illustration | MIT | yes | design assets | none yet |
| 169 | Scene: endless motorbike ride in Three.js | Three.js scroll scene skill. | same repo, agent-skills/3d | MIT | yes | site and demos | none yet |
| 170 | Scene: a room you can look around | Five skills combined into a walkable room. | https://github.com/MengTo/Skills (ROOM-07.md) | MIT | yes | site and demos | none yet |
| 171 | Skills: video-editing | Editing skill files. | same repo, agent-skills/video-editing | MIT | yes | video and editing | none yet |
| 172 | Skills: procedural-film | Procedural film skill files. | same repo, agent-skills/procedural-film | MIT | yes | video and editing | none yet |
| 173 | Skills: media | Media handling skill files. | same repo, agent-skills/media | MIT | yes | video and editing | none yet |
| 174 | Skills: ui | UI skill files. | same repo, agent-skills/ui | MIT | yes | site and demos | none yet |
| 175 | Skills: web-design | Web design skill files. | same repo, agent-skills/web-design | MIT | yes | site and demos | none yet |
| 176 | Skills: workflow | Workflow skill files. | same repo, agent-skills/workflow | MIT | yes | admin and reporting | none yet |

**Already in the library before tonight, so not rowed twice:** unslop (row in section A), shadcn/ui, Impeccable (121), css-doodle (122), Spectral.js (123), Motion (124), anime.js (125), GSAP and Three.js appear in both the taste list and the video post and are rowed once each (138, 148).

**Sixth link, 22 Dec:** https://www.instagram.com/p/DgaGBSPjYYu/ (sanskaar.ai, "repositories that help you understand how AI agents work"). The caption carries no names, only a "comment Agents" gate; the names are on the slides, and the slides were not read in this pass. No rows from it yet, and no row invented to fill the gap.

**Used tonight out of these 50 rows: 2.** 133 (Constitutional AI, the shape of every rules file we write) and 121 (Impeccable, run on 13 live pages). Everything else carries a lane and no use yet, with the reason on the row.

**End of part 2 of 8. Last row in this file: 176.** If you cannot see that number, your read was truncated: read it with curl or git, not a page fetcher.
