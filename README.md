**Start here: `ROUTER.md`.** It is under 5 KB and fits in one fetch: it names the rows that apply to your task type, and points at the catalogue part that holds them (`catalog/part-1..5.md`, rows 1-299). `INDEX.md` is the one-screen entry. A page fetcher truncates anything over about 33 KB, so never judge the catalogue by a partial read.

# skills-library

Agent skills and MCP server setup notes, collected from their real public sources and checked one by one. Built for Claude Code and any agent that loads a `SKILL.md`.

Nothing here is mine to sell and nothing is claimed as original work. Every folder keeps the licence file it shipped with.

## Use it

```
git clone https://github.com/mohamed-oda245/skills-library.git
cp -r skills-library/skills/* ~/.claude/skills/
```

## What is inside

- `skills/` - 52 skill folders, each with its own SKILL.md and licence.
- `mcp/` - 14 MCP server setup notes: what it connects to, licence, and the install line from its README.
- `INDEX.md` - one row per item: what it does, source URL, installable or prompt-only, licence, verified status.

## What is deliberately not here

10 skills are listed in INDEX.md with their source link but their files are **not** copied into this repo, because they ship no licence file. Publicly viewable is not the same as licensed to redistribute, so the honest thing is a link, not a copy. Clone them from their own repos if you want them.

| Skill | Source |
|---|---|
| Excalidraw Diagram | https://github.com/coleam00/excalidraw-diagram-skill |
| Remotion | https://github.com/remotion-dev/skills |
| Twitter Algorithm Optimizer | https://github.com/ComposioHQ/awesome-claude-skills |
| Content Research Writer | https://github.com/ComposioHQ/awesome-claude-skills |
| Advertising Skills | https://github.com/realkimbarrett/advertising-skills |
| Competitive Ads Extractor | https://github.com/ComposioHQ/awesome-claude-skills |
| Tailored Resume Generator | https://github.com/ComposioHQ/awesome-claude-skills |
| Vercel Agent Skills | https://github.com/vercel-labs/agent-skills |
| Grill Me | https://github.com/mattpocock/ai-engineer-workshop-2026-project |
| Figma Generate Design | https://github.com/figma/mcp-server-guide |

## Licences

MIT and Apache-2.0 skills: use, ship and sell the result. CC BY 4.0 skills need attribution. CC BY-NC-SA 4.0 (`product-manager-skills`) is non-commercial: not for paid client work. Full detail in INDEX.md.

