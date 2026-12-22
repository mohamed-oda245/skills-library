# Routing: which library rows a task pulls

Read this before starting any task. Find the task type, pull the rows it names, apply the one line beside each. A lane that has not named the rows it routed is visibly skipping this step.

Rules: a row is pulled only if it changes what you do in this task. Two or three rows that fit beat ten that might. If nothing here fits, say so in one line and carry on: an empty route is a real answer.

---

## A client reply arrives
- **Row 117 Lead Generation Skills** (`reply-handling`) - the reply categories we triage on - classify the reply before writing anything back.
- **Row 115 Sales Skills** (`email-deliverability`) - only if the reply came back as a bounce or a spam notice - check the sending setup, not the words.
- **Row 121 Impeccable** - not for the email; for the page you send them next.
- Local: `/downloads/loop/reply_triage.py` and the reply clock (hours, not minutes).

## A price question
- **Row 115 Sales Skills** (`pricing`-adjacent skills: `offer`, `objection`) - the shape of a price answer - quote the published number, never a range we invented.
- Lane rule (not a row): the price goes once they reply, never in a first cold touch; a converted number is an invented number.
- Nothing else in the library answers a price question. Do not route a design or motion row here.

## A proposal or a scoped offer
- **Row 119 GTM Skills** (211 playbooks, `offer`, `icp`) - the offer structure - write the scope, the number and the deadline in that order.
- **Row 118 AI Sales Team** (`sales-qualify`, BANT/MEDDIC) - only if the deal has a budget question open - qualify before scoping.
- **Row 121 Impeccable** - on the page the proposal links to.

## A CV for a role
- **Row 116 Outbound Kit** (`hiring-radar`) - read the posting for the signal the employer actually hires on - lead the CV with that.
- **Row 111 Tesseract OCR** - if the posting or the JD arrives as an image or a scanned PDF - get the text out first.
- Nothing in the library writes a CV. Do not route a page or motion row here.

## A LinkedIn post or a profile change
- **Row 115 Sales Skills** (`linkedin`/`content` skills where present) - post structure - one idea, one proof, one ask.
- **Row 121 Impeccable** - on any image or page the post links to.
- Lane rule: no posting and no DMs from this lane without the client hunt's go-ahead.

## A competition submission (AlphaNova, Devpost)
- **Row 130 Chinchilla** and **Row 136 LoRA** - the vocabulary a reviewer expects around compute-optimal training and cheap adaptation - use it to frame our 11.6x work, not as decoration.
- **Row 133 Constitutional AI** - the shape of the rules file we attach - short written principles.
- **Row 127-137 papers** otherwise - only the one that names the method we actually used.
- Local: `/downloads/loop/alphanova/BACKTEST-CALIBRATION-22DEC.md` for the measurement language.
- Never touch the AlphaNova or Devpost submission pages themselves from this lane.

## A page build or a page fix
- **Row 121 Impeccable** - run `npx -y impeccable detect <live url>` before calling any page done.
- axe-core (`/downloads/loop/axe-check-url.py`) - same rule, accessibility half.
- **Row 122 css-doodle** - only if the page needs a generated background - never as decoration over text.
- **Row 123 Spectral.js** - only if the page needs a palette that mixes like paint.
- **Row 124 Motion** or **Row 125 anime.js** - one of them, only for a reveal or a transition a reader would notice.
- **Row 140 Canvas UI / Row 138 GSAP** - reference only; Canvas UI cannot ship (no-resale), GSAP licence needs reading first.
- Rule: look at the rendered page yourself. A passing count is not a passing page.

## A video or an edit
- **Row 143 Tegaki** - Arabic or English title cards that write themselves - the cheapest upgrade from a screen recording.
- **Row 171 video-editing** and **Row 172 procedural-film** (MengTo/Skills) - shot structure and transitions - read the SKILL.md before cutting.
- **Row 165 MengTo/Skills** overall - 3D and motion scenes for a b-roll insert.
- **Row 152 Theatre.js** - keyframed motion for a title sequence.
- Standard (his): cinematic, voice-over with music, never a plain screen recording, reviewer 9.5 or above.
- Cannot route here: 156-159 (ComfyUI, Wan, Hunyuan, LTX) need GPU compute we do not pay for.

## A dashboard or a data job
- **Row 113 Docling** - PDFs, DOCX and slides into structured tables before anything is charted.
- **Row 114 Marker** - PDF to markdown when the tables must survive.
- **Row 111 Tesseract OCR** - scanned pages only.
- **Row 161 EvilCharts** - chart layer for a product screen (repo link still gated, so treat as a name, not a tool).
- Rule: a number on a dashboard is quoted in the currency we measured it in.

## A cold email or a first touch
- **Row 116 Outbound Kit** (`lead-hunter`, `icp-radar`) - pick the business before writing a word.
- **Row 117 Lead Generation Skills** (`lead-scoring`, `cold-email`) - the scoring rule and the first-touch shape.
- **Row 120 Claude Outreach** (`outreach-icp`, `outreach-offer`) - prompt text only; the sending half needs an Emelia account we do not have.
- **Row 119 GTM Skills** - the playbook when the segment is new to us.
- Lane rules: no price in a first touch, cap 3-5 cold sends a day from the address, one send per minute, and first touches belong to the client hunt.

## A demo or a prototype build
- **Row 121 Impeccable** - gate before showing it.
- **Row 165-176 MengTo/Skills** - 3D scenes, UI and web-design skills - start from a skill file rather than a blank page.
- **Row 148 Three.js** / **Row 153 React Three Fiber** - only when the demo is genuinely 3D.
- **Row 139-151** taste items - pick at most two; more than two and it looks like a kit.

## Admin, reporting, a retro
- **Row 133 Constitutional AI** - the shape of any rules file or standing instruction we write.
- **Row 112 Penpot** - only if a report needs a diagram we cannot draw in markdown.
- Rule: a finding without a URL is a rumour; mark anything held without a link UNVERIFIED.

## Building an agent or a skill
- **Row 165 MengTo/Skills** and **Row 175 web-design**, **Row 176 workflow** - the skill-file format agents read before they build.
- **Row 135 ReAct** - reason-and-act loop - the pattern under every agent we build.
- **Row 134 RAG** - when the agent must answer from documents.
- **Row 149 Pixelcore**, **Row 150 Anatomy** - only for art or illustration agents.

---

## What routes nowhere

Everything not named above. That is most of rows 1-114 (the 12 Dec carousel, the earlier posts, MCP servers, agent frameworks, research tooling) plus 141-142, 144-147, 144-151 visual-asset libraries, 154-155, 160-164, 166-170, 173-174. Reasons, in groups: no lane we run needs them yet; they need a paid account or a GPU; their licence blocks shipping; or they duplicate something already routed.

Counts are kept in the report, not here, so this file stays short enough to read.
