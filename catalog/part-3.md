# Catalogue part 3 of 8: rows 177-208

The 23 Dec links, the intake cycle, the panorama round, and five mined directories.

Read ROUTER.md first: it names the rows for your task type, and this file is the detail behind them. Row numbers continue across the eight parts, so a row keeps its number wherever it lives.

## K. Seventh link, 23 Dec 2026

https://www.instagram.com/reel/DhPOIX1KXLj/ (gamal_ai_, Arabic, 17h old at intake). The caption names nothing: it says the tool is free and open source and that the name comes by commenting "open". The name is on screen in the reel itself, in Arabic: "البرنامج ده اسمه Freefall" ("this program is called Freefall"), shown over a demo of a Gmail screen taking the spoken instruction "Reply to Grace at Elim Physio. Tuesday at 10 works." Nothing came from the comment gate.

| # | Name | What it does | Source | Licence | Free | Lane | First use |
|---|---|---|---|---|---|---|---|
| 177 | Freefall | Voice and screen agent: it streams your screen and your voice, plans with a large model and hands quick judgments to a fast one, then clicks, types and scrolls in your apps. macOS 14+ (Windows and Linux in preview). Works with any model: OpenAI, Anthropic, Gemini, OpenRouter or a local one. MIT, 43,892 stars as of 26 Dec 2026, pushed the day of intake. | https://github.com/walidboulanouar/freefall | MIT | the app is free; running it needs a model, local or an API key | none of ours yet | Parked, not used: it is a desktop app and our lanes run in a headless sandbox with no desktop to drive. It becomes useful the day a task needs to operate his own Mac, which is his machine and not ours |

## L. Eighth and ninth links, 23 Dec 2026

**Eighth:** https://www.instagram.com/reel/DfbO_2xP4cy/ (stevan.mp4, 6w). Its caption names no tool. The reel ranks 17 client-acquisition methods in five bands, read off the frames: ELITE (personalised Loom, inbound community, client referrals, ultra-targeted DM, cold personalised Loom); SOLID (niche cold DM, authority content, free audit, cold email); OKAY (portfolio website, LinkedIn outreach, social presence); LIMIT (generic cold email, outsourcing your outbound, cold email blast); AVOID (wait to be found, spam work for free, competing on Elance). The gated "CLIENTS" training was not used.

**Ninth:** https://www.instagram.com/reel/DhAYRmuAyt4/ (nick_saraev, 6d). Names one tool, Reverse API Engineer, verified at https://github.com/kalil0321/reverse-api-engineer: MIT, 11,953 stars as of 26 Dec 2026, pushed the day of intake, installs with `uv tool install reverse-api-engineer`, and drives an existing coding agent (Claude Code by default, or Codex, Cursor, Copilot, OpenCode, Hermes). It watches a site's own network traffic and writes a typed API client from it.

| # | Name | What it does | Source | Licence | Free | Lane | First use |
|---|---|---|---|---|---|---|---|
| 178 | Client-acquisition ranking (17 methods) | A ranked list of how freelance and agency work actually arrives, from ELITE to AVOID. Not a tool: a method sheet. | https://www.instagram.com/reel/DfbO_2xP4cy/ | n/a | yes | client hunt, cold email | Routed, not yet used on a send: it is the check we run on our channel mix before writing. It names three things we do not do at all (client referrals, inbound community, a personalised Loom) and one we do too much of (cold email alone) |
| 179 | Reverse API Engineer | Watches a website's own requests while an agent browses it, then writes a typed API client from what it saw. Needs an existing coding-agent login to drive it. | https://github.com/kalil0321/reverse-api-engineer | MIT | yes to install; needs a coding agent | data and BI, research | Routed for a data job, with a guardrail: only against sites whose terms allow it. The post advertises LinkedIn, Instagram and Reddit; we do not do that |

## M. Tenth link, 23 Dec 2026

https://www.instagram.com/p/Dgw64JEE1lP/ (julian.goldie_, 1w). The caption names everything publicly: Hermes Agent and five of its skills, with the command to find each. The comment gate only offers the same five as a DM bundle, so nothing was taken from it.

| # | Name | What it does | Source | Licence | Free | Lane | First use |
|---|---|---|---|---|---|---|---|
| 180 | Hermes Agent | An open-source agent runtime with a skills hub (the post claims 100,000+ skills; the hub is searched with `hermes skills search`). You bring the model. 276,299 stars as of 26 Dec 2026, pushed the day of intake. | https://github.com/NousResearch/hermes-agent | LICENSE is the MIT text ("MIT License, Copyright (c) 2025 Nous Research"), but GitHub reports NOASSERTION, so read the file before we ship anything built on it | yes; the model is yours | building an agent or a skill; also a candidate runtime for the voice-and-screen line | Routed, not yet run: it is the second runtime that could host a voice agent with skills, next to Freefall. Not tested tonight, and not to be installed before the key question is settled |
| 181 | Skill: system-atlas | Builds an explorable isometric atlas of a system: one data file renders an interactive map plus a generated SYSTEM.md, with open questions tracked by ID across feedback rounds. `npx skills add inkboard/system-atlas` | https://github.com/inkboard/system-atlas, found 26 Dec 2026 from the hub entry; also vendored in NousResearch/hermes-agent optional-skills/creative (MIT, pinned f7005f2) | MIT, 475 stars (GitHub API and README, 26 Dec 2026) | yes | demo build, client pitch | Routed: it is the one thing in this post worth building for us. A 3D map of a clinic's day (who calls whom, where the queue forms) is a sales asset that shows an office its own problem, which is what our offer page argues in words |
| 182 | Skill: dream-loop | Closed loop for a good-looking build: generate a target image, build against it, have a separate critic compare the live screenshot to the target, repeat. Needs image generation and vision input. `npx skills add achimala/dream-loop` | https://github.com/achimala/dream-loop, found 26 Dec 2026; also in NousResearch/hermes-agent optional-skills/creative | MIT, 2,856 stars (GitHub API and README, 26 Dec 2026) | yes | design assets | Routed as an option for a hero visual; nothing in our page set needs it today |
| 183 | Skill: pretext | Creative browser demos with DOM-free text layout: text laid out in canvas/WebGL rather than the DOM. No standalone upstream repository found on 26 Dec 2026, so the source is the hub's own copy. `hermes skills search pretext` | NousResearch/hermes-agent, optional-skills/creative/pretext (found 26 Dec 2026) | MIT (the hermes-agent repository licence); stars not read for this path | yes | page build | Routed as an option for a hero; parked in practice until a page wants that treatment, because it is a strong effect that dates fast |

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

https://www.instagram.com/reel/Df4gX2ntDHw/ (hamzaali.pro, 4w). The caption describes the skill in full but does not name the repo; the gate ("comment CLIENT") offers the skill and a setup guide. Found on the open web instead of commenting: https://github.com/alexyc9381/client-room-skill - MIT, 19 stars as of 26 Dec 2026, pushed 27 Oct 2026, "Lock 12 Claudes in a room until they find you paying clients: 4 ways to hunt, a secret vote, your top 3 with proof and a first message."

| # | Name | What it does | Source | Licence | Free | Lane | First use |
|---|---|---|---|---|---|---|---|
| 188 | client-room-skill | A Claude Code skill that runs twelve agents on a lead hunt: eight scouts working the live web (new businesses, people asking for the service, bad Google reviews, old websites, freelance jobs), one teardown agent that throws out anything weak, closed or out of date, three judges that score who can pay, who fits and who needs it now, then a secret vote on the top three. Output is three businesses with the proof behind each and a first message, which the person sends themselves. Runs best on a paid Claude plan. | https://github.com/alexyc9381/client-room-skill | MIT | the skill is free; it needs a paid Claude plan to run well | client hunt | Routed, and it is the most directly useful thing in the last five links: our lead hunt already finds and scores, but it has no adversarial step. The teardown agent plus the secret vote is the filter our queue lacks, and the "you send it, it never contacts anyone" design is the same rule this lane runs on |

## Q. Imported for the BI and automation lanes, 23 Dec 2026

Imported to complete two working sets, because the new lanes need a chart layer and a workflow runner and the library had neither.

| # | Name | What it does | Source | Licence | Free | Lane | First use |
|---|---|---|---|---|---|---|---|
| 189 | Chart.js | The default chart layer: canvas charts, no build step, works from a single file on a static page. | https://github.com/chartjs/Chart.js | MIT | yes | BI and dashboards | Routed as the first choice for a dashboard chart: 67,913 stars as of 26 Dec 2026, pushed the day of import |
| 190 | Apache ECharts | Denser, more interactive charts; heavier than Chart.js and worth it only when the data is big or the interaction matters. | https://github.com/apache/echarts | Apache-2.0 | yes | BI and dashboards | Routed as the second choice, named so nobody reaches for it by default |
| 191 | uPlot | Very fast time-series charts, tiny footprint, built for many points. | https://github.com/leeoniya/uPlot | MIT | yes | BI and dashboards | Routed for a time series with thousands of points, where Chart.js would stutter |
| 192 | Activepieces | Self-hostable workflow automation with a visual editor: triggers, branches, app connectors. | https://github.com/activepieces/activepieces | MIT core, with portions under a separate licence - read the LICENSE before self-hosting for a client | the core is free; hosting is ours or a server's | automation | Routed as the option when a workflow has to be edited by someone who will not read code. For our own loops a script plus a wake schedule is still the first choice, because it needs no server |

## R. Intake cycle, 23 Dec 2026: the panorama layer for the real estate lane

The lane moved today from rendered walkthroughs to a photographic panorama tour with a presentation layer. The library had no panorama viewer, which is the gap this cycle closes. Licences read from each repo's own licence field, stars and last push read the same minute.

| # | Name | What it does | Source | Licence | Free | Lane | First use |
|---|---|---|---|---|---|---|---|
| 193 | Pannellum | Lightweight panorama viewer: equirectangular and cube panoramas, hotspots, tour scenes, no build step, one script tag. MIT, 4,945 stars as of 26 Dec 2026, pushed 20 Dec 2026. | https://github.com/mpetroff/pannellum | MIT | yes | real estate demos, page build | Routed as the first choice for the photographic tour: it is the smallest thing that turns the office's own 360 stills into a walkable tour with hotspots between rooms, and it needs no server |
| 194 | Marzipano | Google's panorama viewer: multi-resolution tiles, hotspots, and it stays smooth on a phone with large images. Apache-2.0, 2,255 stars as of 26 Dec 2026, last pushed 8 Oct 2023 and **archived on GitHub** - stable, not maintained, so read it as fixed code and expect no fixes. | https://github.com/google/marzipano | Apache-2.0 | yes | real estate demos | Routed as the second choice, for the day a tour carries many rooms and the images are large enough that Pannellum stutters on a phone |

**Rejected this cycle, so we stop re-evaluating them:**
- **Matterport** - the standard for property tours, and a paid subscription with no free tier that fits a single office. Rejected on cost, not on quality.
- **Kuula** - paid tiers for the hosting that matters (custom domain, no branding). Rejected on cost.
- **Photo Sphere Viewer** - could not confirm the canonical repository's licence tonight (the first search returned a stale fork with no licence field), so it is skipped rather than added with a guessed licence. Revisit only if Pannellum and Marzipano both fail a real tour.

## S. Panorama round, 23 Dec 2026: the tour's own toolchain

One targeted round, scoped to the photographic tour the real estate lane moved to this morning. Licences, stars and last push read from each project's own field at 10:05.

| # | Name | What it does | Source | Licence | Free | Status on the tour |
|---|---|---|---|---|---|---|
| 195 | Photo Sphere Viewer | Panorama viewer with a plugin system (markers, virtual tour, video, compass, stereo). MIT, 2,428 stars as of 26 Dec 2026, pushed 17 Dec 2026. The earlier licence check hit a stale fork; this is the canonical repo, confirmed tonight. | https://github.com/mistic100/Photo-Sphere-Viewer | MIT | yes | Candidate: the plugin set is the reason to prefer it over Pannellum when a tour needs compass, video or stereo |
| 196 | Squoosh CLI | Image compression from the command line (MozJPEG, WebP, AVIF) with a visual diff of the result. Apache-2.0, 26,337 stars as of 26 Dec 2026, pushed 15 Dec 2026. | https://github.com/GoogleChromeLabs/squoosh | Apache-2.0 | yes | In use: the first tool to run on the office's 360 stills before they go on a page, because a 2.4 MB page is already at the edge on mobile data |
| 197 | sharp | Node image pipeline: resize, crop, convert, generate the tile pyramids a big panorama needs. Apache-2.0, 32,966 stars as of 26 Dec 2026, pushed the day of import. | https://github.com/lovell/sharp | Apache-2.0 | yes | Candidate: the tile generator for a multi-room tour, where one equirectangular file would be too heavy |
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
| 199 | cold-email (marketingskills) | B2B cold email and follow-up sequences: subject lines, opening lines, body, CTA, and reply handling. MIT, 68,512 stars as of 26 Dec 2026, pushed 22 Dec 2026. | https://github.com/coreyhaines31/marketingskills | MIT | yes | Routed for the client hunt: the next first touch is drafted from it, and its follow-up shapes replace the ones we invented |
| 200 | copy-editing (marketingskills, same repo) | The hostile critique pass as a checklist: cuts the tells, the hedging and the template rhythm out of a draft before it goes out. MIT, same repo, same push. | https://github.com/coreyhaines31/marketingskills | MIT | yes | Routed for copy review: run on any cold touch or clinic page copy, in place of my own eye alone |
| 201 | seo-audit (marketingskills, same repo) | On-page and technical audit of one page: title, meta, headings, internal links, structured data, indexability. MIT, same repo. | https://github.com/coreyhaines31/marketingskills | MIT | yes | Routed for page presentation: the clinic demo pages and /offer/ get one pass before the next send |
| 202 | landing-page-conversion-audit (autonnel) | Audits a landing, sales or checkout page for conversion leaks and returns a fix list ordered by expected revenue impact. Apache-2.0, 12 stars as of 26 Dec 2026, pushed 1 Dec 2026. | https://github.com/autonnel/autonnel-skills | Apache-2.0 | yes | Candidate: the one row here that speaks to conversion rather than correctness; low star count, so read the skill before trusting its order |
| 203 | mcp-server-chart (AntV) | MCP server and skill set that renders 25+ chart types from a data table inside an analysis. MIT, 4,450 stars as of 26 Dec 2026, pushed 27 Aug 2026. | https://github.com/antvis/mcp-server-chart | MIT | yes | Candidate: a chart layer for the BI lane; self-host it, because the hosted endpoint is the maker's service |
| 204 | kaggle-skill (shepsci) | One skill over the Kaggle API: competitions, datasets, notebooks, submissions, writeups. Public reads need no credential. MIT, 115 stars as of 26 Dec 2026, pushed 29 Nov 2026. | https://github.com/shepsci/kaggle-skill | MIT | yes | Routed for competitions: the data and notebook side of a Kaggle-hosted competition, where the entry itself stays ours |
| 205 | marimo-notebook (marimo-team) | Writes a marimo notebook in the right file format: reproducible, no hidden state, runs as a plain Python file. Apache-2.0, 181 stars as of 26 Dec 2026, pushed 13 Nov 2026. | https://github.com/marimo-team/skills | Apache-2.0 | yes | Candidate: for a competition entry that a judge has to re-run, where a bare script is a weakness |
| 206 | job-application-optimizer (OneWave-AI) | Tailors a resume to a posting, drafts the cover letter, prepares role-specific interview questions. MIT, 493 stars as of 26 Dec 2026, pushed 4 Dec 2026. | https://github.com/OneWave-AI/claude-skills | MIT | yes | Routed for job applications: the tailoring step under his 17 Dec rule, with every fact still taken from his own record |
| 207 | resume-ats-optimizer (Paramchoudhary) | ATS compatibility check and keyword match against a posting. MIT, 3,756 stars as of 26 Dec 2026, but last pushed 19 Jun 2026, so treat it as stable rather than current. | https://github.com/Paramchoudhary/ResumeSkills | MIT | yes | Candidate: the keyword-match half only, and its advice gets checked against the posting rather than trusted |
| 208 | Reactive Resume | Self-hostable resume builder with an MCP server and agent skills: one source record, many tailored outputs. MIT, 46,604 stars as of 26 Dec 2026, pushed 19 Dec 2026. | https://github.com/reactive-resume/reactive-resume | MIT | yes | Candidate: one CV record emitting a version per role, instead of editing copies by hand |

**Rejected in this round, with the reason:**
- **Excel MCP** (sbroenne/mcp-server-excel, MIT, 998 stars as of 26 Dec 2026, pushed 20 Dec) - rich Excel automation, but it drives desktop Excel through COM, Power Query, DAX and VBA, so it is Windows-only and cannot run where we work.
- **ApexCharts** (apexcharts/apexcharts.js, 15,213 stars as of 26 Dec 2026) - a good chart library, but GitHub reports its licence as "Other" / NOASSERTION, not a clean open licence, so it does not go on a client page. Recorded under Licence cautions.
- **Anthropic's outreach skills** (compose-outreach, draft-outreach, review-proposals) - the skill text assumes Common Room, a paid signals product, for its data step, and the repository declares no licence at its top level. Not imported this round.
- **Humanizer skills and HideMyAI** - detection is free but the rewrite spends word credits or needs an account; row 200 does the same job with no account.
- **Property data MCPs from agentscouthq** (Dubai property index, Northern Cyprus, UK licensing check) - real services, wrong market, and paid.
- **mcpcollection.com and mcp-skills-hub** - read and searched, but their inventories duplicate cmds.si at smaller size, and the servers that fit our lanes (Fetch, Playwright, GitHub, Context7) are already rows. Nothing added from either.

**In use this round: 0** - nothing here has run on real work yet, and a row that has not run is a shelf. **Routed: 5** (199, 200, 201, 204, 206). **Candidates: 5** (202, 203, 205, 207, 208). **Rejected: 6.**

**End of part 3 of 8. Last row in this file: 208.** If you cannot see that number, your read was truncated: read it with curl or git, not a page fetcher.
