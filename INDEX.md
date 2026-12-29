# Skills and tools library: entry

**Read `ROUTER.md` first.** It is under 5 KB, fits in one fetch, and answers one question: which rows apply to your task type.

Then open the catalogue part it names:

- `catalog/part-1.md` - rows 1-90: the 12 Dec carousel, the earlier Instagram posts, the MCP servers. The same file also carries rows 335-339 at its end, added on 27 Dec: Claude Ads, Skills Janitor, Squeez, Figma Generate Design, Slack GIF Creator
- `catalog/part-2.md` - rows 91-176: agent frameworks, research tooling, developer tools, what was rejected, the GTM sets, the six-link import
- `catalog/part-3.md` - rows 177-208: the 23 Dec links, the intake cycle, the panorama round, five mined directories
- `catalog/part-4.md` - rows 209-254: floor plan to 3D, the eight personas, the volume round, the 360 tour methods
- `catalog/part-5.md` - rows 255-320: the big import (tools, skills, agents, MCP servers, LLMs, IDEs, catalogs), licence cautions, folder notes
- `catalog/part-6.md` - row 334: rust-blender-mcp evaluation and Park verdict; see `mcp/rust-blender-mcp/SETUP.md`.
- `catalog/part-7.md` - rows 321-331: the 26 Dec power.ai carousel (10 Claude skills), the row-17 count correction, and rows 329-331, the portfolio-construction batch (Riskfolio-Lib, skfolio, cvxpy)
- `catalog/part-8.md` - rows 332-333: the 26 Dec mutqintech reel, ECC and AgentShield, and what each is actually usable for.
- `catalog/part-9.md` - rows 340-346: the aifastlaners carousel, x402 and MPP, and the ten models with the lane each one points at; row 342 is jsonschema, for validating the clinic onboarding output; rows 343-344 are the 27 Dec import pair, Basalt and human-structure; row 345 is SimPy, for the clinic wait model; row 346 is Babel, for Arabic currency formatting on documents

Every row was checked by opening its real public source. Row numbers run **1-346** across the nine parts and never change. The parts are not in number order: 334 sits in part 6 and 335-339 in part 1, both written there later. The part a row lives in is where it was added, not its number.

**Conventions for every row:** `CONVENTIONS.md` - every count carries its source URL and the date it was read, and a count with no URL is not a row yet. A row that vendors a third-party folder carries the AgentShield count for it, so no code sits here without the row saying so.

**One owner, one writer:** rows reach this repo through the library owner only. Rows arrive from main, one batch per message, already carrying the source, the date read and what it was run on. No other lane commits here. Numbering, `INDEX.md` and `PARKED.md` are updated in the same commit that changes a part, because a stale INDEX is how a lane re-adds something that is already here. A row that duplicates one already in the tree is dropped with a note rather than renumbered to fit.

**A row that says a tool was run is not evidence that it was.** The evidence is the artefact the run left: a path, a commit, a render, a log. A row without one says UNTESTED and what would make it used.

**Other files:** `PARKED.md` (why a row is not routed), `ROUTING.md` (long-form route detail, 23 KB, needs curl rather than a page fetcher), `BRIEFING-STEP.md` (the block to paste into a lane brief).

If a fetch of any file stops early, it was truncated: the end of each part states its last row number.
