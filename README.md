Start at `ROUTER.md` (under 5 KB). It maps task types to relevant catalog rows and points to the corresponding file in `catalog/part-1..6.md`, covering rows 1-300. `INDEX.md` is the one-screen summary. Page fetches truncate above roughly 33 KB, so do not assess the catalog from a partial fetch.

# skills-library

Agent skills and MCP server setup notes, collected from their real public sources and checked one by one. Built for Claude Code and any agent that loads a `SKILL.md`.

Nothing here is mine to sell and nothing is claimed as original work. Every folder keeps the licence file it shipped with.

## Use it

```
git clone https://github.com/mohamed-oda245/skills-library.git
cp -r skills-library/skills/* ~/.claude/skills/
```

## What is inside

- `skills/` - 53 skill folders (as of 26 Dec 2026), each with its own SKILL.md and licence.
- `mcp/` - 19 MCP server setup notes (as of 26 Dec 2026): what it connects to, licence, and the install line from its README.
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

