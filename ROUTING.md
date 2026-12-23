# Routing: which library rows a task pulls

Read this before starting any task. Find the task type, pull the rows it names, apply the one line beside each. A lane that has not named the rows it routed is visibly skipping this step.

Rules: pull a row only if it changes what you do in this task. Two or three that fit beat ten that might.

If nothing here fits the task, do not conclude that nothing applies. Search the whole library first (INDEX.md), because the rows parked in PARKED.md are the second pass, not the bin: every one of them is still in the library, waiting for the task that needs it. If a parked row turns out to be the right tool, use it, add it to the route, and say so in your status.

---

## Before any task: the machine-made tell

This sits above every route below and applies to everything we produce.
- No emoji as headers, no template cards and gradients, no stock marketing sentences, no placeholder rhythm. A stranger should believe a studio made it.
- Real typography, especially Arabic: a proper Arabic face, correct line height, correct numerals and punctuation. Arabic set in a Latin-first stack is the clearest tell there is.
- Copy written for this specific recipient with their own details in it.
- Name the rows you applied, as everywhere else.
- Before it goes out: a hostile critique pass. What would make someone say this is AI-made? Fix that, and report what you fixed. Rows 121 Impeccable and 49 unslop are the mechanical half of this pass; your eyes are the other half.

---

## A client reply arrives
- **117 Lead Generation Skills** (`reply-handling`) - the reply categories - classify before writing back.
- **115 Sales Skills** (`email-deliverability`) - only for a bounce or spam notice - check the sending setup, not the words.
- **121 Impeccable** - on the page you send them next.
- Local: `/downloads/loop/reply_triage.py`, and the reply clock (hours, not minutes).

## A price question
- **24 $100M Offers** - the offer frame - value before number, one price, never a range.
- **115 Sales Skills** (`offer`, `objection`) - the objection shapes - answer the one they asked.
- **10 Copywriting** - only if the answer goes out in writing to a stranger.
- Lane rule: the price goes once they reply, never in a first cold touch; a converted number is an invented number.

## A proposal or a scoped offer
- **119 GTM Skills** (`offer`, `icp`) - scope, number, deadline, in that order.
- **118 AI Sales Team** (`sales-qualify`) - only if a budget question is open.
- **16 Doc Co-Authoring** and **40 Document Skills** - the document - structure before prose.
- **51 Diagram Design** or **53 PPT Master** - only if it is presented, not read.
- **121 Impeccable** - on the page the proposal links to.

## A presentation or a deck
- **53 PPT Master** - deck structure - one idea per slide.
- **51 Diagram Design** - the one diagram a deck needs.
- **40 Document Skills** - the export, when the deck leaves as a file.

## A CV for a role
- **116 Outbound Kit** (`hiring-radar`) - read the posting for the signal they hire on.
- **39 Tailored Resume Generator** - the tailoring pass.
- **34 Jobs To Be Done** - the outcomes the role is hired for, in their words.
- **111 Tesseract OCR** - only if the posting arrives as an image or a scan.
- **206 job-application-optimizer** - the tailoring pass, facts from his record only.
- **207 resume-ats-optimizer** - the keyword match against the posting, then check its advice against the posting itself.
- **208 Reactive Resume** - only when one record has to emit a version per role.

## A LinkedIn post or a profile change
- **10 Copywriting** - one idea, one proof, one ask.
- **11 Marketing Psychology** - only if the post asks for something.
- **121 Impeccable** - on any image or page the post links to.
- Lane rule: no posting and no DMs from this lane without the client hunt's go-ahead.

## A competition submission (AlphaNova, Devpost)
- **130 Chinchilla** and **136 LoRA** - the vocabulary a reviewer expects around compute-optimal training and cheap adaptation.
- **133 Constitutional AI** - the shape of the rules file we attach.
- **204 kaggle-skill** - the data, notebook and submission side of a Kaggle-hosted competition.
- **205 marimo-notebook** - when the entry has to be re-run by a judge.
- **54 Grill Me** - run our own claim through it before a reviewer does.
- **127-137 papers** - only the one that names the method we actually used.
- Local: `/downloads/loop/alphanova/BACKTEST-CALIBRATION-22DEC.md`.
- Never touch the AlphaNova or Devpost submission pages from this lane.

## A research task or a deep brief
- **26 Deep Research** - question, sources, what would change the answer.
- **104 Firecrawl**, **106 Exa**, **107 Jina Reader**, **105 Tavily** - the fetching layer - one, not all four.
- **85 Firecrawl MCP** or **86 Exa MCP** - only inside an agent loop.
- **80 Context7** - when the question is about a library's current API.
- **32 The Mom Test** - when the research is customer conversations.
- Rule: a finding without a URL is a rumour.

## A page build or a page fix
- **121 Impeccable** - `npx -y impeccable detect <live url>` before calling any page done.
- axe-core (`/downloads/loop/axe-check-url.py`) - the accessibility half, same rule.
- **110 Playwright**, **78 Playwright MCP** or **79 Chrome DevTools MCP** - the screenshot, and proof the page renders.
- **1 Frontend Design**, **2 Canvas Design**, **4 Theme Factory**, **6 Color Expert**, **50 UI/UX Pro Max** - at most two, before writing CSS.
- **49 unslop** - when the page reads AI-generated.
- **18 SEO Audit**, **19 Page CRO**, **20 Claude SEO** - structure and conversion, once the layout is settled.
- **201 seo-audit** (marketingskills) - the second opinion on titles, headings and structured data.
- **235 CrawlSEO** - only for the AI-visibility read, which nothing else here gives.
- **202 landing-page-conversion-audit** - when the page has to convert, not just pass: fix list ordered by expected impact.
- **122 css-doodle** - only a generated background, never over text.
- **123 Spectral.js** - only a palette that mixes like paint.
- **124 Motion** or **125 anime.js** - one, only for a reveal a reader would notice.
- **56 Hyperframes**, **57 Scrollcraft** - scroll-driven motion, when the page is a narrative.
- **138 GSAP** reference only until its licence is read. **140 Canvas UI** reference only, no-resale.
- **174 ui**, **175 web-design** (MengTo/Skills) - when the page needs a pattern we do not have.
- Rule: look at the rendered page yourself. A passing count is not a passing page.

## A video or an edit
- **143 Tegaki** - title cards that write themselves.
- **8 Remotion** - programmatic video, when the edit is templated.
- **62 VoiceStudio** - voice-over, when we need one.
- **171 video-editing**, **172 procedural-film**, **173 media** (MengTo/Skills) - shot structure, transitions, media handling.
- **165 MengTo/Skills** - 3D and motion scenes for a b-roll insert.
- **152 Theatre.js** - keyframed motion for a title sequence.
- **184 Higgsfield** and **185 Kling** - only for a clip of geometry we built ourselves, and the page says it is a render. Never to make a real place look like something it is not.
- **186 plan-to-walkthrough pipeline** - the product shape for a property: plan, fly-through, floor selector, walk inside.
- **187 20sec.video / NYC Agent Pilot** - the gate and the tracking on top of it: a per-prospect link, opens and room dwell logged, so the office sees who is serious before it sends anyone. This is the part that turns a walkthrough into an operation.
- Standard (his): cinematic, voice-over with music, never a plain screen recording, reviewer 9.5 or above.
- Cannot route: 156-159 need GPU compute we do not pay for.

## A dashboard or a BI build

In the order a build actually calls them.
1. **133 Constitutional AI** - write the definition of each number down before the number exists: what counts as money, as a client, as a reply. A dashboard whose definitions are not written is a picture, not a report.
2. **113 Docling**, **114 Marker**, **111 Tesseract OCR** - get the data out of the documents, in that order of preference.
3. **109 DuckDB** - query it when the data is files rather than a warehouse.
4. **179 Reverse API Engineer** - only when the source is a website with no API and its terms allow it.
4b. **233 Pandera** - validate the dataframe before any chart reads it: columns, types, ranges, fail loudly.
5. **189 Chart.js** first, **190 Apache ECharts** only when the data is big or the interaction matters, **191 uPlot** for a time series with thousands of points. Pick one, not three.
- **203 mcp-server-chart** (AntV) - only when the chart has to be produced inside an analysis loop, self-hosted.
6. **121 Impeccable** and axe - the same page gates as any page.
7. **53 PPT Master** if it has to leave as a deck; **51 Diagram Design** for the one diagram a report needs.
8. **161 EvilCharts** only on a product screen, and its repo link is still gated, so treat it as a name.
9. **187 20sec.video pattern** for the event data behind it: a per-prospect link with opens and dwell logged.
Rules: the page reads a data file and never carries a number typed by hand; a zero shows as zero; no send count without the bounce count and the reply count in the same line.

## A cold email or a first touch
- **116 Outbound Kit** (`lead-hunter`, `icp-radar`) - pick the business before writing a word.
- **117 Lead Generation Skills** (`lead-scoring`, `cold-email`) - the scoring rule and the first-touch shape.
- **188 client-room-skill** - the adversarial step our queue does not have: a teardown agent that kills weak, closed or stale leads, three judges scoring who can pay, and a secret vote on the top three. Run it before writing openers, never instead of checking the lead ourselves.
- **10 Copywriting** and **23 StoryBrand Messaging** - one problem, one proof, one ask.
- **199 cold-email** (marketingskills) - the first-touch and follow-up shapes; draft with it, then **200 copy-editing** as the hostile pass.
- **11 Marketing Psychology** - only if the first line is doing the work.
- **24 $100M Offers** - the offer frame, not the price.
- **119 GTM Skills** - the playbook when the segment is new.
- **178 client-acquisition ranking** - the channel mix check before writing: it names the three methods we never use (referrals, inbound community, a personalised Loom) and the one we lean on too hard (cold email alone).
- **120 Claude Outreach** (`outreach-icp`, `outreach-offer`) - prompt text only; sending needs an Emelia account we do not have.
- Hard rules, every time: HUNT-APPROVED in the lane file before any cold send; cap 3-5 a day from the address, whoever sends; one send then a full minute; a first touch ends with one easy question, never with words that teach the person how to decline; cold outreach sends from his Gmail unless he changes it, the5vs threads stay in the the5vs address, and applications follow the 17 Dec rule (his Gmail to continue one, the5vs for a new one); no price in a first touch.

## A demo or a prototype build
- **121 Impeccable** - gate before showing it.
- **165 MengTo/Skills** and **166-170** its five named scenes - start from a skill file, not a blank page.
- **148 Three.js** or **153 React Three Fiber** - only when the demo is genuinely 3D.
- **181 system-atlas** - a 3D map of how a client's work actually flows; the strongest sales asset in the library for a first meeting.
- **186 plan-to-walkthrough pipeline** - when the client has a plan drawing and no 3D: the sequence that turns it into a page a buyer walks.
- **193 Pannellum** with its own hotspot and tour plugins (**198**) - the photographic panorama tour: the office's own 360 stills, hotspots between rooms, no server.
- **196 Squoosh CLI** - compress the stills before they go on the page; a tour that takes ten seconds to open is not a tour.
- **197 sharp** - generate the tile pyramid when a tour is big enough to need one. **194 Marzipano** only when the tour is big enough that Pannellum stutters on a phone. This is the lane's current shape: photographic tour plus a presentation layer, not a rendered model.
- **182 dream-loop**, **183 pretext** - hero visuals only, and only when the page can carry a strong effect without dating.
- **45 Webapp Testing** - drive the demo before you show it.
- **1**, **2**, **4**, **6** - at most two taste items, or it looks like a kit.

## An automation build

In the order a build actually calls them.
1. **133 Constitutional AI** - the rule goes down in writing first: what the automation is allowed to do, and what it must stop and ask about.
2. Decide where it runs: a script plus a wake schedule for our own loops (free, no server), **192 Activepieces** only when someone who does not read code will edit the workflow.
3. **179 Reverse API Engineer** when the system it must reach has no API; **120 Claude Outreach** only for prompt text, never for sending.
4. **116 Outbound Kit** and **117 Lead Generation Skills** to pick and score what it acts on; **188 client-room-skill** for the teardown-and-vote before anything is written.
5. **187 20sec.video pattern** to capture what happened: per-target link, opens and dwell, so the loop can be measured instead of assumed.
6. Guards, before it acts: HUNT-APPROVED before any cold send, cap 3-5 a day from the address, one send per minute, no money, no delete, no message to a person without a human reading it.
7. Prove it: run it once on real work and report the output, not the log.

## Admin, reporting, a retro
- **133 Constitutional AI** - the shape of any rules file or standing instruction we write.
- **112 Penpot** - only if a report needs a diagram markdown cannot draw.
- **63 Google Workspace CLI** - only if the report must land in a Google file.
- **176 workflow** (MengTo/Skills) - when the admin is a repeated sequence worth writing down.
- Rule: a finding without a URL is a rumour; mark anything held without a link UNVERIFIED.

## Building an agent or a skill
- **165 MengTo/Skills**, **175 web-design**, **176 workflow** - the skill-file format agents read before they build.
- **135 ReAct** - the reason-and-act loop under every agent we build.
- **134 RAG** - when the agent must answer from documents.
- **149 Pixelcore**, **150 Anatomy** - only for art or illustration agents.
- **180 Hermes Agent** - the second runtime that can host a skill-driven agent with a model you supply; read its LICENSE before building on it (MIT text, but GitHub reports NOASSERTION).

---

## The eight personas, 23 Dec 2026
Six of the eight frameworks are routed, two are parked; the index row says which and why.
- **212 Hormozi lead magnet** - client hunt: the free artefact that goes before any price talk.
- **213 Vaynerchuk content model** - LinkedIn: one pillar cut into native posts, not one post repeated.
- **214 Godin smallest viable audience** - client hunt and offers: decide who is not in the list.
- **215 Brunson hook, story, offer** - every single page or email, in that order.
- **216 Kennedy direct response** - cold email and reply kits: structure first, problem-agitate-solve.
- **217 Cardone follow-up** - client hunt: five touches with a different reason each, stop on a clear no.
- Parked: **218 Belfort** (voice only), **219 Robbins** (vocabulary, not steps).

## A property tour or a 3D walkthrough (from 23 Dec 2026)
The real estate lane moved to a photographic panorama tour on 23 Dec, and the floor-plan work came after it. In the order a tour is actually built:
1. **225 OpenStitching** - stitch the phone's overlapping shots into one equirectangular image, before anything else.
2. **196 Squoosh CLI** then **197 sharp** - weight, then tiles. A 2.4 MB page is already too heavy on mobile data.
3. **193 Pannellum** with **198 its plugins** - the tour itself: one scene per room, a hotspot between them. **195 Photo Sphere Viewer** only if the tour needs compass, video or stereo; **194 Marzipano** only when the images are large enough that Pannellum stutters on a phone.
4. **230 avir** - only if a tile needs resizing that sharp does not already do.
5. When there is a plan and no building: **209 planTo3D** or **210 floorplan-to-3d** for the model, **223 blueprint-js** or **231 threejs-sims-house-builder** for "pick a floor and walk in", **220 pascalorg/editor** when the plan has to be edited rather than just viewed.
6. **221 skills-for-architects** - read before any of the above on a real project; it is the only skill set here written for architecture.
7. Not yet: **222 openhouse-3d** and **228 Brush** are the two that could remove the capture step, and neither has been tested on a real listing. **226 SuperSplat** and **227 gsplat** wait on a GPU we do not have; **224 FloorplanTransformation** and **229 Upscayl** are parked with their reasons in the index.
8. The same page gates as any page: **121 Impeccable**, axe (**232 mcp-accessibility-scanner** is the in-loop version), and the screenshot before it is called done.

## A venue, hall, seat map or stage (from 23 Dec 2026)
- **venue-3d** (`skills/venue-3d/SKILL.md`, in this repo) - read it first. One config drives the 2D seat map, the three.js hall and the Blender stills; it also carries the verified free 3D and image toolchain, the measured quotas and the licences, so nothing here is researched twice.
- **venuekit** (MIT npm, v0.15.0) and **@wix/seating-3d-viewer** (MIT npm) - the config schema and the "plan owns the data, model owns only geometry" split. Adopt them; do not invent a venue model.
- Fill rooms from CC0 libraries first (Poly Haven, Quaternius, Poly Pizza). Generated furniture is the slow path and the weaker one.
- **193 Pannellum** or **195 Photo Sphere Viewer** - only for a photographic tour of a hall, never for a seat map.
- **223 blueprint-js** or **231 threejs-sims-house-builder** - reference code for a walkable interior.
- Same page gates as any page: **121 Impeccable**, axe, and a phone-width screenshot before it is called done.

## A 360 tour, from the image to the page (added 24 Dec 2026)
The methods live in INDEX.md section X. In the order a tour is built:
1. **Get the image as one equirectangular file at 2:1** - shoot it on the phone's own panorama mode, or render it (**242** BlenderNation method, **243** the video walkthrough).
2. **If it is rendered, finish the look first** - **244** iMeshh's lighting and materials pass; a render that looks synthetic loses the buyer before the tour loads.
3. **If it came from several phone shots, stitch** - **225 OpenStitching**.
4. **Cut the weight** - **196 Squoosh CLI**, then **197 sharp** for tiles.
5. **View it** - **239** Pannellum's tutorial for one room, **194** Marzipano with **198** its plugins for several rooms with hotspots, **245** PSV's tour plugin when the transitions have to feel designed, **238** the three.js example when we need camera and hotspot control, **241** egjs-view360 when the tour lives inside an app.
6. **When one panorama is too big to load whole** - **247** Pannellum's multires utilities build the cube tiles it streams; **197** sharp does the same job if we are already in Node.
7. **Before choosing a viewer** - **251** and **252** are written comparisons: orientation, not measurement. **246** is the only written account of Marzipano's scene model, and Marzipano is archived, which matters if a client expects fixes.
8. **Building the room rather than shooting it** - **253** or **254** for the interior, then **242** for the 360 render, then **244** for the light.
9. Parked: **249** Spacery (free to try, hosting from 5 USD a month), **248** andarama and **250** Tourbine (both alive, both tiny, copyleft).
10. Never show the 2:1 image flat: a flat 360 image bows glazing into an arch. The viewer is the thing that makes it a room.
11. Parked, read-only: **240** simple-marzipano-viewer, no licence, last push 2018.

## Picking a coding agent, an MCP server or an editor (added 24 Dec 2026)
1. **A coding agent in the terminal** - **260** Claude Code where a plan already exists; **261** Codex and **262** Gemini CLI are free to install and each carries a free tier; **263** opencode when the model has to be switched mid-task; **264** Aider when every change should land as its own git commit; **265** goose when the work is MCP-shaped rather than code-shaped.
2. **Before installing any of them** - these are CLIs on a machine, not a connected account. Nothing in this library installs one, and nothing here is signed up for.
3. **An MCP server for a service we already use** - **269** Sentry, **270** Linear, **271** Atlassian, **272** Slack, **273** Vercel and **276** PostHog each need an account; **274** AWS needs credentials; **275** Microsoft Learn and **277** shadcn/ui need nothing at all.
4. **Read a server before granting it** - **272** Slack's token is the widest credential in this block, a whole workspace's message history; **278** Serena's licence is custom and must be read; the reference servers are **81**, already parked as educational rather than production.
5. **Editors** - **279** VS Code and **280** Zed are where the agents above plug in. Both are free to use; neither is cleanly open source.
6. **Skills and plugins** - **255** is the eleven-plugin set for Claude Code, **256** find-skills searches the skill registry, **257** agent-browser drives a browser, **258** is Anthropic's own skill set.
7. **Parked in this block** - **259** Supabase Postgres skills (licence not read), **266-268** and **281-282** (paid).

## Which model or router to reach for (added 24 Dec 2026)
1. **Free, no card, from Egypt** - **285** Gemini first: a real free tier, Egypt on its available-regions list, and the key that already runs the voice demos. **290** OpenRouter when we need a model we hold no key for (free models, 50 requests a day).
2. **Any key we do hold** - put **291** LiteLLM or **292** Portkey in front of it, so spend and keys stay visible per lane instead of scattered across scripts.
3. **No key at all, and the data cannot leave the machine** - **286** Llama's weights on hardware we control. No account, no card, no country.
4. **Card required, so parked** - **283** Claude API, **284** GPT API, **288** DeepSeek, **289** Mistral, and **287** Qwen whose free quota is unverified. Nothing here is bought before profit.
5. **Never quote a price from this page** - every figure is dated 24 Dec 2026; read the model's own pricing page the day it matters, and remember a converted number is an invented number.
6. **Browsing before installing** - **294** MCP Registry to see who publishes a server, **295** and **298** the two Claude marketplaces, **296** skills.sh, **297** the SKILL.md standard, **299** Gemini CLI extensions, **293** Matt Pocock's engineering skills.

## Parked, not removed
Every row not named above is listed in PARKED.md with one line saying why it is not routed today. Nothing is removed: a parked row is still in the library and comes back the moment a task needs it. See the fallback rule at the top.
