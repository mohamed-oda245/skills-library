# Catalogue part 5: rows 255-320

The big import: tools, skills, agents, MCP servers, LLMs, IDEs and catalogs, plus the licence cautions and folder notes.

Read ROUTER.md first: it names the rows for your task type, and this file is the detail behind them. Row numbers continue across the parts, so a row keeps its number wherever it lives.

## Y. The big import, 24 Dec 2026: tools, skills, agents, MCP servers, LLMs and IDEs

Six categories in one pass, from five sources read today: tomrochette.com's agentic coding landscape (updated 23 Dec 2026), devmastery.org's directory of 53 entries (dated 10 Dec 2026), Firecrawl's ten MCP servers (14 Dec 2026), dev.to's 221-tool guide and VS Code's own definition of a tool in an agent loop. Everything named in those sources is either rowed here, already a row, or listed at the end with the reason it is not rowed. Nothing is installed and nothing is signed up for.

Licence, stars, last push and archived status below were read from each project's own repository on 24 Dec, until GitHub's unauthenticated limit cut the checks off - everything after that point says so rather than guessing.

### Y1. Tools

| # | Name | What it is | Licence / free / key | Checked |
|---|---|---|---|---|
| 255 | Anthropic plugin set (11 plugins) | Plugins for Claude Code: code-review, code-simplifier, claude-md-management, feature-dev, security-guidance, typescript-lsp, commit-commands, ralph-loop, hookify, plugin-dev, and frontend-design (already row 1). Each is a bundle of agents, commands, hooks and sometimes an MCP server, installed with one command. | open source per the directory; the anthropics/claude-code repository states no licence file, so read it before shipping anything built on it. Free to install; needs Claude Code | 24 Dec |
| 256 | find-skills (skills CLI) | The CLI behind skills.sh plus a skill that searches the registry: it finds and installs a skill by describing the job. MIT, 45,128 stars as of 26 Dec 2026, pushed 23 Dec 2026. | MIT, free, no key | 24 Dec |
| 257 | agent-browser | A browser-automation CLI with a skill that teaches an agent to drive it: navigate, fill, click, screenshot, extract. Apache-2.0, 56,849 stars as of 26 Dec 2026, pushed 23 Dec 2026. | Apache-2.0, free, no key | 24 Dec |

### Y2. Skills

| # | Name | What it is | Licence / free / key | Checked |
|---|---|---|---|---|
| 258 | Anthropic skills | Anthropic's public skill set: Word, PDF, PowerPoint, Excel and the skill-creator that writes and tests other skills. | repository states no licence at its top level; each skill folder carries its own, and our licence cautions already note the Apache-2.0 folders. Free | 24 Dec |
| 259 | Supabase Postgres best practices | Supabase's skills for schema design, indexes and query patterns. | not verified - GitHub's unauthenticated limit cut the checks off before this one | Parked until the licence is read |

### Y3. Agents ready to run

| # | Name | What it is | Licence / free / key | Checked |
|---|---|---|---|---|
| 260 | Claude Code | Anthropic's coding agent for terminal, IDEs, desktop and web: reads and edits code, runs commands, extended by MCP servers, skills, hooks and plugins. | the anthropics/claude-code repository states no licence file; the CLI is free to install, and heavy use needs a paid plan or an API key | 24 Dec, live |
| 261 | Codex | OpenAI's coding agent: an open-source CLI plus an IDE extension, a desktop app and cloud tasks, sandboxed by default, reads AGENTS.md. Apache-2.0, 140,093 stars as of 26 Dec 2026, pushed 23 Dec 2026. | Apache-2.0, free CLI, needs an OpenAI account or key for the model | 24 Dec, live |
| 262 | Gemini CLI | Google's terminal agent: reads GEMINI.md, connects MCP servers, installs extensions from a gallery. Apache-2.0, 110,278 stars as of 26 Dec 2026, pushed 22 Dec 2026. | Apache-2.0, free with a Google account and its free tier | 24 Dec, live |
| 263 | opencode | Terminal and desktop coding agent where you pick and switch the model yourself. The repo moved to anomalyco/opencode: MIT, 236,430 stars as of 26 Dec 2026, pushed 23 Dec 2026. | MIT, free, bring your own model key | 24 Dec, live |
| 264 | Aider | A long-running pair programmer in the terminal that commits each change to git: small reviewable edits with a clean history. Apache-2.0, 50,609 stars as of 26 Dec 2026, but last pushed 22 May 2026. | Apache-2.0, free, bring your own key | 24 Dec, live but quiet since May |
| 265 | goose | A general local agent, desktop app or CLI, wired to MCP servers rather than only to code. The repo moved to aaif-goose/goose: Apache-2.0, 58,243 stars as of 26 Dec 2026, pushed 23 Dec 2026. | Apache-2.0, free, bring your own key | 24 Dec, live |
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
| 274 | AWS MCP Servers | AWS Labs' collection of servers across AWS services: documentation, cost, and service-specific tools. Apache-2.0, 10,066 stars as of 26 Dec 2026, pushed 23 Dec 2026. | Apache-2.0, free, needs AWS credentials | 24 Dec, live |
| 275 | Microsoft Learn MCP | Searches Microsoft's own documentation and code samples. MIT, 3,956 stars as of 26 Dec 2026, pushed 23 Dec 2026. | MIT, free, no key | 24 Dec, live |
| 276 | PostHog MCP | Product analytics, feature flags and errors from PostHog. | free tier with a PostHog account | 24 Dec. The registry shows the official server as com.posthog/mcp (1.0.0, active) and io.github.PostHog/mcp marked deprecated, so name the former. |
| 277 | shadcn/ui MCP | Browses, searches and installs shadcn/ui components and their source. MIT (shadcn-ui/ui, 131,638 stars as of 26 Dec 2026, pushed 23 Dec 2026). | MIT, free, no key | 24 Dec, live |
| 278 | Serena | Semantic code tools on top of language servers: find symbols and edit by meaning rather than by text. NOASSERTION on GitHub (32,535 stars as of 26 Dec 2026, pushed 23 Dec 2026), so its licence is custom and must be read before use. | custom licence, free to install | 24 Dec, live |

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
| 292 | Portkey | The other gateway: routing, retries and guardrails in front of any provider. | The open-source gateway is MIT and free to self-host: https://github.com/Portkey-AI/gateway, 13,565 stars, last push 20 Nov 2026 (GitHub API, 26 Dec 2026). The hosted pricing page still would not load, so the free cloud tier's size stays unverified. | pass-through | Free and routed, gateway only |

### Y6. IDEs

| # | Name | What it is | Licence / free / key | Checked |
|---|---|---|---|---|
| 279 | VS Code | Microsoft's editor, and the surface most of the agents above plug into; its own docs are where the definition of a tool in an agent loop comes from. | free to use; the Microsoft build is not open source, and the code-oss core is MIT - I did not re-read the repository today | 24 Dec |
| 280 | Zed | A fast editor with a built-in agent panel that can host external agents. NOASSERTION on GitHub (97,641 stars as of 26 Dec 2026, pushed 23 Dec 2026): its licence is a mix, so read it before embedding it. | free to use, custom licence | 24 Dec, live |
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

## Scan

Vendored folders are scanned with AgentShield (row 333) when they land, and the count goes on the folder line below. Baseline, run 27 Dec 2026 from the repo root: 31 files read, grade B (79/100), 63 findings - 10 critical, 15 high, 31 medium, 7 low. Every one of the 63 sits in three folders, and none is a secret: they are prompts that never state a boundary against instruction override, data leakage or abuse. The other 50 folders come back clean. Rule: CONVENTIONS.md.

- `claude-ads/` - 39 findings (6 critical, 9 high, 19 medium, 5 low)
- `color-expert/` - 12 findings (2 critical, 3 high, 6 medium, 1 low)
- `wondelai-skills/` - 12 findings (2 critical, 3 high, 6 medium, 1 low)

## Folder contents

- `frontend-design/` - 4 files - prompt-only
- `canvas-design/` - 84 files - skill folder
- `algorithmic-art/` - 5 files - skill folder
- `theme-factory/` - 14 files - skill folder
- `nothing-design/` - 5 files - skill folder
- `color-expert/` - 204 files - skill folder - AgentShield 27 Dec 2026: 12 findings, 2 critical
- `excalidraw-diagram/` - not copied into this repo: the folder ships no licence file, so it stays a link (see README)
- `remotion-skills/` - not copied into this repo: the folder ships no licence file, so it stays a link (see README)
- `humanizer/` - 9 files - skill folder
- `copywriting/` - 6 files - skill folder
- `marketing-psychology/` - 4 files - prompt-only
- `twitter-algorithm-optimizer/` - not copied into this repo: the folder ships no licence file, so it stays a link (see README)
- `tweetclaw/` - 6 files - tool + skill
- `content-research-writer/` - not copied into this repo: the folder ships no licence file, so it stays a link (see README)
- `advertising-skills/` - not copied into this repo: the folder ships no licence file, so it stays a link (see README)
- `doc-coauthoring/` - 3 files - prompt-only
- `marketing-skills/` - 480 files - collection
- `seo-audit/` - 12 files - skill folder
- `page-cro/` - 7 files - skill folder
- `claude-seo/` - 175 files - collection
- `competitive-ads-extractor/` - not copied into this repo: the folder ships no licence file, so it stays a link (see README)
- `wondelai-skills/` - 501 files - collection - AgentShield 27 Dec 2026: 12 findings, 2 critical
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
- `tailored-resume-generator/` - not copied into this repo: the folder ships no licence file, so it stays a link (see README)
- `document-skills/` - 185 files - collection
- `superpowers/` - 82 files - collection
- `repomix-explorer/` - 2 files - tool + skill
- `antfu-skills/` - 161 files - collection
- `dev-browser/` - 2 files - tool + skill
- `webapp-testing/` - 7 files - skill folder
- `mcp-builder/` - 12 files - skill folder
- `web-artifacts-builder/` - 6 files - skill folder
- `vercel-agent-skills/` - not copied into this repo: the folder ships no licence file, so it stays a link (see README)
- `unslop/` - 13 files - skill folder
- `ui-ux-pro-max/` - 90 files - skill folder
- `diagram-design/` - 343 files - skill folder
- `hallmark/` - 138 files - skill folder
- `ppt-master/` - 501 files - skill folder
- `grill-me/` - not copied into this repo: the folder ships no licence file, so it stays a link (see README)
- `caveman/` - 3 files - skill folder
- `hyperframes/` - 88 files - skill folder
- `scrollcraft/` - 29 files - skill folder
- `ponytail/` - 2 files - skill folder
- `open-seo/` - not in this repo; it exists as a catalogue row only
- `t3-code/` - not in this repo; it exists as a catalogue row only
- `autoclip/` - not in this repo; it exists as a catalogue row only
- `voicestudio/` - not in this repo; it exists as a catalogue row only
- `google-workspace-cli/` - not in this repo; it exists as a catalogue row only
- `openhands/` - not in this repo; it exists as a catalogue row only
- `langflow/` - not in this repo; it exists as a catalogue row only
- `ollama/` - not in this repo; it exists as a catalogue row only
- `free-for-dev/` - not in this repo; it exists as a catalogue row only
- `pipecat/` - not in this repo; it exists as a catalogue row only
- `cline/` - not in this repo; it exists as a catalogue row only
- `postiz/` - not in this repo; it exists as a catalogue row only
- `anythingllm/` - not in this repo; it exists as a catalogue row only
- `autogpt/` - not in this repo; it exists as a catalogue row only
- `langchain/` - not in this repo; it exists as a catalogue row only
- `dify/` - not in this repo; it exists as a catalogue row only
- `metagpt/` - not in this repo; it exists as a catalogue row only
- `autogen/` - not in this repo; it exists as a catalogue row only
- `claude-ads/` - 413 files - collection - AgentShield 27 Dec 2026: 39 findings, 6 critical
- `skills-janitor/` - 7 files - collection
- `squeez/` - not in this repo; it exists as a catalogue row only
- `figma-generate-design/` - not copied into this repo: the folder ships no licence file, so it stays a link (see README)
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

### Y9. Daily import, 24 Dec 2026: gaussian splats for the tour lane, and the RTL and visual-diff gaps

Two passes, as the round asks: the lane being built today (3D, panorama, interior), then the tooling the running lanes lack. Every repository was read through the GitHub API today: licence, stars, last push, archived.

| # | Name | What it is and what we would use it for | Licence / free / key | Checked |
|---|---|---|---|---|
| 300 | SuperSplat Viewer | PlayCanvas's viewer for 3D Gaussian splats: open the splat file in a browser, orbit it, no plugin and no engine code to write. Use it for the property tour the day we have a splat rather than a panorama. MIT, 659 stars as of 26 Dec 2026, pushed 23 Dec 2026. | MIT, free, no key | 24 Dec, live |
| 301 | Spark | A 3D Gaussian splatting renderer for three.js, which we already use. Use it when the splat has to sit inside an existing three.js scene rather than stand alone. MIT, 4,192 stars as of 26 Dec 2026, pushed 23 Dec 2026. | MIT, free, no key | 24 Dec, live |
| 302 | Reall3dViewer | A third 3DGS viewer on three.js, with its own loading and controls. Not routed: two viewers above already cover the job. MIT, 544 stars as of 26 Dec 2026, last push 7 Dec 2026. | MIT, free, no key | 24 Dec, live, candidate only |
| 303 | Visual Regression Tracker | Self-hosted visual diff testing: capture pages, compare pixels, review the changes. Use it when a page changes often enough that a pixel diff pays for the host it needs; our current gate is impeccable plus axe, which needs no server. Apache-2.0, 733 stars as of 26 Dec 2026, last push 13 Nov 2026. | Apache-2.0, free, needs a host and a database | 24 Dec, live, candidate |
| 304 | rtlgate | https://github.com/sohaibt/rtlgate. A release gate for Arabic and RTL web apps: flags physical CSS properties (left, right, margin-left) that break under RTL, which is a defect class we have hit. MIT, but 0 stars as of 26 Dec 2026 and first pushed 21 Dec 2026, so it is unproven. | MIT, free, no key | 24 Dec, live, candidate, unproven |
| 305 | bidi-lens | https://github.com/Ha-ni12/bidi-lens. A bidi linter and safe autofixer for RTL text. MIT, 1 star as of 26 Dec 2026, pushed today, unproven for the same reason. | MIT, free, no key | 24 Dec, live, candidate, unproven |

The finding that matters more than the rows: a search for Arabic and RTL linting returns six repositories created in the last three weeks, all MIT, all with 0-2 stars as of 26 Dec 2026 and near-identical descriptions. That is a signal to wait, not to adopt: none of them has survived a real codebase yet, and a page shipped on an unproven linter is worse than one checked by hand. The two 3D viewers are the opposite case: PlayCanvas has been shipping for years and Spark has 4,182 stars as of 26 Dec 2026, so those are routed today.

### Y10. Intake cycle, 24 Dec 2026: the generation gap between a plan and a walkthrough

The inventory lane read 149 Instagram posts he sent and found the same thing in all of them: the walk is generated from the plan in minutes, and ours is hand-built per unit. So the gap is generation, not the tour. These are the free pieces that close the front half of it, and the honest limit of each.

| # | Name | What it is and what we would use it for | Licence / free / key | Checked |
|---|---|---|---|---|
| 306 | Raster-to-Graph | https://github.com/SizheHu/Raster-to-Graph. The newest implementation of the front half: a floor plan image in, a vector graph of rooms, walls, doors and windows out. That graph is what a Blender script extrudes into walls. GPL-3.0, 72 stars as of 26 Dec 2026, pushed 8 May 2026 - the only one of this family still moving. | GPL-3.0: fine to run internally, a problem if we ever ship the code itself to a client. Free, no key, CPU inference | 24 Dec, live |
| 307 | TF2DeepFloorplan | A maintained TensorFlow 2 port of DeepFloorplan: room boundaries plus room types from a plan image, with training code. Use it when the graph above misreads a hand-drawn or photographed plan. GPL-3.0, 270 stars as of 26 Dec 2026, last push 17 Jul 2023. | GPL-3.0, free, no key, CPU inference is seconds per image; training needs a GPU we do not have | 24 Dec, live |

| 308 | HorizonNet | Room layout from one 360 photo: a pure-Python PyTorch implementation that takes an equirectangular panorama and returns the room's walls, corners and ceiling height as a cuboid or a general polygon, with a 3D viewer and a rotation fix so the room sits Manhattan-aligned. CVPR 2019, MIT, 372 stars as of 26 Dec 2026, updated through 2021 with a Zillow Indoor report. **The weights are published somewhere durable**: a Hugging Face model repo (sunset1995/HorizonNet), not a Drive link. | MIT, free, no key. One small ResNet pass over one image: CPU inference is seconds per panorama, so it can be tried on our box; training would need a GPU | 25 Dec, live |
| 309 | HoHoNet | The same author's CVPR 2021 successor: from one 360 photo it estimates depth, room layout and semantic segmentation together, with a Jupyter inference notebook and a HarDNet backbone for speed. Use it when the tour needs depth rather than only walls. | MIT, free, no key. Weights are on Google Drive and Dropbox rather than a model hub, so the weights are the fragile part. CPU inference works; training needs a GPU | 25 Dec, live |
| 310 | Real-ESRGAN | Practical upscaling for listing photos and video frames: a 4x general model, an anime variant, a pip package, and portable ncnn/Vulkan builds. BSD-3-Clause, 38.4k stars. | BSD-3-Clause, free, no key. GPU strongly preferred: their own FAQ and issues describe CPU inference as slow, so time one photo before promising a turnaround | 25 Dec, live |
| 311 | BlenderProc | A procedural Blender pipeline for photorealistic renders, with EGL headless rendering supported since 2.6.1: the option if a tour needs furnished, lit interiors rather than a walk on bare geometry. | GPL-3.0, free, no key. Needs Blender installed and a GPU for anything photographic. The renders are not derivative works, but the toolchain is copyleft and heavy | 25 Dec, live |
| 312 | CubiCasa5K | The floor-plan dataset most of this family trains on: about 5,000 annotated plans with rooms, walls, doors and furniture, plus a multi-task baseline. **CC BY-NC 4.0, non-commercial.** | Non-commercial. Running a model trained on it is a licence question the licence text does not answer, so nothing trained on it goes into a client deliverable | 25 Dec, live |
| 313 | crawl4ai | Apache-2.0 self-hosted crawler that turns pages into clean markdown for a model, with a hosted tier of 1,000 credits a month and no card. | Apache-2.0, free, no key, CPU only | 25 Dec, live |

| 314 | statsforecast | Forecasting a clinic's own history instead of only ranking it: fast statistical and econometric models (ETS, ARIMA, Theta, MSTL, seasonal naive) that fit hundreds of series on a CPU in seconds, with cross-validation built in. Nixtla, Apache-2.0, 5,048 stars as of 26 Dec 2026. | Apache-2.0, free, no key, CPU only: `pip install statsforecast`. No service, no GPU | 25 Dec, live |
| 315 | ydata-profiling | One line of code to profile a spreadsheet: each column's type, missing share, duplicates, constant columns and impossible values, as one HTML report. The first thing to run on a clinic's appointment export before promising anything from it. MIT, 13.8k stars. **The repository has been renamed** to Data-Centric-AI-Community/fg-data-profiling; the old ydataai path still resolves today. | MIT, free, no key, CPU only: `pip install ydata-profiling` | 25 Dec, live |
| 316 | CAMeL Tools | Arabic NLP from NYU Abu Dhabi: morphological analysis, dialect identification, named-entity recognition and normalisation, which is what a patient's name or a WhatsApp message needs before any matching or deduplication. MIT, 611 stars as of 26 Dec 2026. | MIT, free, no key, CPU only: `pip install camel-tools` then `camel_data -i light` (a free download, no account) | 25 Dec, live |
| 317 | holidays (python-holidays) | The Egyptian calendar in code: public holidays with their observed-date rules, so a no-show baseline or a reminder schedule stops treating Eid and Sham El-Nessim as ordinary weekdays. MIT, 4,436 commits. **Egypt's weekend is Friday and Saturday**, which is why the Saturday figure in our own no-show page has to be read against closed days before it means anything. | MIT, free, no key, CPU only: `pip install holidays` | 25 Dec, live |

| 318 | Evidence | Business intelligence as code: a page written in SQL and markdown that builds to a static site, querying CSVs or DuckDB at build time. The lane's boards are currently a Python script writing HTML by hand, and this is the tool that replaces that with a query beside the prose. MIT, 7,225 stars as of 26 Dec 2026. | MIT, free, no key. Needs Node, which this box has; no server, no database to run, and the output is static. `npm create evidence@latest` | 26 Dec, live |
| 319 | Observable Framework | The same idea from Observable: a static site generator for data apps, markdown plus any back-end language, ISC, 3,715 stars as of 26 Dec 2026. Kept as the alternative to 318 rather than a second thing to adopt. | ISC, free, no key, needs Node. Parked because 318 keeps the query in SQL beside the prose, which matches how these boards are written; this one is JavaScript-first and would mean rewriting the data step in JS | 26 Dec, live |
| 320 | Great Expectations | Rule-based validation of a client's export: declared expectations per column, run as a suite, with a pass or fail per rule. Apache-2.0, 12,010 stars as of 26 Dec 2026. **The repository has moved** from great-expectations/ to fivetran/great-expectations. | Apache-2.0, free, no key, CPU. Parked because 315 already answers "what is wrong with this file" in one line, and a rule suite is machinery for a pipeline we do not run. Retest if a clinic export has to be validated on a schedule rather than once | 26 Dec, live |

**One row routed out of three, and the reason is the lane's own build.** The price ladder built this morning is a Python script that writes HTML, which is what every board here does. Evidence is the first candidate that would replace that pattern rather than add to it, so it is the only one routed. The other two are parked with their reasons on the row, not deleted.

**Why these four, and what they say about the page built this morning.** The 08:00 build ranked eight weeks of appointment history by hour and doctor. Three things it could not do are exactly what these rows do: it could not take public holidays out of the baseline (317), it could not say what the clinic's export was missing before building on it (315), and it could not forecast the next four weeks rather than describe the last eight (314). The Saturday rate of 10.5 percent against Monday's 16.4 percent is the one that most needs 317: in Egypt Saturday is a weekend day, so part of that gap is the calendar and not the patients.

**The weights question has a different answer on each half, 25 Dec 2026.** The plan-image half (306, 307) is still blocked: their pretrained weights have to be located before either can be promised. The photo half is not blocked. 308's weights sit on a Hugging Face model repo, which is a durable place to fetch them from, and 309's sit on Drive and Dropbox, which is not. So a 360 photo to room layout to extruded walls to a camera path is wireable today from published weights, and a floor plan to the same result still is not.

**One licence flag raised today, on a row already routed.** Row 210 floorplan-to-3d segments plans with a ResNet-UNet *trained on CubiCasa5K* (312), and that dataset is CC BY-NC 4.0. The code is MIT; the provenance of the weights is not. That does not stop us running it on a demo, but it is a reason not to put its output in front of a paying client until someone reads CubiCasa's terms on derived weights.

Rejected, with reasons rather than a queue: zlzeng/DeepFloorplan (GPL-3.0, 422 stars as of 26 Dec 2026, last push Feb 2024) is the original and its TF1 environment is a day's work to stand up for no gain over the TF2 port; maikpaixao/deep-floorplan-recognition (GPL-3.0, 30 stars as of 26 Dec 2026, 2024) adds nothing over the two above; jzubielik/blender-asset-pipeline states no licence at all, so it cannot go near client work; FloorplanTransformation (row 224) is already here and MIT, but it has not moved since 2022.

The honest limit, which matters more than the rows: none of these turns a plan into a finished walk on its own. The pipeline that fits our box is plan image -> 306 or 307 for the vector walls -> row 211 FloorplanToBlender3d to extrude -> a scripted camera path -> render on the CPU. That is minutes of compute and an afternoon of wiring, not a product, and the pretrained weights for 306 and 307 have to be located before any of it can be promised.

**End of part 5. Last row in this file: 320.** If you cannot see that number, your read was truncated: read it with curl or git, not a page fetcher.
