# Catalogue part 1: rows 1-90

Skills from the 12 Dec carousel, his earlier Instagram posts, and the MCP servers.

Read ROUTER.md first: it names the rows for your task type, and this file is the detail behind them. Row numbers continue across the parts, so a row keeps its number wherever it lives.

# Skills and tools library

Everything Mohamed sent, checked by opening the real public source. No row takes a post's word for anything.

Sources: the 48-skill carousel of 12 Dec 2026 (`DgufdD4Fm9k`, @zurihassan.ai); the tool and skill lists he sent 5-11 Dec 2026; and the wider toolkit (MCP servers, agent frameworks, research tooling, developer tools) verified against GitHub today.

**Column meanings**

- `skill folder` - SKILL.md plus references, scripts, assets or templates. Drop it in and it works.
- `prompt-only` - one SKILL.md and nothing else. A prompt someone wrote, wrapped so an agent can load it.
- `tool + skill` - a thin skill file on top of a real npm or pip package.
- `collection` - a repo holding many skills.
- `app/tool`, `mcp`, `framework`, `research`, `dev tool` - real software, not an agent skill. Installable, no SKILL.md to load.

**Counts.** 48 from the carousel: 34 skill folders, 8 prompt-only, 7 tool + skill, 13 collections. 33 from the earlier posts. 40 toolkit entries. 0 NOT FOUND, 0 unopened.

## A. The 48 from the 12 Dec carousel

| # | Name | What it does | Source | Installable | Licence | Status | Folder |
|---|---|---|---|---|---|---|---|
| 1 | Frontend Design | Visual and typography direction for building distinctive UI instead of generic AI-looking pages. | https://github.com/anthropics/skills/tree/main/skills/frontend-design | prompt-only | Apache-2.0 | VERIFIED | `frontend-design/` |
| 2 | Canvas Design | Makes posters and static visual art as PNG and PDF using design-philosophy prompts and bundled fonts. | https://github.com/anthropics/skills/tree/main/skills/canvas-design | skill folder | Apache-2.0 | VERIFIED | `canvas-design/` |
| 3 | Algorithmic Art | Generates p5.js generative art with seeded randomness and interactive parameters. | https://github.com/anthropics/skills/tree/main/skills/algorithmic-art | skill folder | Apache-2.0 | VERIFIED | `algorithmic-art/` |
| 4 | Theme Factory | Applies one of 10 preset colour and font themes to slides, docs, reports and landing pages. | https://github.com/anthropics/skills/tree/main/skills/theme-factory | skill folder | Apache-2.0 | VERIFIED | `theme-factory/` |
| 5 | Nothing Design | Applies the Nothing (monochrome industrial) design language to UI on request. | https://github.com/dominikmartn/nothing-design-skill/tree/main/nothing-design | skill folder | MIT | VERIFIED | `nothing-design/` |
| 6 | Color Expert | Colour science reference: spaces, palettes, ramps, gradients, contrast and accessibility. | https://github.com/meodai/skill.color-expert | skill folder | CC BY 4.0 | VERIFIED; reference text, not an agent instruction set (add the boundary lines before it goes into a client build) | `color-expert/` |
| 7 | Excalidraw Diagram | Writes Excalidraw JSON so an agent can draw architecture, workflow and concept diagrams. | https://github.com/coleam00/excalidraw-diagram-skill | skill folder | none (no licence file) | VERIFIED | `excalidraw-diagram/` |
| 8 | Remotion | Official Remotion agent skills for building videos in React (create, render, captions, maps, elements). | https://github.com/remotion-dev/skills/tree/main/skills | collection | none (no licence file) | VERIFIED | `remotion-skills/` |
| 9 | Humanizer | Rewrites AI-sounding prose into the writer's voice by hunting specific AI tells. | https://github.com/blader/humanizer | skill folder | MIT | VERIFIED | `humanizer/` |
| 10 | Copywriting | Writes or rewrites page copy and picks the headline, promise and message to lead with. | https://github.com/coreyhaines31/marketingskills/tree/main/skills/copywriting | skill folder | MIT | VERIFIED | `copywriting/` |
| 11 | Marketing Psychology | Applies behavioural science and mental models to marketing, and flags dishonest persuasion. | https://github.com/coreyhaines31/marketingskills/tree/main/skills/marketing-psychology | prompt-only | MIT | VERIFIED | `marketing-psychology/` |
| 12 | Twitter Algorithm Optimizer | Rewrites tweets for reach against the open-sourced X ranking signals. | https://github.com/ComposioHQ/awesome-claude-skills/tree/master/twitter-algorithm-optimizer | prompt-only | none (no licence file) | VERIFIED | `twitter-algorithm-optimizer/` |
| 13 | TweetClaw | Posts, replies, searches and exports followers on X through the Xquik API; not affiliated with X. | https://github.com/Xquik-dev/tweetclaw/tree/master/skills/tweetclaw | tool + skill | MIT | VERIFIED | `tweetclaw/` |
| 14 | Content Research Writer | Researches, cites and iterates a long article section by section. | https://github.com/ComposioHQ/awesome-claude-skills/tree/master/content-research-writer | prompt-only | none (no licence file) | VERIFIED | `content-research-writer/` |
| 15 | Advertising Skills | Direct-response ad packs: copy chief, headline matrix, mechanism builder, objection handling, QA. | https://github.com/realkimbarrett/advertising-skills/tree/main/skills | collection | none (no licence file) | VERIFIED | `advertising-skills/` |
| 16 | Doc Co-Authoring | Structured workflow for co-writing specs, proposals and decision docs with the user. | https://github.com/anthropics/skills/tree/main/skills/doc-coauthoring | prompt-only | Apache-2.0 | VERIFIED | `doc-coauthoring/` |
| 17 | Marketing Skills | 53 marketing skills as of 26 Dec 2026: CRO, copy, SEO, ads, pricing, email, analytics, launch, retention. | https://github.com/coreyhaines31/marketingskills/tree/main/skills | collection | MIT | VERIFIED | `marketing-skills/` |
| 18 | SEO Audit | Full-site SEO audit with a scored, prioritised report. | https://github.com/coreyhaines31/marketingskills/tree/main/skills/seo-audit | skill folder | MIT | VERIFIED | `seo-audit/` |
| 19 | Page CRO | Conversion review of a page or form with prioritised fixes (skill renamed from page-cro to cro in v2). | https://github.com/coreyhaines31/marketingskills/tree/main/skills/cro | skill folder | MIT | VERIFIED | `page-cro/` |
| 20 | Claude SEO | SEO plugin suite: audits, technical, backlinks, content briefs, schema, competitor pages. | https://github.com/AgriciDaniel/claude-seo/tree/main/skills | collection | MIT | VERIFIED | `claude-seo/` |
| 21 | Competitive Ads Extractor | Pulls competitors' live ads from ad libraries and analyses the messaging that works. | https://github.com/ComposioHQ/awesome-claude-skills/tree/master/competitive-ads-extractor | prompt-only | none (no licence file) | VERIFIED | `competitive-ads-extractor/` |
| 22 | Wondelai Skills | 60+ business and marketing framework skills (StoryBrand, Mom Test, JTBD, Hormozi, positioning). | https://github.com/wondelai/skills | collection | MIT | VERIFIED; reference text, not an agent instruction set (add the boundary lines before it goes into a client build) | `wondelai-skills/` |
| 23 | StoryBrand Messaging | Clarifies brand messaging with the StoryBrand structure, customer as hero. | https://github.com/wondelai/skills/tree/main/storybrand-messaging | skill folder | MIT | VERIFIED | `storybrand-messaging/` |
| 24 | $100M Offers | Builds offers with Hormozi's Value Equation, bonus stacking and guarantee design. | https://github.com/wondelai/skills/tree/main/hundred-million-offers | skill folder | MIT | VERIFIED | `hundred-million-offers/` |
| 25 | Last30Days | Researches what happened on a topic in the last 30 days across social sources. | https://github.com/mvanhorn/last30days-skill/tree/main/skills/last30days | tool + skill | MIT | VERIFIED | `last30days/` |
| 26 | Deep Research | Multi-source research with source tiering and quality gates, run by parallel agents. | https://github.com/robertnowell/deep-research/tree/main/skills/deep-research | skill folder | MIT | VERIFIED | `deep-research/` |
| 27 | NotebookLM | Queries the user's NotebookLM notebooks for citation-backed answers via browser automation. | https://github.com/PleasePrompto/notebooklm-skill | tool + skill | MIT | VERIFIED | `notebooklm/` |
| 28 | Daydream | Mines an Obsidian vault for non-obvious connections between random note pairs. | https://github.com/glebis/claude-skills/tree/main/daydream | skill folder | MIT | VERIFIED | `daydream/` |
| 29 | Autoresearch | Autonomous loop: change, measure, keep or discard, against any metric. | https://github.com/uditgoenka/autoresearch/tree/master/claude-plugin/skills/autoresearch | skill folder | MIT | VERIFIED | `autoresearch/` |
| 30 | Vexor | Semantic file and code search from the shell (pip package vexor). | https://github.com/scarletkc/vexor/tree/main/plugins/vexor/skills/vexor-cli | tool + skill | MIT | VERIFIED | `vexor/` |
| 31 | Skill Seekers | Turns docs sites, repos and PDFs into installable agent skills (pip package skill-seekers). | https://github.com/yusufkaraaslan/Skill_Seekers/tree/development/skills/skill-seekers | tool + skill | MIT | VERIFIED | `skill-seekers/` |
| 32 | The Mom Test | Customer-interview rules that stop you leading the witness and collecting fake validation. | https://github.com/wondelai/skills/tree/main/mom-test | skill folder | MIT | VERIFIED | `mom-test/` |
| 33 | PM Skills | 68 product-management skills as of 26 Dec 2026, across discover, define, develop, deliver, measure, iterate. | https://github.com/product-on-purpose/pm-skills/tree/main/skills | collection | Apache-2.0 | VERIFIED | `pm-skills/` |
| 34 | Jobs To Be Done | Finds the job a customer hires a product to do, then reframes positioning around it. | https://github.com/wondelai/skills/tree/main/jobs-to-be-done | skill folder | MIT | VERIFIED | `jobs-to-be-done/` |
| 35 | Product Manager Skills | 220 skill files as of 26 Dec 2026 (discovery, pricing, GTM, retention, EOL). Non-commercial licence: not for paid client work. | https://github.com/deanpeters/Product-Manager-Skills/tree/main/skills | collection | CC BY-NC-SA 4.0 | VERIFIED | `product-manager-skills/` |
| 36 | Skill Creator | Creates, edits and evaluates new agent skills, with an eval viewer. | https://github.com/anthropics/skills/tree/main/skills/skill-creator | skill folder | Apache-2.0 | VERIFIED | `skill-creator/` |
| 37 | Brand Guidelines | Applies Anthropic's brand colours and typography to an artifact. | https://github.com/anthropics/skills/tree/main/skills/brand-guidelines | prompt-only | Apache-2.0 | VERIFIED | `brand-guidelines/` |
| 38 | Internal Comms | Writes internal communications in a company's own formats. | https://github.com/anthropics/skills/tree/main/skills/internal-comms | skill folder | Apache-2.0 | VERIFIED | `internal-comms/` |
| 39 | Tailored Resume Generator | Reads a job description and rewrites the CV to match it. | https://github.com/ComposioHQ/awesome-claude-skills/tree/master/tailored-resume-generator | prompt-only | none (no licence file) | VERIFIED | `tailored-resume-generator/` |
| 40 | Document Skills | Official docx, pdf, pptx and xlsx skills: create, read and edit Office files and PDFs properly. | https://github.com/anthropics/skills/tree/main/skills | collection | Apache-2.0 | VERIFIED | `document-skills/` |
| 41 | Superpowers | 46-skill software development methodology: brainstorm, plan, TDD, debug, review, verify. | https://github.com/obra/superpowers/tree/main/skills | collection | MIT | VERIFIED | `superpowers/` |
| 42 | Repomix Explorer | Packs a repo into one file, then explores and searches it (npm package repomix). | https://github.com/yamadashy/repomix/tree/main/skills/repomix-explorer | tool + skill | MIT | VERIFIED | `repomix-explorer/` |
| 43 | Antfu's Skills | Anthony Fu's framework skills: Vue, Nuxt, Vite, Vitest, pnpm, UnoCSS, Pinia and more. | https://github.com/antfu/skills/tree/main/skills | collection | MIT | VERIFIED | `antfu-skills/` |
| 44 | Dev Browser | Browser automation CLI with persistent named pages (npm package dev-browser). | https://github.com/SawyerHood/dev-browser/tree/main/skills/dev-browser | tool + skill | MIT | VERIFIED | `dev-browser/` |
| 45 | Webapp Testing | Drives Playwright to test a local web app: click, screenshot, debug UI. | https://github.com/anthropics/skills/tree/main/skills/webapp-testing | skill folder | Apache-2.0 | VERIFIED | `webapp-testing/` |
| 46 | MCP Builder | Builds MCP servers that expose tools to LLMs, with a best-practices reference. | https://github.com/anthropics/skills/tree/main/skills/mcp-builder | skill folder | Apache-2.0 | VERIFIED | `mcp-builder/` |
| 47 | Web Artifacts Builder | Builds multi-component React/Tailwind/shadcn HTML artifacts with bundled scripts. | https://github.com/anthropics/skills/tree/main/skills/web-artifacts-builder | skill folder | Apache-2.0 | VERIFIED | `web-artifacts-builder/` |
| 48 | Vercel Agent Skills | Vercel's agent skills: deploy to Vercel, React best practices, web design guidelines, CLI with tokens. | https://github.com/vercel-labs/agent-skills/tree/main/skills | collection | none (no licence file) | VERIFIED | `vercel-agent-skills/` |

## B. From his earlier Instagram posts, 5-11 Dec 2026

| # | Name | What it does | Source | Installable | Licence | Status | Folder |
|---|---|---|---|---|---|---|---|
| 49 | unslop | Turns AI-looking, vibecoded UI into a designed interface with its own direction. | https://github.com/heydamir/unslop/tree/main/skills/unslop | skill folder | CC BY 4.0 | VERIFIED | `unslop/` |
| 50 | UI/UX Pro Max | Design intelligence for web, mobile and desktop UI: colour and type tables, UX rules by industry. | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/main/.claude/skills/ui-ux-pro-max | skill folder | MIT | VERIFIED | `ui-ux-pro-max/` |
| 51 | Diagram Design | Editorial, branded diagrams: architecture, flowcharts, sequence, ER, timelines, git graphs. | https://github.com/cathrynlavery/diagram-design/tree/main/skills/diagram-design | skill folder | MIT | VERIFIED | `diagram-design/` |
| 52 | Hallmark | Anti-AI-slop design skill plus 50 finished page themes for new sites. | https://github.com/Nutlope/hallmark/tree/main/skills/hallmark | skill folder | MIT | VERIFIED | `hallmark/` |
| 53 | PPT Master | Builds editable PPTX decks with reusable brand, style and layout decks. | https://github.com/hugohe3/ppt-master/tree/main/skills/ppt-master | skill folder | MIT | VERIFIED | `ppt-master/` |
| 54 | Grill Me | Interviews you relentlessly about a plan until every branch of the decision is settled. | https://github.com/mattpocock/ai-engineer-workshop-2026-project/tree/main/.claude/skills/grill-me | skill folder | none (no licence file) | VERIFIED | `grill-me/` |
| 55 | Caveman | Terse mode: answer first, fluff gone, technical facts kept. | https://github.com/Juliusbrussee/caveman/tree/main/skills/caveman | skill folder | Apache-2.0 | VERIFIED | `caveman/` |
| 56 | Hyperframes | Writes HTML and renders it to frame-exact video. | https://github.com/heygen-com/hyperframes/tree/main/skills/hyperframes | skill folder | Apache-2.0 | VERIFIED | `hyperframes/` |
| 57 | Scrollcraft | Builds premium scroll-driven websites as an agent skill. | https://github.com/nateherkai/scroll-craft | skill folder | MIT | VERIFIED | `scrollcraft/` |
| 58 | Ponytail | Lazy-senior-dev mode: smallest change that fully solves the task, in one readable reply. | https://github.com/DietrichGebert/ponytail/tree/main/skills/ponytail | skill folder | MIT | VERIFIED | `ponytail/` |
| 59 | Open SEO | Open-source Semrush/Ahrefs alternative for keyword and rank research. | https://github.com/every-app/open-seo | app/tool | MIT | VERIFIED | `open-seo/` |
| 60 | T3 Code | Open-source control plane for coding agents: drive Claude Code and Codex from anywhere. | https://github.com/pingdotgg/t3code | app/tool | MIT | VERIFIED | `t3-code/` |
| 61 | AutoClip | Local open-source OpusClip alternative: long video in, short clips out, plus an MCP server. | https://github.com/zhouxiaoka/autoclip | app/tool | MIT | VERIFIED | `autoclip/` |
| 62 | VoiceStudio | Fully local ElevenLabs alternative: voice cloning, dubbing, dictation, transcription. AGPL: check before client work. | https://github.com/debpalash/VoiceStudio | app/tool | AGPL-3.0 | VERIFIED | `voicestudio/` |
| 63 | Google Workspace CLI | One command-line tool for Drive, Gmail, Calendar and the rest of Workspace. | https://github.com/googleworkspace/cli | app/tool | Apache-2.0 | VERIFIED | `google-workspace-cli/` |
| 64 | OpenHands | Open AI-driven software development agent platform. | https://github.com/OpenHands/OpenHands | app/tool | MIT | VERIFIED | `openhands/` |
| 65 | Langflow | Visual builder for deploying agents and workflows. | https://github.com/langflow-ai/langflow | app/tool | MIT | VERIFIED | `langflow/` |
| 66 | Ollama | Runs open models locally with no API key. | https://github.com/ollama/ollama | app/tool | MIT | VERIFIED | `ollama/` |
| 67 | free-for-dev | List of SaaS and infra services with real free tiers. | https://github.com/ripienaar/free-for-dev | app/tool | none (no licence file) | VERIFIED | `free-for-dev/` |
| 68 | Pipecat | Framework for voice agents and realtime multimodal apps. | https://github.com/pipecat-ai/pipecat | app/tool | BSD-2-Clause | VERIFIED | `pipecat/` |
| 69 | Cline | Autonomous coding agent as SDK, IDE extension and CLI. | https://github.com/cline/cline | app/tool | Apache-2.0 | VERIFIED | `cline/` |
| 70 | Postiz | Agentic social media scheduling tool. AGPL: check before client work. | https://github.com/gitroomhq/postiz-app | app/tool | AGPL-3.0 | VERIFIED | `postiz/` |
| 71 | AnythingLLM | Local-first private assistant over your own documents. | https://github.com/Mintplex-Labs/anything-llm | app/tool | MIT | VERIFIED | `anythingllm/` |
| 72 | AutoGPT | Agent platform for research, content and operations tasks. | https://github.com/Significant-Gravitas/AutoGPT | app/tool | none (no licence file) | VERIFIED | `autogpt/` |
| 73 | LangChain | Agent engineering framework and integrations. | https://github.com/langchain-ai/langchain | app/tool | MIT | VERIFIED | `langchain/` |
| 74 | Dify | Self-hostable workspace for agentic workflows and RAG. | https://github.com/langgenius/dify | app/tool | none (no licence file) | VERIFIED | `dify/` |
| 75 | MetaGPT | Multi-agent framework that assigns software-team roles to agents. | https://github.com/FoundationAgents/MetaGPT | app/tool | MIT | VERIFIED | `metagpt/` |
| 76 | AutoGen | Microsoft's framework for multi-agent conversations. | https://github.com/microsoft/autogen | app/tool | CC BY 4.0 | VERIFIED | `autogen/` |
| 335 | Claude Ads | Paid-media pack: reads an ad account and writes a cross-platform ad strategy report. | https://github.com/AgriciDaniel/claude-ads | collection | MIT | VERIFIED; reference text, not an agent instruction set (add the boundary lines before it goes into a client build) | `claude-ads/` |
| 336 | Skills Janitor | Shows which installed skills you actually use, so the rest can be cut. | https://github.com/khendzel/skills-janitor/tree/main/skills | collection | MIT | VERIFIED | `skills-janitor/` |
| 337 | Squeez | Token optimiser: compresses what Claude reads down to the part that matters. | https://github.com/claudioemmanuel/squeez | app/tool | Apache-2.0 | VERIFIED | `squeez/` |
| 338 | Figma Generate Design | Builds or updates Figma screens from a brief, reusing editable layers. | https://github.com/figma/mcp-server-guide/tree/main/skills/figma-generate-design | skill folder | none (no licence file) | VERIFIED | `figma-generate-design/` |
| 339 | Slack GIF Creator | Creates animated GIFs sized and validated for Slack. | https://github.com/anthropics/skills/tree/main/skills/slack-gif-creator | skill folder | Apache-2.0 | VERIFIED | `slack-gif-creator/` |


**Rows 335-339 were written as 77-81 and collided with the MCP block below, which has used 77-90 since 12 Dec; they were renumbered on 26 Dec 2026. The MCP numbers are the ones every route points at.**

## C. MCP servers, by what they connect to

| # | Name | What it does | Source | Installable | Licence | Status | Folder |
|---|---|---|---|---|---|---|---|
| 77 | GitHub MCP Server | Repos, issues, PRs, Actions and code search for any MCP client. | https://github.com/github/github-mcp-server | mcp | MIT | VERIFIED | `github-mcp-server/` |
| 78 | Playwright MCP | Drives a real browser through accessibility trees: click, type, read pages. | https://github.com/microsoft/playwright-mcp | mcp | Apache-2.0 | VERIFIED | `playwright-mcp/` |
| 79 | Chrome DevTools MCP | Console, network and performance of a live Chrome tab. | https://github.com/ChromeDevTools/chrome-devtools-mcp | mcp | Apache-2.0 | VERIFIED | `chrome-devtools-mcp/` |
| 80 | Context7 | Current, version-correct docs for libraries, so an agent stops writing against old APIs. | https://github.com/upstash/context7 | mcp | MIT | VERIFIED | `context7/` |
| 81 | Filesystem MCP | Official reference servers, including filesystem, memory and sequential thinking. | https://github.com/modelcontextprotocol/servers | mcp | NOASSERTION | VERIFIED | `filesystem-mcp/` |
| 82 | Supabase MCP | Query and manage a Supabase Postgres project. | https://github.com/supabase-community/supabase-mcp | mcp | Apache-2.0 | VERIFIED | `supabase-mcp/` |
| 83 | Cloudflare MCP | DNS, Workers, Pages, R2 and D1 on Cloudflare. | https://github.com/cloudflare/mcp-server-cloudflare | mcp | Apache-2.0 | VERIFIED | `cloudflare-mcp/` |
| 84 | Notion MCP | Read and write Notion pages and databases through the official API. | https://github.com/makenotion/notion-mcp-server | mcp | MIT | VERIFIED | `notion-mcp/` |
| 85 | Firecrawl MCP | Crawl, scrape and search the web, returning clean markdown for an agent. | https://github.com/firecrawl/firecrawl-mcp-server | mcp | MIT | VERIFIED | `firecrawl-mcp/` |
| 86 | Exa MCP | Semantic web search built for agents. | https://github.com/exa-labs/exa-mcp-server | mcp | MIT | VERIFIED | `exa-mcp/` |
| 87 | Stripe MCP | Stripe payments, customers and invoices as tools. | https://github.com/stripe/agent-toolkit | mcp | MIT | VERIFIED | `stripe-mcp/` |
| 88 | Figma MCP | Hands an agent a Figma file's layout, so it builds from the design instead of guessing. | https://github.com/GLips/Figma-Context-MCP | mcp | MIT | VERIFIED | `figma-mcp/` |
| 89 | n8n MCP | Lets an agent build and edit n8n workflows. | https://github.com/czlonkowski/n8n-mcp | mcp | MIT | VERIFIED | `n8n-mcp/` |
| 90 | Postgres MCP Pro | Index tuning, health checks and safe SQL against Postgres. | https://github.com/crystaldba/postgres-mcp | mcp | MIT | VERIFIED | `postgres-mcp-pro/` |

**End of part 1. Last row in this file: 90.** If you cannot see that number, your read was truncated: read it with curl or git, not a page fetcher.
