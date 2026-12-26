# Catalogue part 8 of 8: the 26 Dec reel (mutqintech, ECC)

Read from the reel itself on 26 Dec 2026: https://www.instagram.com/reel/DhYX2A0kcpl/ - 70 seconds, Arabic, posted the same day. The caption names one project, ECC; the video names one component of it, AgentShield. The install method is gated behind a comment ("write ECC in the comments"), so nothing was commented: both sources were opened directly instead.

Rows 332 and 333 were first written as 329 and 330 and collided with the improvement loop's finance rows added to part-7 at 11:00 the same day; they were renumbered the same hour, before anything routed to them.

| # | Name | What it is | Licence / free / key | Checked |
|---|---|---|---|---|
| 332 | ECC (Everything Claude Code) | An agent harness for coding agents: 72 agents, 329 skills, 99 command shims, hooks, rules, cross-session memory and continuous learning, with AgentShield built in. Its loop is plan, test, implement, review from a fresh context, remember. Repo: https://github.com/affaan-m/ECC (the old everything-claude-code path redirects here). Install: `npx ecc-universal@2.2.3 install --guided`, or the `ecc@ecc` plugin. | MIT. 329,185 stars as of 26 Dec 2026, created 18 Jan 2026, pushed 23 Dec 2026. Free; Node 18+, Git. Works best with Claude Code, with native Codex and Qoder plugin paths and capability-limited adapters for Cursor, OpenCode and Gemini. The maker's hosted private-repo product is $19/seat/month and is not needed. | 26 Dec. Repo and README read. Counts are the README's own table. The reel's claim that it has double Claude Code's stars holds today: 329,185 against 160,506. |
| 333 | AgentShield | The security half, and also its own repository: scans an agent setup for hardcoded secrets, over-broad permissions and unsafe hooks, and reads MCP config and agent files. Runs as a CLI, a GitHub Action, an ECC plugin or an MCP server. Repo: https://github.com/affaan-m/agentshield. Run: `npx ecc-agentshield scan`. | MIT. 1,564 stars as of 26 Dec 2026, last pushed 18 Oct 2026 - it has not moved in two months while ECC moves weekly, so read the code before trusting a clean scan. Free, no key. | 26 Dec. Repo and README read. The scan was not run. |

**Named in the reel and already rowed, so not rowed twice:** Claude Code (260), Codex (261), Cursor (267, parked as paid).

**What is genuinely new:** a packaged multi-agent build loop (332) and a pre-ship security scan for agent configuration (333). Everything else the reel describes - a plan before the first line, tests before "done", a reviewer agent, memory across sessions - we already carry as rows 327 (planning-with-files) and 328 (claude-mem); 332 is all four in one install.

**Honest limit, because it decides how this gets used:** ECC is built for Claude Code. Our lanes run in this runtime, not in Claude Code, so the installable form does not drop into a lane. What is usable here is its 329 skills as a source we read and adapt (332), and AgentShield as a CLI we can run over a repo before it goes public (333).

**End of part 8 of 8. Last row in this file: 333.**
