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
| 6 | Color Expert | Colour science reference: spaces, palettes, ramps, gradients, contrast and accessibility. | https://github.com/meodai/skill.color-expert | skill folder | CC BY 4.0 | VERIFIED | `color-expert/` |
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
| 17 | Marketing Skills | 73 marketing skills: CRO, copy, SEO, ads, pricing, email, analytics, launch, retention. | https://github.com/coreyhaines31/marketingskills/tree/main/skills | collection | MIT | VERIFIED | `marketing-skills/` |
| 18 | SEO Audit | Full-site SEO audit with a scored, prioritised report. | https://github.com/coreyhaines31/marketingskills/tree/main/skills/seo-audit | skill folder | MIT | VERIFIED | `seo-audit/` |
| 19 | Page CRO | Conversion review of a page or form with prioritised fixes (skill renamed from page-cro to cro in v2). | https://github.com/coreyhaines31/marketingskills/tree/main/skills/cro | skill folder | MIT | VERIFIED | `page-cro/` |
| 20 | Claude SEO | SEO plugin suite: audits, technical, backlinks, content briefs, schema, competitor pages. | https://github.com/AgriciDaniel/claude-seo/tree/main/skills | collection | MIT | VERIFIED | `claude-seo/` |
| 21 | Competitive Ads Extractor | Pulls competitors' live ads from ad libraries and analyses the messaging that works. | https://github.com/ComposioHQ/awesome-claude-skills/tree/master/competitive-ads-extractor | prompt-only | none (no licence file) | VERIFIED | `competitive-ads-extractor/` |
| 22 | Wondelai Skills | 60+ business and marketing framework skills (StoryBrand, Mom Test, JTBD, Hormozi, positioning). | https://github.com/wondelai/skills | collection | MIT | VERIFIED | `wondelai-skills/` |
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
| 33 | PM Skills | 68 product-management skills across discover, define, develop, deliver, measure, iterate. | https://github.com/product-on-purpose/pm-skills/tree/main/skills | collection | Apache-2.0 | VERIFIED | `pm-skills/` |
| 34 | Jobs To Be Done | Finds the job a customer hires a product to do, then reframes positioning around it. | https://github.com/wondelai/skills/tree/main/jobs-to-be-done | skill folder | MIT | VERIFIED | `jobs-to-be-done/` |
| 35 | Product Manager Skills | 130+ PM skills (discovery, pricing, GTM, retention, EOL). Non-commercial licence: not for paid client work. | https://github.com/deanpeters/Product-Manager-Skills/tree/main/skills | collection | CC BY-NC-SA 4.0 | VERIFIED | `product-manager-skills/` |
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
| 77 | Claude Ads | Paid-media pack: reads an ad account and writes a cross-platform ad strategy report. | https://github.com/AgriciDaniel/claude-ads | collection | MIT | VERIFIED | `claude-ads/` |
| 78 | Skills Janitor | Shows which installed skills you actually use, so the rest can be cut. | https://github.com/khendzel/skills-janitor/tree/main/skills | collection | MIT | VERIFIED | `skills-janitor/` |
| 79 | Squeez | Token optimiser: compresses what Claude reads down to the part that matters. | https://github.com/claudioemmanuel/squeez | app/tool | Apache-2.0 | VERIFIED | `squeez/` |
| 80 | Figma Generate Design | Builds or updates Figma screens from a brief, reusing editable layers. | https://github.com/figma/mcp-server-guide/tree/main/skills/figma-generate-design | skill folder | none (no licence file) | VERIFIED | `figma-generate-design/` |
| 81 | Slack GIF Creator | Creates animated GIFs sized and validated for Slack. | https://github.com/anthropics/skills/tree/main/skills/slack-gif-creator | skill folder | Apache-2.0 | VERIFIED | `slack-gif-creator/` |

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
| 115 | Sales Skills (manypicom) | 31 outbound skills with no paid tooling claimed: email-verification, email-deliverability, spf-dkim-dmarc-setup, inbox-rotation-scaling, email-warmup, bounce-recovery, catch-all-risky-emails, spam-filter-triggers, lead-scoring-qualification, icp-definition, job-posting-signals, technographic-signals, reply-handling, cold-email-copywriting, suppression-list-management, outbound-compliance. README states dig, curl, a spreadsheet and patience cover it. | https://github.com/manypicom/sales-skills | collection | MIT | VERIFIED | none (link only, not copied) |
| 116 | Outbound Kit (KrishnaShuk) | 8 skills, one job each: hiring-radar (hiring-signal outreach), icp-radar, lead-hunter, rival-xray, call-dossier, dial-ready, talent-scout, zero-slop-email. | https://github.com/KrishnaShuk/outbound-kit | collection | MIT | VERIFIED | none (link only, not copied) |
| 117 | Lead Generation Skills (Arsh-Singh1) | 11 skills, no API keys: ideal-customer-profile, lead-scoring, reply-handling, email-deliverability, cold-email, cold-email-sequence, lead-enrichment, outreach-tracker. Discovery sources are OpenStreetMap, the App Store and the business's own site. | https://github.com/Arsh-Singh1/lead-generation-skills | collection | MIT | VERIFIED | none (link only, not copied) |
| 118 | AI Sales Team (zubair-trabzada) | 14 skills and 5 parallel agents: sales-qualify (BANT and MEDDIC), sales-prospect, sales-research, sales-contacts, sales-outreach, sales-objections, sales-prep, sales-proposal, sales-report-pdf. Python deps are reportlab, beautifulsoup4, requests: no paid API. | https://github.com/zubair-trabzada/ai-sales-team-claude | collection | MIT | VERIFIED | none (link only, not copied) |
| 119 | GTM Skills (LeadMagic) | 211 skills across 25 categories with a skill lockfile and CI validation. The playbooks are plain markdown; the enrichment skills call LeadMagic and need its key. | https://github.com/LeadMagic/gtm-skills | collection | MIT | VERIFIED | none (link only, not copied) |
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
| 154 | Blender MCP | Drives Blender from an agent. | https://github.com/ahujasid/blender-mcp | licence not read (repo moved) | yes | design and 3D | none, and not soon: needs Blender installed |
| 155 | Babylon.js | Full 3D engine. | https://github.com/BabylonJS/Babylon.js | Apache-2.0 | yes | site and demos | none yet |
| 156 | ComfyUI | Node-based image and video generation. | https://github.com/Comfy-Org/ComfyUI | GPL-3.0 | yes to run, needs a GPU | video and editing | none, and cannot be: needs GPU compute we do not pay for |
| 157 | Wan 2.1 | Open video generation model. | https://github.com/Wan-Video/Wan2.1 | Apache-2.0 | weights free, needs a GPU | video and editing | none, same reason: GPU compute |
| 158 | HunyuanVideo | Large video generation framework. | https://github.com/Tencent-Hunyuan/HunyuanVideo | Tencent licence, NOASSERTION | weights free, needs a GPU | video and editing | none, same reason |
| 159 | LTX-Video | Fast video generation. | https://github.com/Lightricks/LTX-Video | Apache-2.0 | weights free, needs a GPU | video and editing | none, same reason |
| 160 | mapcn | Map components for product screens. | https://www.instagram.com/p/Dg7KiugHEb2/ (named in caption) | not read | unknown | site and demos | none yet: link 4 named it, the repo link is behind a DM gate |
| 161 | EvilCharts | Chart layer for product screens. | same post | not read | unknown | data and BI delivery | none yet, same reason |
| 162 | Kibo UI | Product block kit for real screens. | same post | not read | unknown | site and demos | none yet, same reason |
| 163 | ReUI | Product block kit, second option. | same post | not read | unknown | site and demos | none yet, same reason |
| 164 | Motion Primitives | Motion layer for small interactions. | same post | not read | unknown | site and demos | none yet, same reason |
| 165 | MengTo/Skills | 310 agent skill files for 3D web pages, Codex and Claude. | https://github.com/MengTo/Skills | MIT | yes | site and demos, video | none yet |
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

## K. Seventh link, 23 Dec 2026

https://www.instagram.com/reel/DhPOIX1KXLj/ (gamal_ai_, Arabic, 17h old at intake). The caption names nothing: it says the tool is free and open source and that the name comes by commenting "open". The name is on screen in the reel itself, in Arabic: "البرنامج ده اسمه Freefall" ("this program is called Freefall"), shown over a demo of a Gmail screen taking the spoken instruction "Reply to Grace at Elim Physio. Tuesday at 10 works." Nothing came from the comment gate.

| # | Name | What it does | Source | Licence | Free | Lane | First use |
|---|---|---|---|---|---|---|---|
| 177 | Freefall | Voice and screen agent: it streams your screen and your voice, plans with a large model and hands quick judgments to a fast one, then clicks, types and scrolls in your apps. macOS 14+ (Windows and Linux in preview). Works with any model: OpenAI, Anthropic, Gemini, OpenRouter or a local one. MIT, 40,131 stars, pushed the day of intake. | https://github.com/walidboulanouar/freefall | MIT | the app is free; running it needs a model, local or an API key | none of ours yet | Parked, not used: it is a desktop app and our lanes run in a headless sandbox with no desktop to drive. It becomes useful the day a task needs to operate his own Mac, which is his machine and not ours |

## L. Eighth and ninth links, 23 Dec 2026

**Eighth:** https://www.instagram.com/reel/DfbO_2xP4cy/ (stevan.mp4, 6w). Its caption names no tool. The reel ranks 17 client-acquisition methods in five bands, read off the frames: ELITE (personalised Loom, inbound community, client referrals, ultra-targeted DM, cold personalised Loom); SOLID (niche cold DM, authority content, free audit, cold email); OKAY (portfolio website, LinkedIn outreach, social presence); LIMIT (generic cold email, outsourcing your outbound, cold email blast); AVOID (wait to be found, spam work for free, competing on Elance). The gated "CLIENTS" training was not used.

**Ninth:** https://www.instagram.com/reel/DhAYRmuAyt4/ (nick_saraev, 6d). Names one tool, Reverse API Engineer, verified at https://github.com/kalil0321/reverse-api-engineer: MIT, 7,703 stars, pushed the day of intake, installs with `uv tool install reverse-api-engineer`, and drives an existing coding agent (Claude Code by default, or Codex, Cursor, Copilot, OpenCode, Hermes). It watches a site's own network traffic and writes a typed API client from it.

| # | Name | What it does | Source | Licence | Free | Lane | First use |
|---|---|---|---|---|---|---|---|
| 178 | Client-acquisition ranking (17 methods) | A ranked list of how freelance and agency work actually arrives, from ELITE to AVOID. Not a tool: a method sheet. | https://www.instagram.com/reel/DfbO_2xP4cy/ | n/a | yes | client hunt, cold email | Routed, not yet used on a send: it is the check we run on our channel mix before writing. It names three things we do not do at all (client referrals, inbound community, a personalised Loom) and one we do too much of (cold email alone) |
| 179 | Reverse API Engineer | Watches a website's own requests while an agent browses it, then writes a typed API client from what it saw. Needs an existing coding-agent login to drive it. | https://github.com/kalil0321/reverse-api-engineer | MIT | yes to install; needs a coding agent | data and BI, research | Routed for a data job, with a guardrail: only against sites whose terms allow it. The post advertises LinkedIn, Instagram and Reddit; we do not do that |

## M. Tenth link, 23 Dec 2026

https://www.instagram.com/p/Dgw64JEE1lP/ (julian.goldie_, 1w). The caption names everything publicly: Hermes Agent and five of its skills, with the command to find each. The comment gate only offers the same five as a DM bundle, so nothing was taken from it.

| # | Name | What it does | Source | Licence | Free | Lane | First use |
|---|---|---|---|---|---|---|---|
| 180 | Hermes Agent | An open-source agent runtime with a skills hub (the post claims 100,000+ skills; the hub is searched with `hermes skills search`). You bring the model. 275,495 stars, pushed the day of intake. | https://github.com/NousResearch/hermes-agent | LICENSE is the MIT text ("MIT License, Copyright (c) 2025 Nous Research"), but GitHub reports NOASSERTION, so read the file before we ship anything built on it | yes; the model is yours | building an agent or a skill; also a candidate runtime for the voice-and-screen line | Routed, not yet run: it is the second runtime that could host a voice agent with skills, next to Freefall. Not tested tonight, and not to be installed before the key question is settled |
| 181 | Skill: system-atlas | Builds a 3D city that shows how a team or a project flows. `hermes skills search system-atlas` | Hermes Skills Hub, named in https://www.instagram.com/p/Dgw64JEE1lP/ | hub skill, licence not read | yes | demo build, client pitch | Routed: it is the one thing in this post worth building for us. A 3D map of a clinic's day (who calls whom, where the queue forms) is a sales asset that shows an office its own problem, which is what our offer page argues in words |
| 182 | Skill: dream-loop | Builds a glowing 3D world from a description. `hermes skills search dream-loop` | same post | hub skill, licence not read | yes | design assets | Routed as an option for a hero visual; nothing in our page set needs it today |
| 183 | Skill: pretext | Type that flows around a 3D orb. `hermes skills search pretext` | same post | hub skill, licence not read | yes | page build | Routed as an option for a hero; parked in practice until a page wants that treatment, because it is a strong effect that dates fast |

Two of the five are already in the library: **150 Anatomy** (wheresryan22/anatomy) and **57 Scrollcraft**, both of which are also Hermes skills under the same names. Their rows stand; this section records that they are reachable through the hub as well.

## N. Eleventh and twelfth links, 23 Dec 2026

**Eleventh:** https://www.instagram.com/reel/DhKjG9PtQbI/ (omnyalab, 2d). Not a tool list: a pipeline. A flat 2D floor plan goes to Claude, which turns it into 3D and flies a camera through it; Higgsfield turns the first and last frames into photographs; Kling turns those into video; it ends on one page where a buyer picks a floor and walks inside. The example is Burj Al Waha, Dubai Hills. The gate ("comment 3D") sells a community, not the tools, so nothing came from it.

**Twelfth:** https://www.instagram.com/reel/DhPLKKSOrbl/ (b2bfp, 19h). The caption names nothing: it offers "the repo with the UI, dashboard & agents" for a "System" comment, and the frame shows a personal dashboard ("Good morning Bennett", agent cards, metrics). I searched the open web for the repo and found no public match; the closest results are unrelated Instagram-comment-DM tools. No row, and nothing invented to fill the gap.

| # | Name | What it does | Source | Licence | Free | Lane | First use |
|---|---|---|---|---|---|---|---|
| 184 | Higgsfield | Cloud image and video generation, used in the reel to turn a rendered frame into something that reads as a photograph. | https://higgsfield.ai | commercial service | free tier, then paid credits; the price was not read from a pricing page tonight, so treat it as unverified | video, design assets | Routed with a hard caveat: it can make our own modelled geometry look photographic, but it must never be used to make a real venue look like something it is not. For River Hall that means a clearly labelled concept clip of our model, never a stand-in photo of Sakia's hall |
| 185 | Kling | Video generation model, used in the reel to turn two stills into a moving clip. | https://klingai.com | commercial service | free credits, then paid | video | Same caveat as 184. The honest use for the ticket demo is a short fly-through of the geometry we actually built, labelled as a render |
| 186 | Plan-to-walkthrough pipeline | The method, not a tool: 2D floor plan to 3D, a camera fly-through, two stills, a short video, and one page where the buyer picks a floor and walks inside. | https://www.instagram.com/reel/DhKjG9PtQbI/ | n/a | the tools inside it are not free at scale | real-estate demos, client pitch | Routed as the product shape: it is what the Zed West and River Hall builds already are, and the reel is the first time we have seen the whole sequence written down. The reusable half is the floor selector plus the fly-in, which we do not have yet |

## O. Thirteenth link, 23 Dec 2026

https://www.instagram.com/reel/DakwVRrp3tb/ (thesaar.ai, 23w). Names one product: the NYC Agent Pilot by 20sec.video. The post is a description of the offer, not a tool list, and there is no gate to work around.

| # | Name | What it does | Source | Licence | Free | Lane | First use |
|---|---|---|---|---|---|---|---|
| 187 | 20sec.video / NYC Agent Pilot | Turns a listing's own photos, floor plan or a phone video into a secure, trackable pre-walkthrough link tied to the property address. The prospect walks it before any in-person showing, so the agent only turns up for people who have already qualified themselves. | https://20sec.video (live; the site titles itself "20sec Apps", and I did not find a page of its own for the NYC Agent Pilot offer) | commercial product | no, it is a paid product | real-estate demos, client pitch | Routed: it names the half of tonight's builds we do not have. Zed West and River Hall both show a property well and tell us nothing about who looked. A per-prospect link with opens and room dwell is the difference between a demo and something an office can run its day on |

## P. Fourteenth link, 23 Dec 2026

https://www.instagram.com/reel/Df4gX2ntDHw/ (hamzaali.pro, 4w). The caption describes the skill in full but does not name the repo; the gate ("comment CLIENT") offers the skill and a setup guide. Found on the open web instead of commenting: https://github.com/alexyc9381/client-room-skill - MIT, 19 stars, pushed 27 Oct 2026, "Lock 12 Claudes in a room until they find you paying clients: 4 ways to hunt, a secret vote, your top 3 with proof and a first message."

| # | Name | What it does | Source | Licence | Free | Lane | First use |
|---|---|---|---|---|---|---|---|
| 188 | client-room-skill | A Claude Code skill that runs twelve agents on a lead hunt: eight scouts working the live web (new businesses, people asking for the service, bad Google reviews, old websites, freelance jobs), one teardown agent that throws out anything weak, closed or out of date, three judges that score who can pay, who fits and who needs it now, then a secret vote on the top three. Output is three businesses with the proof behind each and a first message, which the person sends themselves. Runs best on a paid Claude plan. | https://github.com/alexyc9381/client-room-skill | MIT | the skill is free; it needs a paid Claude plan to run well | client hunt | Routed, and it is the most directly useful thing in the last five links: our lead hunt already finds and scores, but it has no adversarial step. The teardown agent plus the secret vote is the filter our queue lacks, and the "you send it, it never contacts anyone" design is the same rule this lane runs on |
## Q. Imported for the BI and automation lanes, 23 Dec 2026

Imported to complete two working sets, because the new lanes need a chart layer and a workflow runner and the library had neither.

| # | Name | What it does | Source | Licence | Free | Lane | First use |
|---|---|---|---|---|---|---|---|
| 189 | Chart.js | The default chart layer: canvas charts, no build step, works from a single file on a static page. | https://github.com/chartjs/Chart.js | MIT | yes | BI and dashboards | Routed as the first choice for a dashboard chart: 67,902 stars, pushed the day of import |
| 190 | Apache ECharts | Denser, more interactive charts; heavier than Chart.js and worth it only when the data is big or the interaction matters. | https://github.com/apache/echarts | Apache-2.0 | yes | BI and dashboards | Routed as the second choice, named so nobody reaches for it by default |
| 191 | uPlot | Very fast time-series charts, tiny footprint, built for many points. | https://github.com/leeoniya/uPlot | MIT | yes | BI and dashboards | Routed for a time series with thousands of points, where Chart.js would stutter |
| 192 | Activepieces | Self-hostable workflow automation with a visual editor: triggers, branches, app connectors. | https://github.com/activepieces/activepieces | MIT core, with portions under a separate licence - read the LICENSE before self-hosting for a client | the core is free; hosting is ours or a server's | automation | Routed as the option when a workflow has to be edited by someone who will not read code. For our own loops a script plus a wake schedule is still the first choice, because it needs no server |

## R. Intake cycle, 23 Dec 2026: the panorama layer for the real estate lane

The lane moved today from rendered walkthroughs to a photographic panorama tour with a presentation layer. The library had no panorama viewer, which is the gap this cycle closes. Licences read from each repo's own licence field, stars and last push read the same minute.

| # | Name | What it does | Source | Licence | Free | Lane | First use |
|---|---|---|---|---|---|---|---|
| 193 | Pannellum | Lightweight panorama viewer: equirectangular and cube panoramas, hotspots, tour scenes, no build step, one script tag. MIT, 4,952 stars, pushed 20 Dec 2026. | https://github.com/mpetroff/pannellum | MIT | yes | real estate demos, page build | Routed as the first choice for the photographic tour: it is the smallest thing that turns the office's own 360 stills into a walkable tour with hotspots between rooms, and it needs no server |
| 194 | Marzipano | Google's panorama viewer: multi-resolution tiles, hotspots, and it stays smooth on a phone with large images. Apache-2.0, 2,256 stars, last pushed 8 Oct 2023 and **archived on GitHub** - stable, not maintained, so read it as fixed code and expect no fixes. | https://github.com/google/marzipano | Apache-2.0 | yes | real estate demos | Routed as the second choice, for the day a tour carries many rooms and the images are large enough that Pannellum stutters on a phone |

**Rejected this cycle, so we stop re-evaluating them:**
- **Matterport** - the standard for property tours, and a paid subscription with no free tier that fits a single office. Rejected on cost, not on quality.
- **Kuula** - paid tiers for the hosting that matters (custom domain, no branding). Rejected on cost.
- **Photo Sphere Viewer** - could not confirm the canonical repository's licence tonight (the first search returned a stale fork with no licence field), so it is skipped rather than added with a guessed licence. Revisit only if Pannellum and Marzipano both fail a real tour.

## S. Panorama round, 23 Dec 2026: the tour's own toolchain

One targeted round, scoped to the photographic tour the real estate lane moved to this morning. Licences, stars and last push read from each project's own field at 10:05.

| # | Name | What it does | Source | Licence | Free | Status on the tour |
|---|---|---|---|---|---|---|
| 195 | Photo Sphere Viewer | Panorama viewer with a plugin system (markers, virtual tour, video, compass, stereo). MIT, 2,428 stars, pushed 17 Dec 2026. The earlier licence check hit a stale fork; this is the canonical repo, confirmed tonight. | https://github.com/mistic100/Photo-Sphere-Viewer | MIT | yes | Candidate: the plugin set is the reason to prefer it over Pannellum when a tour needs compass, video or stereo |
| 196 | Squoosh CLI | Image compression from the command line (MozJPEG, WebP, AVIF) with a visual diff of the result. Apache-2.0, 26,323 stars, pushed 15 Dec 2026. | https://github.com/GoogleChromeLabs/squoosh | Apache-2.0 | yes | In use: the first tool to run on the office's 360 stills before they go on a page, because a 2.4 MB page is already at the edge on mobile data |
| 197 | sharp | Node image pipeline: resize, crop, convert, generate the tile pyramids a big panorama needs. Apache-2.0, 32,951 stars, pushed the day of import. | https://github.com/lovell/sharp | Apache-2.0 | yes | Candidate: the tile generator for a multi-room tour, where one equirectangular file would be too heavy |
| 198 | Pannellum plugins (hotspots, tour, video, compass) | Pannellum ships these as part of the same MIT project: hotspots, a multi-scene tour, video panoramas and a compass, all from the one script tag. | https://github.com/mpetroff/pannellum (row 193, same repo, plugins in `src/`) | MIT | yes | In use: hotspots and tour are what turn eight stills into a walk between rooms |

**Rejected in this round, with the reason:**
- **Krpano** - the professional panorama engine, and a paid licence per domain. Rejected on cost.
- **Hugin / enblend** - free (GPL) and genuinely good at exposure blending, seam repair and tripod removal, but they are desktop GUI tools with a heavy dependency chain and cannot run in our box. Rejected for now: the work they do is done at capture time by the phone app, and a GPL binary chain is not something to put in a client pipeline without a reason.
- **Phone 360 capture apps** - every maintained one I checked either has a paid tier for full resolution or is an account-bound service. Recorded as rejected rather than imported, because the honest advice to the office is to shoot with the phone's own panorama mode and send the files.

**In use on the tour build: 2** (196 Squoosh CLI for weight, 198 Pannellum's own hotspot and tour plugins). **Candidates: 2** (195, 197). **Rejected: 3.**
## T. Mined from five directories, 23 Dec 2026

The five directories he named, read at 10:06-10:07 today: cmds.si (18,283 skills, 13,533 MCPs), mcpcollection.com (1,691 servers), mcp-skills-hub (715 MCPs, 338 skills, 138 repos), agentscouthq.com (6,557 tool pages, 977 MCP servers) and agnt.gg's 100-server guide. Every row below was opened at its own source, and its licence, stars and last push were read from the repository's own field at 10:07 on 23 Dec. Free only: anything paid, unmaintained or card-bound is in the rejected list below rather than in the table.

| # | Name | What it does | Source | Licence | Free | Status |
|---|---|---|---|---|---|---|
| 199 | cold-email (marketingskills) | B2B cold email and follow-up sequences: subject lines, opening lines, body, CTA, and reply handling. MIT, 67,904 stars, pushed 22 Dec 2026. | https://github.com/coreyhaines31/marketingskills | MIT | yes | Routed for the client hunt: the next first touch is drafted from it, and its follow-up shapes replace the ones we invented |
| 200 | copy-editing (marketingskills, same repo) | The hostile critique pass as a checklist: cuts the tells, the hedging and the template rhythm out of a draft before it goes out. MIT, same repo, same push. | https://github.com/coreyhaines31/marketingskills | MIT | yes | Routed for copy review: run on any cold touch or clinic page copy, in place of my own eye alone |
| 201 | seo-audit (marketingskills, same repo) | On-page and technical audit of one page: title, meta, headings, internal links, structured data, indexability. MIT, same repo. | https://github.com/coreyhaines31/marketingskills | MIT | yes | Routed for page presentation: the clinic demo pages and /offer/ get one pass before the next send |
| 202 | landing-page-conversion-audit (autonnel) | Audits a landing, sales or checkout page for conversion leaks and returns a fix list ordered by expected revenue impact. Apache-2.0, 12 stars, pushed 1 Dec 2026. | https://github.com/autonnel/autonnel-skills | Apache-2.0 | yes | Candidate: the one row here that speaks to conversion rather than correctness; low star count, so read the skill before trusting its order |
| 203 | mcp-server-chart (AntV) | MCP server and skill set that renders 25+ chart types from a data table inside an analysis. MIT, 4,448 stars, pushed 27 Aug 2026. | https://github.com/antvis/mcp-server-chart | MIT | yes | Candidate: a chart layer for the BI lane; self-host it, because the hosted endpoint is the maker's service |
| 204 | kaggle-skill (shepsci) | One skill over the Kaggle API: competitions, datasets, notebooks, submissions, writeups. Public reads need no credential. MIT, 115 stars, pushed 29 Nov 2026. | https://github.com/shepsci/kaggle-skill | MIT | yes | Routed for competitions: the data and notebook side of a Kaggle-hosted competition, where the entry itself stays ours |
| 205 | marimo-notebook (marimo-team) | Writes a marimo notebook in the right file format: reproducible, no hidden state, runs as a plain Python file. Apache-2.0, 181 stars, pushed 13 Nov 2026. | https://github.com/marimo-team/skills | Apache-2.0 | yes | Candidate: for a competition entry that a judge has to re-run, where a bare script is a weakness |
| 206 | job-application-optimizer (OneWave-AI) | Tailors a resume to a posting, drafts the cover letter, prepares role-specific interview questions. MIT, 487 stars, pushed 4 Dec 2026. | https://github.com/OneWave-AI/claude-skills | MIT | yes | Routed for job applications: the tailoring step under his 17 Dec rule, with every fact still taken from his own record |
| 207 | resume-ats-optimizer (Paramchoudhary) | ATS compatibility check and keyword match against a posting. MIT, 3,706 stars, but last pushed 19 Jun 2026, so treat it as stable rather than current. | https://github.com/Paramchoudhary/ResumeSkills | MIT | yes | Candidate: the keyword-match half only, and its advice gets checked against the posting rather than trusted |
| 208 | Reactive Resume | Self-hostable resume builder with an MCP server and agent skills: one source record, many tailored outputs. MIT, 46,821 stars, pushed 19 Dec 2026. | https://github.com/reactive-resume/reactive-resume | MIT | yes | Candidate: one CV record emitting a version per role, instead of editing copies by hand |

**Rejected in this round, with the reason:**
- **Excel MCP** (sbroenne/mcp-server-excel, MIT, 998 stars, pushed 20 Dec) - rich Excel automation, but it drives desktop Excel through COM, Power Query, DAX and VBA, so it is Windows-only and cannot run where we work.
- **ApexCharts** (apexcharts/apexcharts.js, 15,208 stars) - a good chart library, but GitHub reports its licence as "Other" / NOASSERTION, not a clean open licence, so it does not go on a client page. Recorded under Licence cautions.
- **Anthropic's outreach skills** (compose-outreach, draft-outreach, review-proposals) - the skill text assumes Common Room, a paid signals product, for its data step, and the repository declares no licence at its top level. Not imported this round.
- **Humanizer skills and HideMyAI** - detection is free but the rewrite spends word credits or needs an account; row 200 does the same job with no account.
- **Property data MCPs from agentscouthq** (Dubai property index, Northern Cyprus, UK licensing check) - real services, wrong market, and paid.
- **mcpcollection.com and mcp-skills-hub** - read and searched, but their inventories duplicate cmds.si at smaller size, and the servers that fit our lanes (Fetch, Playwright, GitHub, Context7) are already rows. Nothing added from either.

**In use this round: 0** - nothing here has run on real work yet, and a row that has not run is a shelf. **Routed: 5** (199, 200, 201, 204, 206). **Candidates: 5** (202, 203, 205, 207, 208). **Rejected: 6.**

## U. Two more links, 23 Dec 2026: floor plan to 3D, and a persona panel

**First link**, https://www.instagram.com/p/DhI5yBlDRhd/ (omnyalab; the sixth slide is a video of the finished tower, so the method is in the caption, read signed out). It names Claude, Higgsfield, Kling, and a paid community called THE 3D FUTURE whose link is sent by DM. Rows 184 Higgsfield and 185 Kling already exist from the eleventh link, so they are not rowed twice; today's price check is below. The step the post assumes - turning a 2D plan into a 3D model - was the gap, and that is what this section adds.

| # | Name | What it does | Source | Licence | Free | Status |
|---|---|---|---|---|---|---|
| 209 | planTo3D | Turns a 2D floor plan into a 3D model with no LLM in the loop. MIT, 88 stars, pushed 4 Dec 2026. | https://github.com/23f2005639/planTo3D | MIT | yes | Candidate: the free route to the step the post sells, and it needs a real plan from the office before anything is promised |
| 210 | floorplan-to-3d (Yytsi) | Segments a plan with a ResNet-UNet trained on CubiCasa5K, then extrudes walls, doors and windows into a model you orbit in the browser. MIT, 49 stars, one push 13 May 2026. | https://github.com/Yytsi/floorplan-to-3d | MIT | yes | Candidate: the version that ends in a browser, which is closer to our page than a Blender file |
| 211 | FloorplanToBlender3d | Builds 3D rooms in Blender from floor plans, with Docker and a Swagger API. GPL-3.0, 650 stars, last push 9 Oct 2024. | https://github.com/grebtsew/FloorplanToBlender3d | GPL-3.0 | yes | Parked: needs Blender where we run (row 154 is parked for the same reason) and has not been pushed since 2024 |

**Price check on the paid services in the post, read from their own pricing pages on 23 Dec:**
- **Higgsfield** - a free plan exists with 0 credits a month and a limited model set; Starter $19/mo for 270 credits, Plus $59/mo ($30/mo billed annually) for 1,200, Ultra from $129/mo ($45 annual) for 3,000. There is no free route to a finished image.
- **Kling** - Basic is $0 with daily free credits but no commercial use and no 1080p on the free tier; Standard $8.80/mo after a $6.99 first month for 660 credits, Pro $32.56/mo for 3,000. Step 4 of the post is therefore paid for anything a client sees.
- **Claude** - the free tier is enough for step 1 as the post describes it; Pro is $20/mo, $17 on the annual rate.

**Does any of it beat what we have?** No, and it is not the same job. Our tour is photographic: real rooms, real light, Pannellum with hotspots (rows 193 and 198). The post's page is a model built from a plan, which is what you show for a unit that does not exist yet. The honest reading for the real estate lane: keep the panorama tour for built space, and reach for 209 or 210 only when the office has a plan and no building. The one idea worth taking for free is the post's last line - buyers pick a floor - which Pannellum already does with one scene per floor and a hotspot between them.

**Second link**, https://www.instagram.com/p/DgfPZ3jH8P7/ (bitbyybit, 3 Dec). It names ChatGPT and eight people - Alex Hormozi, Gary Vee, Seth Godin, Russell Brunson, Dan Kennedy, Grant Cardone, Jordan Belfort, Tony Robbins - as personas for one assistant. It names no repo, no MCP, no agent framework and no source we can open: the setup guide and prompts go by DM to anyone who comments, and we do not comment or message. **Imported: nothing**, because there is nothing in it that is not already a row. What is real is the pattern - one persona per framework inside a single assistant - and rows 24 ($100M Offers), 23 (StoryBrand) and 10 (Copywriting) already give us that from the books themselves rather than from a repackaging of them. The eight authors' own material is paid; none of it needs buying to use the pattern.

**In use: 0. Routed: 0. Candidates: 2** (209, 210). **Parked: 1** (211). **Rows from the second link: 0.**

## V. The eight personas from the second link, built from their own published material, 23 Dec 2026

The post (https://www.instagram.com/p/DgfPZ3jH8P7/, bitbyybit) names eight people and gates its prompts behind a DM. These rows are built from each person's own published framework instead, so each row is a method with steps rather than a name. Sources are the framework's public page, read today; nothing was bought, and the post was not commented on.

| # | Name | The framework, with its steps | Source | Where it applies for us | Verdict next to rows 10, 23, 24 |
|---|---|---|---|---|---|
| 212 | Hormozi: lead magnet | A lead magnet is a complete solution to one narrow problem, given free, that reveals the next problem the paid offer solves. Steps: pick one audience; name one narrow problem; solve it completely rather than sampling it; choose the solution type and the delivery form that make the effort feel near zero; name it after the outcome. | https://www.acquisition.com/training/leads3 | the5vs outreach: one free artefact a clinic can use in five minutes (a page-weight and booking-path check), sent before any price talk | Additive as a step, not as new thinking: row 24 is the offer, this is the free thing before it |
| 213 | Vaynerchuk: content model | One pillar piece, cut into many platform-native units, published at volume, each in the platform's own format, judged by that platform's own numbers. The documented model is a long-form pillar broken into dozens of micro pieces rather than one post cross-posted. | https://garyvaynerchuk.com/the-garyvee-content-strategy-how-to-grow-and-distribute-your-brands-social-media-content/ | LinkedIn lane: one weekly pillar (a tour or a teardown) cut into five native posts, instead of one post written and repeated | Additive: we have no volume or cutting rule for content at all |
| 214 | Godin: smallest viable audience | Define the smallest group you can serve better than anyone, write down exactly what they want, build only for them, and let the edges exclude people on purpose. It is a stepping stone, not a compromise. | https://seths.blog/2022/05/the-smallest-viable-audience/ | Client hunt and offers: name the one clinic type we serve best and drop the rest from the list, rather than widening it | Partly additive: row 23 positions the message, this decides who is not in the audience |
| 215 | Brunson: hook, story, offer | Three parts in order: a hook that stops the right person in one line, a story that raises the perceived value of what is being sold, then one clear next step. It is the message shape for a single asset, with the value ladder behind it deciding what comes after. | https://thefunnelroad.com/hook-story-offer/ (describing DotCom Secrets, secret 2) | Any single page or email: the /offer/ page and every cold first touch are checked hook, story, offer in that order | Additive: row 23 gives the story spine, this gives the order of the three parts |
| 216 | Kennedy: direct response | Write the letter as a face-to-face sale, choose the structure first, and lead with problem-agitate-solve; the headline is a headline for the whole letter, not for the product. One idea, one offer, one response. | https://www.marketingspeak.com/getting-into-the-a-pile-dan-kennedy/ | Cold email and reply kits: PAS as the default structure when the recipient has a problem they already feel | Partly additive: row 10 covers the writing; the structure-first and headline rule is the new part |
| 217 | Cardone: follow-up | Follow-up is a plan, not an accident: most salespeople never follow up, and most transactions land between the fifth and twelfth contact. Persist on a schedule, vary the reason for each touch, and stop only on a clear no. | https://cardoneuniversity.com/follow-up/ | Client hunt: a five-touch schedule per lead with a different reason each time, replacing the single send and wait | Additive: we have a reply clock but no multi-touch discipline |
| 218 | Belfort: straight line | Keep every conversation on a straight line from open to close, hold certainty in three areas (the product, you, the company), and accept that words are a small share of what is heard while tone carries most of it. | https://www.wolfonwealth.com/p/straight-line-sales-mastery | Voice only, if he ever takes a call himself | Mostly a repackaging for us: our lanes are written, and tone does not travel in an email |
| 219 | Robbins: six human needs | Six needs drive decisions: certainty, variety, significance, love and connection, growth, contribution. Use it to name which need an objection is protecting, then answer in that need's terms. | https://www.tonyrobbins.com/blog/why-you-are-the-way-you-are | Objection handling on a reply, as a lens, never as copy | Repackaging: rows 216 and 218 already give the objection mechanics, and this adds vocabulary rather than steps |

**Honest count.** Genuinely additive: 3 (213 Vaynerchuk, 215 Brunson, 217 Cardone). Partly additive, one new step each: 3 (212 Hormozi, 214 Godin, 216 Kennedy). Repackaging of what rows 10, 23 and 24 already hold: 2 (218 Belfort, 219 Robbins). Routed: 6 (212-217). Parked: 2 (218, 219) with the reasons in the table.

## W. The volume round, 23 Dec 2026: floor plans to 3D, then everything else

Two passes, as asked. Every row was checked against the project's own repository field (licence, stars, last push) on 23 Dec, and the three facts that decide usability are stated on the row: licence, whether it runs headless on Linux, and whether it needs a GPU we do not have. Where I did not test it, the row says so rather than implying it works.

### Pass 1 - the lane being built today

| # | Name | What it does | Source | Licence | Headless on Linux / GPU | Verdict |
|---|---|---|---|---|---|---|
| 220 | pascalorg/editor | Open-source 3D architecture editor for AECO and scan-to-BIM, browser-based and built to be driven by an agent. MIT, 26,772 stars, pushed 21 Dec 2026. | https://github.com/pascalorg/editor | MIT | self-hosted web app; no GPU for viewing or editing, GPU only if we ever render | ADDITIVE: an editor for plans and interiors, which we have never had; the tour tools only view |
| 221 | skills-for-architects | 69 agent skills for architects and designers, for Claude Code and compatible agents. MIT, 508 stars, pushed 21 Dec 2026. | https://github.com/AlpacaLabsLLC/skills-for-architects | MIT | prompt and script skills; no GPU | ADDITIVE: a whole skill set aimed at the office's own trade, and the only collection here written for architecture rather than for generic 3D |
| 222 | openhouse-3d | Turns real-estate listing photos into a 3D house model and a cinematic walkthrough. MIT, 150 stars, pushed 26 Sep 2026. | https://github.com/yunfanye/openhouse-3d | MIT | Python, headless; the reconstruction step wants a GPU, untested here | CANDIDATE: the closest thing found to the job the office actually sells, but small and unproven on a real listing |
| 223 | blueprint-js | Browser 3D floor-plan editor, the ES6 port of blueprint3d: draw walls, drop doors and furniture, walk the result. MIT, 590 stars, pushed 11 Nov 2026. | https://github.com/aalavandhaann/blueprint-js | MIT | static JS in a browser; no GPU | CANDIDATE: an editor a client could use on the page itself, with no build step |
| 224 | FloorplanTransformation | Raster floor plan to vector: walls, rooms and openings extracted from an image. MIT, 694 stars, last push 21 Jun 2022. | https://github.com/art-programmer/FloorplanTransformation | MIT | Python, CPU is enough; not tested | PARKED: research code, four years without a push, so it is a reference for the step rather than a tool to run |
| 225 | OpenStitching | Panorama stitching in Python: fast, robust image stitching for turning overlapping phone shots into one equirectangular image. Apache-2.0, 2,652 stars, pushed 21 Dec 2026. | https://github.com/OpenStitching/stitching | Apache-2.0 | Python, CPU, headless | ADDITIVE: the step before Pannellum that we have been skipping, and the reason a phone panorama has a visible seam |
| 226 | SuperSplat | PlayCanvas' 3D Gaussian Splat editor in the browser: clean, crop, combine and publish a splat scene. MIT, 10,877 stars, pushed 7 Dec 2026. | https://github.com/playcanvas/supersplat | MIT | browser, no local GPU for editing | PARKED: excellent at what it does, but it edits a splat we cannot capture without a GPU |
| 227 | gsplat | CUDA-accelerated rasterisation for 3D Gaussian splatting. Apache-2.0, 6,117 stars, pushed 3 Dec 2026. | https://github.com/nerfstudio-project/gsplat | Apache-2.0 | needs an NVIDIA GPU with CUDA | PARKED: we have no GPU |
| 228 | Brush | 3D reconstruction that runs in the browser on WebGPU. Apache-2.0, 5,595 stars, pushed 23 Dec 2026. | https://github.com/ArthurBrussee/brush | Apache-2.0 | browser, uses the visitor's GPU rather than ours | CANDIDATE: the one reconstruction route that needs no GPU of our own, if it holds up on phone footage |
| 229 | Upscayl | Free open-source AI upscaler for Linux, macOS and Windows, with a CLI path. AGPL-3.0, 54,760 stars, pushed 23 Dec 2026. | https://github.com/upscayl/upscayl | AGPL-3.0 | CLI is headless; the AI models want a GPU, CPU works but slowly | PARKED: AGPL in a client pipeline and a GPU for anything fast |
| 230 | avir | High-quality HDR image resizing and scaling in C++, no AI model and no GPU. MIT, 504 stars, pushed 22 Aug 2026. | https://github.com/avaneev/avir | MIT | headless, CPU only | CANDIDATE: the resize step for tile pyramids when sharp is not already doing it, and the honest non-AI answer to upscaling |
| 231 | threejs-sims-house-builder | Browser 3D house builder: multi-floor homes drawn and walked in Three.js. MIT, 165 stars, pushed 21 Dec 2026. | https://github.com/ch-bas/threejs-sims-house-builder | MIT | static JS; no GPU beyond the browser's | CANDIDATE: a working pattern for "pick a floor and walk in" without a game engine |

### Pass 2 - what makes the running lanes better

| # | Name | What it does | Source | Licence | Headless on Linux / GPU | Verdict |
|---|---|---|---|---|---|---|
| 232 | mcp-accessibility-scanner | MCP server that runs an accessibility audit of a page and returns the violations, so the gate we run by script becomes a tool the agent can call mid-build. MIT, 59 stars, pushed 22 Dec 2026. | https://github.com/JustasMonkev/mcp-accessibility-scanner | MIT | Node, headless via Playwright; no GPU | ADDITIVE: the axe gate is currently a separate script; this puts it inside the build loop |
| 233 | Pandera | Statistical schema validation for dataframes: declare the columns, types and ranges, fail the build when the data does not match. MIT, 4,574 stars, pushed 19 Dec 2026. | https://github.com/unionai-oss/pandera | MIT | Python, CPU, headless | ADDITIVE: the check between a messy export and a chart, which is the failure the BI lane keeps having |
| 234 | seo (iannuttall) | Agent-native SEO over real Search Console and Google Analytics data. Apache-2.0, 695 stars, pushed 23 Dec 2026. | https://github.com/iannuttall/seo | Apache-2.0 | Node, headless; needs his Search Console access | CANDIDATE: useful only once a site of ours is in Search Console, and that needs his account |
| 235 | CrawlSEO | Self-hosted SEO and AI-visibility monitoring: crawl, index status, and how the site reads to assistants. MIT, 752 stars, pushed 23 Dec 2026. | https://github.com/crawlseo/crawlseo | MIT | self-hosted, headless | CANDIDATE: the AI-visibility half is new to us; the crawl half duplicates what seo-audit (row 201) does |
| 236 | ProdigyQA | Python test framework and pytest plugin for browser tests on Playwright or Selenium. Apache-2.0, 39 stars, pushed 22 Dec 2026. | https://github.com/pyqa/prodigyqa | Apache-2.0 | Python, headless browsers | CANDIDATE: a QA loop for the demo pages, once we have more than a handful of pages to check |
| 237 | Cleanlab | Data-centric AI library for finding label and data errors in a dataset. Apache-2.0, 11,798 stars, pushed 13 Jan 2026. | https://github.com/cleanlab/cleanlab | Apache-2.0 | Python, CPU; some modules want sklearn | CANDIDATE: for competition data, not for a clinic's contact list, and the last push is January |

**Honest count for this round.** 18 rows added. Genuinely additive: 5 (220, 221, 225, 232, 233). Candidates that need a real test before anyone promises them: 9 (222, 223, 228, 230, 231, 234, 235, 236, 237). Parked with the reason on the row: 4 (224, 226, 227, 229). Rows in real use from this round: 0, because nothing here has run yet - the count that matters is tomorrow's, not today's.

## X. 360 virtual tours for real estate, 24 Dec 2026: methods, not a reading list

He asked for tutorials, guides, repos and sources on how a 360 tour is actually made. This category holds the method in each one, in the order a tour is built, so a lane does not have to rediscover it. Every link was opened on 24 Dec; where a repo has no licence that is said on the row rather than smoothed over.

**The four things that decide whether a tour works**, and they hold for every item below:
1. **The input is one equirectangular image at 2:1** - width exactly twice the height, the whole sphere flattened. Every viewer here takes that file and nothing else.
2. **The viewer is not optional.** Showing the same image flat is what makes glazing bow into an arch and walls lean: a flat render of a 360 image is a distorted picture, not a room. The image is only correct when it is wrapped on a sphere and seen through a camera at the centre.
3. **Three.js is the full-control option** - camera, projection, hotspots and animation written by us. It is what our own tour page uses.
4. **Pannellum is the drop-in option** - about 21 kB gzipped, one file, one script tag, no build step: the right answer for a client who wants a simple tour on a page. **Marzipano is the one to reach for when the tour spans several rooms with hotspots between them**, because it tiles the image and stays smooth on a phone with large panoramas.

**Free tier: all of these are free and open source. Nothing here is paid, and no item needs an account or a card.**

| # | Name | The method in it, and what to take | Source | Licence | Where it applies |
|---|---|---|---|---|---|
| 238 | three.js equirectangular panorama example | The shortest working sphere: a 2:1 texture mapped to the inside of a sphere with the camera at its centre, mouse or touch to look around. Take the geometry and the texture mapping, then write the camera path and hotspots yourself. | https://threejs.org/examples/webgl_panorama_equirectangular.html | MIT (three.js) | The tour page when we want control over movement, hotspots and UI |
| 239 | Pannellum "Simple tutorial" | The five-minute path: one `<script>`, one `<div>`, one config object with `panorama` and `type: equirectangular`. Take the config shape and the hotspot syntax; it is the fastest way to get a client's first tour on a page. | https://pannellum.org/documentation/overview/tutorial/ | MIT (Pannellum, row 193) | A single-room tour for a client who wants something simple |
| 240 | simple-marzipano-viewer (mvtango) | A single-file HTML app derived from Marzipano's own demo: read it to see how a Marzipano scene, hotspots and the tile source are wired together. It carries **no licence** and its last push was June 2018, so read it as an example and do not ship it. | https://github.com/mvtango/simple-marzipano-viewer | none stated | Reference only, for wiring Marzipano (row 194) |
| 241 | egjs-view360 (Naver) | A 360 viewing library with framework wrappers: equirectangular, cubemap and tiled projections, plus a projector API for adding markers. Take it when the tour has to live inside an existing React or Vue app rather than a plain page. MIT, 559 stars, last push Jan 2024. | https://github.com/naver/egjs-view360 | MIT | A tour embedded in an app, not a standalone page |
| 242 | BlenderNation: how to create a 360 panoramic image in Blender (16 Mar 2024) | The production method: render with Blender's panoramic camera set to equirectangular, keep the output at exactly 2:1, and set the camera at eye height in the middle of the room so the horizon lands where a standing person sees it. | https://www.blendernation.com/2024/03/16/how-to-create-a-360-panoramic-image-in-blender/ | article, method only | Producing the image when there is no phone on site |
| 243 | Video: "Create 360 Panoramic Images and Videos in BLENDER" (Brandon 3D) | The same production method shown end to end, including rendering a still and a video panorama from one camera setup. Watch it once, then work from the written method above. | https://www.youtube.com/watch?v=1qkldqKMvuM | video, method only | Producing panoramas from a model |
| 244 | Video: "Professional Blender Arch-vis Tutorial - Moody Room" (iMeshh) | Not a 360 tutorial: it is the lighting and materials pass that makes a rendered interior read as a photograph instead of a render, which is the difference between a tour a buyer trusts and one that looks synthetic. Use it on the scene before the panorama is rendered. | https://www.youtube.com/watch?v=VvQW5we8GkA | video, method only | The look of a rendered tour |

**How the pieces fit, in build order:** produce or shoot the equirectangular image (242, 243, or the phone's own panorama mode), finish its look if it is rendered (244), stitch if it came from several phone shots (225 OpenStitching), cut the weight (196 Squoosh, 197 sharp), then view it - 239 Pannellum for one room, 194 Marzipano with 198 its plugins for several, 238 three.js when we need control, 241 egjs-view360 when it lives inside an app.

**In use: 0. Routed: 6** (238, 239, 241, 242, 243, 244). **Parked: 1** (240, no licence). Rows 193 Pannellum and 194 Marzipano already exist and are referenced here rather than rowed twice.

| 245 | Photo Sphere Viewer tour plugin | The reason PSV is the strongest of the three: `@photo-sphere-viewer/virtual-tour-plugin` gives hotspots between scenes, a multi-scene tour with transitions, and GPS-referenced positions, on top of markers, video and stereo. Same MIT repo as row 195, 2,428 stars, pushed 17 Dec 2026. | https://github.com/mistic100/photo-sphere-viewer | MIT | The tour when a client needs transitions between rooms and hotspots that feel designed rather than bolted on |
| 246 | Marzipano documentation | The API reference that the 2018 wiring example only hinted at: how a viewer, a scene, a source and a geometry are assembled, and what each hotspot type does. Alive and unchanged, which is what an archived library looks like. | https://www.marzipano.net/docs.html | Apache-2.0 (row 194) | Reading before touching Marzipano: it is the only place the scene and source model is written down |
| 247 | Pannellum multires utilities | The script that turns one large equirectangular image into the multi-resolution cube tiles Pannellum streams, so a 60 MP panorama does not arrive as one 20 MB download. Ships inside the Pannellum repo under `utils/multires`. | https://github.com/mpetroff/pannellum/tree/master/utils/multires | MIT | The step between row 197 (sharp tiles) and row 193 (Pannellum) when a panorama is too big to load whole |
| 248 | andarama | A self-hosted 360 tour platform in the Matterport shape: scenes, hotspots, a viewer and an admin, in one app. EUPL-1.2 (copyleft), 1 star, pushed 9 Dec 2026 - alive but almost untested by anyone. | https://github.com/joseluissaorin/andarama | EUPL-1.2 | Candidate: the only EUPL self-hosted platform here, worth a read if a client wants to own the whole tour system |
| 249 | Spacery | Hosted 3D capture and tour service: upload a splat, a LiDAR or E57 scan, a 360 photo or a mesh and it returns a hosted space with a guided tour, with an MCP agent for uploading. **Free to try, hosting from 5 USD a month**, and the viewer source it links (lukehollis/sphr) states no licence. | https://spacery.dev/ | service; linked viewer unlicensed | Parked: paid hosting, and the free part is a trial rather than a route |
| 250 | Tourbine | Self-hosted open-source 360 web tour software: scenes, hotspots and a viewer you run yourself. GPL-3.0, 2 stars, pushed 7 Dec 2026 - alive, tiny, and copyleft. | https://github.com/efenow/tourbine | GPL-3.0 | Candidate: the same job as andarama with a different licence; GPL means do not ship it inside a client product without publishing the source |
| 251 | StreetVisit: Marzipano vs Pannellum vs Photo Sphere Viewer | A written comparison of the three viewers on the things that decide a project: features, weight, learning curve, mobile behaviour. Read it as orientation before choosing, never as the measurement - the numbers are theirs, not ours. | https://streetvisit.com/learn/free-and-open-source-tour-viewers-marzipano-pannellum-photo-sphere-vie/ | article | Orientation when a lane has to justify the viewer it picked |
| 252 | Portalzine: open-source virtual tour and 360 libraries in JavaScript, 2026 edition | The wider map: every maintained JS 360 library in one place with its projection types and plugin story, updated for 2026. Use it to check we are not missing a library, then open the library itself. | https://portalzine.de/open-source-virtual-tour-360-panorama-libraries-in-javascript-2026/ | article | Orientation once a year, and whenever a tour needs something the three we use cannot do |
| 253 | BlenderNation: realistic interior archviz, full course (11 Dec 2022) | A complete interior project end to end - modelling, materials, lighting, camera and render - which is the scene a 360 panorama is rendered from. The 360 part is row 242; this is everything that happens before it. | https://www.blendernation.com/2022/12/11/how-to-create-this-realistic-interior-archviz-project-in-blender-full-course/ | article, method only | Building the room itself when a tour is rendered rather than shot |
| 254 | iMeshh: Blender ArchViz Masterclass | Building a complete interior scene from scratch, in the order a studio does it: shell, openings, furniture, then the light. The written companion to row 244's video. | https://imeshh.com/blog/blender-masterclass | article, method only | The same job as 253 from a studio that sells archviz assets; use one of the two, not both |

**Second batch, alive-or-dead, checked 24 Dec:** all eleven links answered 200. Two facts changed what the rows say: **google/marzipano is archived on GitHub** (so row 194 now says archived rather than merely unmaintained), and **Spacery is a paid service** - free to try, hosting from 5 USD a month - so it is parked with its price rather than rowed as free.

**How this changes the build order:** for a tour with transitions between rooms, 245 (PSV's tour plugin) now sits beside 194 Marzipano and 198 Pannellum's plugins; 247 is the missing step when one panorama is too big to load whole; 246 is the only written account of Marzipano's scene model, which matters more now that the repo is archived.

## Y. The big import, 24 Dec 2026: tools, skills, agents, MCP servers, LLMs and IDEs

Six categories in one pass, from five sources read today: tomrochette.com's agentic coding landscape (updated 23 Dec 2026), devmastery.org's directory of 53 entries (dated 10 Dec 2026), Firecrawl's ten MCP servers (14 Dec 2026), dev.to's 221-tool guide and VS Code's own definition of a tool in an agent loop. Everything named in those sources is either rowed here, already a row, or listed at the end with the reason it is not rowed. Nothing is installed and nothing is signed up for.

Licence, stars, last push and archived status below were read from each project's own repository on 24 Dec, until GitHub's unauthenticated limit cut the checks off - everything after that point says so rather than guessing.

### Y1. Tools

| # | Name | What it is | Licence / free / key | Checked |
|---|---|---|---|---|
| 255 | Anthropic plugin set (11 plugins) | Plugins for Claude Code: code-review, code-simplifier, claude-md-management, feature-dev, security-guidance, typescript-lsp, commit-commands, ralph-loop, hookify, plugin-dev, and frontend-design (already row 1). Each is a bundle of agents, commands, hooks and sometimes an MCP server, installed with one command. | open source per the directory; the anthropics/claude-code repository states no licence file, so read it before shipping anything built on it. Free to install; needs Claude Code | 24 Dec |
| 256 | find-skills (skills CLI) | The CLI behind skills.sh plus a skill that searches the registry: it finds and installs a skill by describing the job. MIT, 44,837 stars, pushed 23 Dec 2026. | MIT, free, no key | 24 Dec |
| 257 | agent-browser | A browser-automation CLI with a skill that teaches an agent to drive it: navigate, fill, click, screenshot, extract. Apache-2.0, 56,749 stars, pushed 23 Dec 2026. | Apache-2.0, free, no key | 24 Dec |

### Y2. Skills

| # | Name | What it is | Licence / free / key | Checked |
|---|---|---|---|---|
| 258 | Anthropic skills | Anthropic's public skill set: Word, PDF, PowerPoint, Excel and the skill-creator that writes and tests other skills. | repository states no licence at its top level; each skill folder carries its own, and our licence cautions already note the Apache-2.0 folders. Free | 24 Dec |
| 259 | Supabase Postgres best practices | Supabase's skills for schema design, indexes and query patterns. | not verified - GitHub's unauthenticated limit cut the checks off before this one | Parked until the licence is read |

### Y3. Agents ready to run

| # | Name | What it is | Licence / free / key | Checked |
|---|---|---|---|---|
| 260 | Claude Code | Anthropic's coding agent for terminal, IDEs, desktop and web: reads and edits code, runs commands, extended by MCP servers, skills, hooks and plugins. | the anthropics/claude-code repository states no licence file; the CLI is free to install, and heavy use needs a paid plan or an API key | 24 Dec, live |
| 261 | Codex | OpenAI's coding agent: an open-source CLI plus an IDE extension, a desktop app and cloud tasks, sandboxed by default, reads AGENTS.md. Apache-2.0, 139,795 stars, pushed 23 Dec 2026. | Apache-2.0, free CLI, needs an OpenAI account or key for the model | 24 Dec, live |
| 262 | Gemini CLI | Google's terminal agent: reads GEMINI.md, connects MCP servers, installs extensions from a gallery. Apache-2.0, 110,207 stars, pushed 22 Dec 2026. | Apache-2.0, free with a Google account and its free tier | 24 Dec, live |
| 263 | opencode | Terminal and desktop coding agent where you pick and switch the model yourself. The repo moved to anomalyco/opencode: MIT, 235,665 stars, pushed 23 Dec 2026. | MIT, free, bring your own model key | 24 Dec, live |
| 264 | Aider | A long-running pair programmer in the terminal that commits each change to git: small reviewable edits with a clean history. Apache-2.0, 50,578 stars, but last pushed 22 May 2026. | Apache-2.0, free, bring your own key | 24 Dec, live but quiet since May |
| 265 | goose | A general local agent, desktop app or CLI, wired to MCP servers rather than only to code. The repo moved to aaif-goose/goose: Apache-2.0, 58,134 stars, pushed 23 Dec 2026. | Apache-2.0, free, bring your own key | 24 Dec, live |
| 266 | GitHub Copilot | GitHub's assistant across editors, with an agent mode, a CLI and a coding agent that opens pull requests. | paid; a limited free tier exists for individual accounts | Parked: paid beyond the free tier |
| 267 | Cursor | An AI editor built on VS Code with agent mode and background agents. | paid beyond a trial | Parked: paid |
| 268 | Amp | A terminal and editor agent that can hand parts of a task to subagents. | paid service | Parked: paid |

### Y4. MCP servers

The ten below are new to the library. The ones already rowed - GitHub (77), Playwright (78), Chrome DevTools (79), Context7 (80), the reference servers (81), Supabase (82), Cloudflare (88), Notion (89), Stripe (90), Figma (91), Firecrawl (85), Exa (86) - are not rowed twice. Remotion skills were also checked again today and are already row 8, so they are not rowed twice either.

| # | Name | What it is | Licence / free / key | Checked |
|---|---|---|---|---|
| 269 | Sentry MCP | Your Sentry issues, stack traces, events and releases inside the agent session. | free with a Sentry account; the repository path in the directory now redirects, so read the vendor's own docs | 24 Dec |
| 270 | Linear MCP | Issues, projects and comments for Linear, hosted by Linear with OAuth. | free with a Linear account | 24 Dec. Covered: the connected Linear integration in the tools CLI already does this, so the MCP adds nothing we lack. |
| 271 | Atlassian Remote MCP | Jira and Confluence search and read, hosted by Atlassian with OAuth and admin allow-lists. | free tier per Atlassian's own plan limits | 24 Dec. The registry (row 294) lists the official one as com.atlassian/atlassian-mcp-server, Atlassian Rovo, v2.0.0, active, 24 Dec. |
| 272 | Slack MCP Server | Search messages and read channels and threads. | free with a Slack workspace; a Slack token is one of the highest-blast-radius credentials we could grant | 24 Dec. Covered: a direct Slack integration exists in the tools CLI, not yet connected; the MCP adds nothing over it. |
| 273 | Vercel MCP | Docs search, projects, deployments and analytics for Vercel, hosted with OAuth. | free with a Vercel account | 24 Dec |
| 274 | AWS MCP Servers | AWS Labs' collection of servers across AWS services: documentation, cost, and service-specific tools. Apache-2.0, 10,061 stars, pushed 23 Dec 2026. | Apache-2.0, free, needs AWS credentials | 24 Dec, live |
| 275 | Microsoft Learn MCP | Searches Microsoft's own documentation and code samples. MIT, 3,951 stars, pushed 23 Dec 2026. | MIT, free, no key | 24 Dec, live |
| 276 | PostHog MCP | Product analytics, feature flags and errors from PostHog. | free tier with a PostHog account | 24 Dec. The registry shows the official server as com.posthog/mcp (1.0.0, active) and io.github.PostHog/mcp marked deprecated, so name the former. |
| 277 | shadcn/ui MCP | Browses, searches and installs shadcn/ui components and their source. MIT (shadcn-ui/ui, 131,416 stars, pushed 23 Dec 2026). | MIT, free, no key | 24 Dec, live |
| 278 | Serena | Semantic code tools on top of language servers: find symbols and edit by meaning rather than by text. NOASSERTION on GitHub (32,477 stars, pushed 23 Dec 2026), so its licence is custom and must be read before use. | custom licence, free to install | 24 Dec, live |

### Y5. LLMs

Every line below was read from its publisher's own page on 24 Dec 2026. The question that decides each row is his: can someone in Egypt use the free tier without a card. Gemini is the benchmark, because it already runs our voice demos on a free key.

| # | Name | What it is and what we would use it for | Free tier, Egypt, card | Context | Checked |
|---|---|---|---|---|---|
| 283 | Claude (Anthropic) | The frontier family behind Claude Code (row 260). Use it for the work where a plan has to hold up: long documents, careful writing, agentic coding. | No free API tier: the API is prepaid credits or a paid plan, and the rate-limit page lists tiers by prepaid spend. Egypt is on Anthropic's supported-countries list. The free plan is the web app, which is not an API. | up to 1M, varies by model | Parked: the API needs a card |
| 284 | GPT (OpenAI) | The other frontier family. Use it as a second opinion, not a default, because nothing here is free. | No free API tier: priced per 1M tokens, paid. Egypt is on OpenAI's supported-countries list. | 1.05M | Parked: needs a card |
| 285 | Gemini (Google) | Google's family, and our free workhorse: the voice demos already run on a free key, and it reads long documents and images at 1M context. | Genuinely free tier, no card, with per-model requests-per-minute and requests-per-day limits. Egypt is on the Gemini API's available-regions list. | 1M | Free and routed: the benchmark |
| 286 | Llama (Meta) | Open-weight family. Use it when there is no key at all or the data cannot leave the machine. | The weights are free under the Llama Community License (GitHub reports the licence as Other). No account, no card, nothing to be blocked from: you download the weights, and hosting is the only cost. | 128K on 3.1 and 3.2 | Free and routed |
| 287 | Qwen (Alibaba) | Alibaba's family, strong at code and multilingual work including Arabic. | Not verified: Alibaba Model Studio's free-quota page would not render for me today, and the account is an Alibaba Cloud one. | not verified | Parked: free quota unverified, so not called free |
| 288 | DeepSeek | Chinese lab's family, cheap and strong at reasoning and code. | Paid API, priced per 1M tokens. The chat app is free but is not an API. A card tops up the account. | not verified | Parked: needs a card |
| 289 | Mistral | French lab's family, with a European data story. | The free plan covers the Vibe chat and coding product, not the API; the API is priced per 1M tokens. | not verified | Parked: the API needs a card |
| 290 | OpenRouter | One key and one endpoint in front of hundreds of models, including free ones. Use it when we need a model we hold no key for. | Free models exist at $0 per 1M tokens with an account, limited to 50 requests a day, rising to 1,000 a day once $10 of credit is bought. No card is needed for the free allowance. Payment for credit is card, AliPay or crypto. No country restriction was stated on the page I read. | the model's own | Free and routed |
| 291 | LiteLLM | A self-hosted proxy that puts one OpenAI-shaped endpoint in front of every provider, with a budget and a key per project. Use it to keep spend visible across lanes. | The repository reports its licence as Other: the core is free to self-host and some features sit under a commercial licence, which the repo states. No card, no account. | pass-through | Free and routed |
| 292 | Portkey | The other gateway: routing, retries and guardrails in front of any provider. | The open-source gateway is MIT and free to self-host. The hosted pricing page would not load on two attempts, so the free cloud tier's size is unverified. | pass-through | Free and routed, gateway only |

### Y6. IDEs

| # | Name | What it is | Licence / free / key | Checked |
|---|---|---|---|---|
| 279 | VS Code | Microsoft's editor, and the surface most of the agents above plug into; its own docs are where the definition of a tool in an agent loop comes from. | free to use; the Microsoft build is not open source, and the code-oss core is MIT - I did not re-read the repository today | 24 Dec |
| 280 | Zed | A fast editor with a built-in agent panel that can host external agents. NOASSERTION on GitHub (97,497 stars, pushed 23 Dec 2026): its licence is a mix, so read it before embedding it. | free to use, custom licence | 24 Dec, live |
| 281 | Windsurf | An agent-first editor. | paid beyond a trial | Parked: paid |
| 282 | JetBrains AI | JetBrains' assistant inside its IDEs. | paid | Parked: paid |

### Y7. Catalogs and registries (the seven entries the first parse missed)

These are the entries the directory's markup hid from the first pass. All seven are free to browse, and none of them is installed by being rowed.

| # | Name | What it is | Licence / free / key | Checked |
|---|---|---|---|---|
| 293 | Matt Pocock's skills | A well-regarded engineering skill set: grill-me (interviews you about a plan until it holds), tdd, triage, diagnosing-bugs. Installed with `npx skills add mattpocock/skills`. Its grill-me is the same idea as row 54. | free, no key | 24 Dec |
| 294 | MCP Registry | The official registry of public MCP servers, run by the MCP project: look a server up and see who really publishes it. registry.modelcontextprotocol.io | free, no key | 24 Dec |
| 295 | Claude Marketplace | The web catalog of Anthropic's official plugin marketplace, with install counts and verified marks, to browse before `/plugin` installs anything. | free, needs a Claude account to install | 24 Dec |
| 296 | skills.sh | Vercel's leaderboard and search across agent skills, with all-time and trending install counts. The CLI behind it is row 256. | free, no key | 24 Dec |
| 297 | Agent Skills (agentskills.io) | The open standard behind SKILL.md, now at the Agentic AI Foundation, with the spec and the list of agents that support it. The reason our own skill files travel. | free, no key | 24 Dec |
| 298 | Claude community marketplace | Anthropic's second marketplace: third-party plugins their authors submitted, not added by default. Same review as any third-party code. | free; the code is third-party and unreviewed | 24 Dec |
| 299 | Gemini CLI extensions | The gallery of Gemini CLI extensions, which bundle MCP servers, commands, hooks and skills, the plugin equivalent for Gemini CLI (row 262). | free, no key | 24 Dec |

### Named in the sources and not rowed, with the reason
- **The seven directory entries that did not parse at first** are now rowed as section Y7 (293-299).
- **Model families** are rowed in Y5, with the two I could not verify marked as unverified rather than guessed.
- **Repositories whose paths moved** since the directory was written - getsentry/sentry-mcp and supabase-community/supabase-mcp both redirect now. The row says so; the vendor's own docs are the source of truth.
- **Anything paid-only** is parked above with its reason rather than left out: Copilot, Cursor, Amp, Windsurf, JetBrains AI.

**Counts for this import: 45 rows (255-299). Free and rowed: 34. Parked with a reason: 11** (Supabase Postgres skills, licence not read; Copilot, Cursor, Amp, Windsurf and JetBrains AI, all paid; Claude, GPT, DeepSeek and Mistral APIs, card required; Qwen, free quota unverified). **Archived: none** - every repository checked today was live; the only archived thing in this part of the library is Marzipano, from the previous batch.

### Y8. Adoption, 24 Dec 2026: which of the 34 free rows we can actually use

He said "you do them", so every free and routed row was sorted into one of three and marked here. Strict: A means used in real work today, not usable in principle.

**A, used today (4):** 285 Gemini (runs the negm voice page on a free key), 294 MCP Registry (checked the publisher of four servers we had rowed and corrected rows 271 and 276), 296 skills.sh (install counts settled which grill skill to use: mattpocock/skills at 37.9M installs, grill-me at 1.8M), 297 Agent Skills spec (checked our own skill files against the required frontmatter: six sampled, six conform).
**B, needs his machine or an install (28):** 255, 256, 257, 258, 260, 261, 262, 263, 264, 265, 269, 271, 273, 274, 275, 276, 277, 278, 279, 280, 286, 290, 291, 292, 293, 295, 298, 299. Every MCP server sits here because an MCP server needs a client to connect to, and no lane runs one.
**C, already covered (2):** 270 Linear MCP and 272 Slack MCP, both covered by direct integrations in the tools CLI.

Correction to an assumption worth keeping: Vercel and Atlassian are NOT covered by direct integrations here. Only Slack and Linear are, and Slack is not even connected yet.

## Licence cautions

- `product-manager-skills/` is CC BY-NC-SA 4.0: **non-commercial**. Learning only, never inside a paid client deliverable.
- `voicestudio/` and `postiz/` are **AGPL-3.0**, and so is `firecrawl/`: run them for himself, do not ship them inside a client product without publishing source.
- `color-expert/`, `unslop/`, `autogen/` are CC BY 4.0: attribution required.
- `apexcharts.js` reports **Other / NOASSERTION** on GitHub, not a clean open licence: read it before it goes anywhere near a client page.
- No licence file at all: excalidraw-diagram, remotion-skills, advertising-skills, twitter-algorithm-optimizer, content-research-writer, competitive-ads-extractor, tailored-resume-generator, vercel-agent-skills, grill-me, free-for-dev, autogpt, dify, plus mastra, n8n, vercel-ai, filesystem-mcp. No licence means no permission granted; ask before shipping inside paid work.
- Anthropic's skills each carry their own Apache-2.0 LICENSE.txt inside the folder.

## Folder contents

- `frontend-design/` - 4 files - prompt-only
- `canvas-design/` - 84 files - skill folder
- `algorithmic-art/` - 5 files - skill folder
- `theme-factory/` - 14 files - skill folder
- `nothing-design/` - 5 files - skill folder
- `color-expert/` - 204 files - skill folder
- `excalidraw-diagram/` - 9 files - skill folder
- `remotion-skills/` - 256 files - collection
- `humanizer/` - 9 files - skill folder
- `copywriting/` - 6 files - skill folder
- `marketing-psychology/` - 4 files - prompt-only
- `twitter-algorithm-optimizer/` - 3 files - prompt-only
- `tweetclaw/` - 6 files - tool + skill
- `content-research-writer/` - 3 files - prompt-only
- `advertising-skills/` - 16 files - collection
- `doc-coauthoring/` - 3 files - prompt-only
- `marketing-skills/` - 480 files - collection
- `seo-audit/` - 12 files - skill folder
- `page-cro/` - 7 files - skill folder
- `claude-seo/` - 175 files - collection
- `competitive-ads-extractor/` - 3 files - prompt-only
- `wondelai-skills/` - 501 files - collection
- `storybrand-messaging/` - 8 files - skill folder
- `hundred-million-offers/` - 12 files - skill folder
- `last30days/` - 192 files - tool + skill
- `deep-research/` - 4 files - skill folder
- `notebooklm/` - 20 files - tool + skill
- `daydream/` - 6 files - skill folder
- `autoresearch/` - 10 files - skill folder
- `vexor/` - 3 files - tool + skill
- `skill-seekers/` - 2 files - tool + skill
- `mom-test/` - 8 files - skill folder
- `pm-skills/` - 363 files - collection
- `jobs-to-be-done/` - 7 files - skill folder
- `product-manager-skills/` - 313 files - collection
- `skill-creator/` - 19 files - skill folder
- `brand-guidelines/` - 4 files - prompt-only
- `internal-comms/` - 7 files - skill folder
- `tailored-resume-generator/` - 3 files - prompt-only
- `document-skills/` - 185 files - collection
- `superpowers/` - 82 files - collection
- `repomix-explorer/` - 2 files - tool + skill
- `antfu-skills/` - 161 files - collection
- `dev-browser/` - 2 files - tool + skill
- `webapp-testing/` - 7 files - skill folder
- `mcp-builder/` - 12 files - skill folder
- `web-artifacts-builder/` - 6 files - skill folder
- `vercel-agent-skills/` - 303 files - collection
- `unslop/` - 13 files - skill folder
- `ui-ux-pro-max/` - 90 files - skill folder
- `diagram-design/` - 343 files - skill folder
- `hallmark/` - 138 files - skill folder
- `ppt-master/` - 501 files - skill folder
- `grill-me/` - 2 files - skill folder
- `caveman/` - 3 files - skill folder
- `hyperframes/` - 88 files - skill folder
- `scrollcraft/` - 29 files - skill folder
- `ponytail/` - 2 files - skill folder
- `open-seo/` - 1 files - app/tool
- `t3-code/` - 1 files - app/tool
- `autoclip/` - 1 files - app/tool
- `voicestudio/` - 1 files - app/tool
- `google-workspace-cli/` - 1 files - app/tool
- `openhands/` - 1 files - app/tool
- `langflow/` - 1 files - app/tool
- `ollama/` - 1 files - app/tool
- `free-for-dev/` - 1 files - app/tool
- `pipecat/` - 1 files - app/tool
- `cline/` - 1 files - app/tool
- `postiz/` - 1 files - app/tool
- `anythingllm/` - 1 files - app/tool
- `autogpt/` - 1 files - app/tool
- `langchain/` - 1 files - app/tool
- `dify/` - 1 files - app/tool
- `metagpt/` - 1 files - app/tool
- `autogen/` - 1 files - app/tool
- `claude-ads/` - 413 files - collection
- `skills-janitor/` - 7 files - collection
- `squeez/` - 1 files - app/tool
- `figma-generate-design/` - 4 files - skill folder
- `slack-gif-creator/` - 8 files - skill folder
- `github-mcp-server/` - SOURCE.md - mcp
- `playwright-mcp/` - SOURCE.md - mcp
- `chrome-devtools-mcp/` - SOURCE.md - mcp
- `context7/` - SOURCE.md - mcp
- `filesystem-mcp/` - SOURCE.md - mcp
- `supabase-mcp/` - SOURCE.md - mcp
- `cloudflare-mcp/` - SOURCE.md - mcp
- `notion-mcp/` - SOURCE.md - mcp
- `firecrawl-mcp/` - SOURCE.md - mcp
- `exa-mcp/` - SOURCE.md - mcp
- `stripe-mcp/` - SOURCE.md - mcp
- `figma-mcp/` - SOURCE.md - mcp
- `n8n-mcp/` - SOURCE.md - mcp
- `postgres-mcp-pro/` - SOURCE.md - mcp
- `langgraph/` - SOURCE.md - framework
- `crewai/` - SOURCE.md - framework
- `pydanticai/` - SOURCE.md - framework
- `openai-agents-sdk/` - SOURCE.md - framework
- `google-adk/` - SOURCE.md - framework
- `mastra/` - SOURCE.md - framework
- `agno/` - SOURCE.md - framework
- `smolagents/` - SOURCE.md - framework
- `n8n/` - SOURCE.md - framework
- `flowise/` - SOURCE.md - framework
- `vercel-ai-sdk/` - SOURCE.md - framework
- `gpt-researcher/` - SOURCE.md - research
- `storm/` - SOURCE.md - research
- `open-deep-research/` - SOURCE.md - research
- `deep-research-dzhng/` - SOURCE.md - research
- `firecrawl/` - SOURCE.md - research
- `tavily-python/` - SOURCE.md - research
- `exa-python/` - SOURCE.md - research
- `jina-reader/` - SOURCE.md - research
- `paper-search-mcp/` - SOURCE.md - research
- `duckdb/` - SOURCE.md - dev tool
- `playwright/` - SOURCE.md - dev tool
- `tesseract-ocr/` - SOURCE.md - dev tool
- `penpot/` - SOURCE.md - dev tool
- `docling/` - SOURCE.md - dev tool
- `marker/` - SOURCE.md - dev tool
