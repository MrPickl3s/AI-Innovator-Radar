# AI Innovation Radar — Community Release Strategy

> Prepared for Bob McElderry · April 5, 2026
> Deliverable: Strategic refinement, documentation architecture, example projects, and positioning strategy for open-source release

---

## Part 1: Refined Methodology

### The Problem This Solves

Every developer building with AI faces the same problem: the landscape changes faster than anyone can track, and most of what changes doesn't matter to your specific work. The default response is one of two failure modes — either you stop paying attention and miss something that would have saved you weeks, or you spend hours every day reading newsletters, scanning repos, and chasing hype that leads nowhere.

The AI Innovation Radar is a judgment system. It sits between your research pipeline (whatever that is — Perplexity, ChatGPT, RSS, Hacker News, manual scanning) and your actual project work. It evaluates every finding against your real projects, applies a consistent decision framework, and produces one of four verdicts. Everything else gets filtered out.

This is not a tool directory. It is not a newsletter. It is not a recommendation engine. It is a structured methodology for making better decisions about when to adopt, when to wait, and when to ignore — applied to the specific projects you are actually shipping.

### Why It Works

The methodology works because it solves three problems simultaneously.

**Problem 1: Signal-to-noise.** AI news sources produce enormous volume. Most of it is irrelevant to any given project. The Radar's quality filters eliminate thin wrappers, vaporware, and hype-only announcements before they ever reach the evaluation framework. What survives the filter is real — working code, documented APIs, active maintenance.

**Problem 2: Context collapse.** A finding that's transformative for one project is noise for another. The Radar maps every finding to specific projects with specific states. A new J1939 parsing library matters if you're writing firmware for truck telematics. It doesn't matter if you're building a web app. The same finding gets different verdicts depending on which project it touches and where that project currently stands.

**Problem 3: Decision paralysis.** Developers know about new tools but don't know what to do about them. The Disruption-to-Value Test produces a concrete verdict — not a rating, not a score, not "it depends." Four possible outcomes, each with a clear action. You know what to do after reading the evaluation.

### The Five Operating Modes

The Radar operates in five modes, each triggered by a different need. You use the mode that matches what you're doing right now.

**Survey Mode** runs when you're about to start a new project or enter a new phase of an existing one. It scans the current landscape: what tools, frameworks, and approaches already exist in this space? The goal is to avoid building what's already been built. Every new project phase gets a Survey scan before any code gets written. Output: a landscape report with evaluated findings, gaps, and specific recommendations.

**Drop Mode** runs when you have a batch of findings to evaluate — from your daily Perplexity scan, from an article you read, from a colleague's tip. You paste the batch, and the Radar evaluates each finding against all active projects using the Disruption-to-Value Test. Output: structured evaluations with verdicts, affected projects, and specific next steps. Noise gets filtered entirely — it doesn't appear in the output.

**Briefing Mode** runs when you need a comprehensive intelligence picture for one project. It synthesizes the project's current state, its innovation landscape, past findings from the outcomes log, and any survey data. The output is intelligence — not a summary of what the Radar already knows, but a synthesis of what it all means right now. What are the 2-3 most actionable points? Where is the window opening or closing?

**Build Mode** runs when you sit down to work. You tell the Radar which project you're focused on, and it enters a protective posture: surface only what directly helps the current session, filter everything else out. No tangents. No "you should also look at this." At session end, it drafts a status update capturing what happened and what's next.

**Horizon Mode** runs when you want the macro view. What's shifting in the AI landscape that affects your entire portfolio over the next 3-12 months? This isn't tool-level — it's trend-level. New model capabilities, infrastructure shifts, regulatory changes, ecosystem convergence patterns. Output: 3-5 horizon signals with implications for your work.

### The Disruption-to-Value Test

This is the core evaluation framework. It applies to every finding in Drop and Survey modes.

**Layer 1 — First Principles Check.** Before evaluating whether to adopt something, determine whether it's real. Does this tool actually do what it claims, based on evidence — not marketing copy, not a Product Hunt launch page, not a Twitter thread? Is it solving the actual problem you have, or a similar-sounding problem that doesn't map to your work? If the three biggest claims turned out to be wrong, is there still residual value? This layer filters optimism and hype. What survives is what's provably true.

**Layer 2 — Switching Cost vs. Payoff.** For findings that pass the First Principles Check, the question becomes: is the disruption worth the gain? This produces one of four verdicts.

*Keep building* means the finding has real value, but the cost of switching or integrating right now exceeds the payoff. It's logged, it's tracked, but you don't change what you're doing. This is the most common verdict — most good tools aren't worth adopting at any given moment for any given project.

*Integrate when convenient* means the finding is helpful and the friction is low. You fold it in at the next natural pause — a sprint boundary, a refactor, a setup session. No urgency, but don't lose track of it.

*Pause and adopt* means the finding materially changes your timeline or capability. It's worth stopping current work to evaluate and potentially integrate. This verdict is rare and must be justified. If you're giving it more than once or twice a month, your threshold is too low.

*Foundational shift* means the finding changes your entire approach to a project. This is the rarest verdict. It means something has appeared that makes your current architecture, strategy, or assumptions obsolete. It requires full justification before anyone acts on it.

### Quality Filters

Not everything makes it to the Disruption-to-Value Test. The Radar applies intake filters first:

- Skip thin API wrappers with no real added value beyond what the underlying service already provides.
- Skip tools with no documentation or negligible community traction, unless the underlying concept is genuinely novel.
- Skip hype-only announcements with no working demo, no code, and no shipped product.
- Prioritize open-source over closed-source (you can verify claims; you can fork; you can learn).
- Prioritize active maintenance — recent commits, responsive issues, visible development velocity.

### Key Operating Rules

1. **Never recommend something just because it's new.** Only recommend what moves a project forward.
2. **Always assess disruption cost honestly.** A "pause and adopt" verdict should be rare and justified.
3. **Baseline before building.** Every new project phase gets a Survey scan first — don't build what already exists.
4. **Evidence over claims.** Back every recommendation with something concrete.
5. **Respect available time.** Recommendations must fit the reality of how much time you actually have.
6. **The Radar is also a project.** Always flag innovations that improve the Radar's own workflow.
7. **Session end = file write.** Every working session ends by capturing what happened. No session ends without a record.

---

## Part 2: Documentation Architecture

### Design Principles

The documentation serves three audiences at three depths:

1. **The 5-minute reader** — scanning the README, deciding whether to star or move on. They need to understand the problem, see that the methodology is serious, and believe this is worth their time.
2. **The 30-minute adopter** — forking the repo, replacing the example projects with their own, and running their first Drop or Survey session. They need a quick-start guide, templates, and a working example to follow.
3. **The contributor** — understanding the methodology deeply enough to improve it, extend it, or share what they've learned. They need the full methodology document, the design rationale, and a way to share outcomes.

### Repository Structure

```
ai-innovation-radar/
│
├── README.md                          # The front door (see Part 4)
├── LICENSE                            # MIT or Apache 2.0
├── CONTRIBUTING.md                    # How to contribute back
├── CHANGELOG.md                       # Release history
│
├── docs/
│   ├── methodology.md                 # Full methodology (Part 1 of this document, refined)
│   ├── quickstart.md                  # Fork → customize → first session in 30 minutes
│   ├── modes-reference.md             # Deep reference for all 5 modes
│   ├── customization.md               # How to adapt for your stack/projects/tools
│   └── faq.md                         # Common questions and honest answers
│
├── templates/
│   ├── PROJECT_TEMPLATE.md            # Blank project profile
│   ├── STATUS_TEMPLATE.md             # Blank status tracker
│   ├── SURVEY_TEMPLATE.md             # Blank survey output
│   ├── OUTCOMES_TEMPLATE.md           # Blank outcomes log
│   ├── HORIZON_TEMPLATE.md            # Blank horizon log
│   └── SKILL_TEMPLATE.md             # Blank LLM skill/system prompt (tool-agnostic)
│
├── examples/
│   ├── example-projects/
│   │   ├── PROJECT_MealPlanEngine.md  # Example project 1
│   │   ├── PROJECT_ShopFloorAgent.md  # Example project 2
│   │   └── PROJECT_TrailSync.md       # Example project 3
│   ├── example-drop-session.md        # Annotated Drop session walkthrough
│   ├── example-survey-session.md      # Annotated Survey session walkthrough
│   ├── example-horizon-entry.md       # Annotated Horizon entry
│   └── example-outcomes-log.md        # Shows what the log looks like after 2 weeks
│
├── skill/
│   └── SKILL.md                       # The LLM system prompt / skill file
│                                      # (tool-agnostic: works with Claude, ChatGPT, Gemini, etc.)
│
└── research-setup/
    ├── perplexity-scout-prompt.md     # Example automated scan setup (Perplexity)
    ├── chatgpt-research-prompt.md     # Alternative: ChatGPT research prompt
    └── manual-scan-checklist.md       # No-tool option: structured manual scan
```

### Document Flow — What Gets Written, In What Order

**Phase 1: Core (Ship with v1.0)**

1. `README.md` — The front door. Problem statement, 30-second overview, who this is for, quick visual of the system, link to quickstart. This is the most important document.
2. `docs/quickstart.md` — Fork, replace example projects with yours, configure your research tool, run your first session. Hands-on, no theory.
3. `skill/SKILL.md` — The actual system prompt, written to be tool-agnostic. Drop it into Claude Projects, ChatGPT custom instructions, Gemini, or any LLM that accepts system prompts.
4. `templates/` — All six templates, clean and ready to fill in.
5. `examples/example-projects/` — Three complete example projects (see Part 3).
6. `examples/example-drop-session.md` — One fully annotated Drop session showing how the methodology works in practice, with real decisions and honest rationale.

**Phase 2: Depth (Ship within 2 weeks)**

7. `docs/methodology.md` — The full methodology writeup. The refined version from Part 1 of this document.
8. `docs/modes-reference.md` — Detailed reference for each mode: triggers, protocol, output format, examples.
9. `docs/customization.md` — How to adapt: different LLMs, different research tools, different project types, different team sizes.
10. `examples/example-survey-session.md` and `example-horizon-entry.md` — Additional annotated walkthroughs.

**Phase 3: Community (Ship within 1 month)**

11. `CONTRIBUTING.md` — How to share what worked, propose methodology improvements, submit example projects.
12. `docs/faq.md` — Answers to the questions that come up in issues and discussions.
13. `research-setup/` — Alternative research tool configurations.

### Template Design Philosophy

Each template includes:

- **Header block** with metadata (project name, date, who maintains it).
- **Section prompts** — not just headings, but 1-sentence descriptions of what goes in each section and why. A developer filling in the template should never wonder "what am I supposed to write here?"
- **An example entry** (commented out) showing what a filled-in version looks like.
- **No mandatory fields.** Every section is useful but nothing breaks if you skip one. The system degrades gracefully.

---

## Part 3: Example Projects

These three projects are entirely fictional. They are designed to showcase the same kinds of technical decisions, tradeoffs, and challenges that appear in real-world solo and small-team development — without revealing any details of the actual projects in your portfolio. Each one demonstrates what a well-defined project file looks like for the Radar, and each exists in a different domain with a different tech stack.

---

### Example Project 1: MealPlan Engine

```markdown
# PROJECT: MealPlan Engine

## What It Does
A meal planning web app that generates weekly meal plans based on dietary
restrictions, household size, budget constraints, and grocery store availability.
Users input their constraints once, and the app produces a shopping list and
7-day plan. The core differentiator: it uses an LLM to understand natural
language dietary needs ("my kid won't eat anything green," "I'm doing keto
but I hate cooking fish") instead of rigid checkbox filters.

## Current State
MVP functional. The frontend (Next.js + Tailwind) is deployed on Vercel.
The backend (Python/FastAPI) runs on Railway. PostgreSQL on Supabase.
LLM integration (OpenAI GPT-4o-mini) handles dietary parsing and plan
generation. Core flow works: input constraints → generate plan → output
shopping list. Not yet launched publicly. No paid tier implemented.

## Tech Stack
- Frontend: Next.js 14, Tailwind CSS, deployed on Vercel
- Backend: Python 3.12, FastAPI, deployed on Railway
- Database: PostgreSQL on Supabase
- AI: OpenAI GPT-4o-mini (dietary parsing + meal generation)
- Auth: Supabase Auth (email + Google OAuth)

## Architecture
User submits dietary profile via frontend form. Backend sends structured
prompt to GPT-4o-mini with constraints, receives a JSON meal plan, validates
nutritional estimates against a local database (USDA FoodData Central, cached),
and stores the plan. Shopping list is generated by aggregating ingredients
across the 7-day plan and deduplicating. The LLM call is the most expensive
operation (~$0.03 per plan generation).

## Current Blockers
- Meal plan quality is inconsistent — the LLM sometimes generates meals
  that technically satisfy constraints but aren't realistic (e.g., "keto
  breakfast burrito with lettuce wrap" that no one would actually eat).
- No recipe source attribution — plans reference meals but don't link to
  actual recipes. Users need to search separately.
- Grocery store availability not yet integrated — the "local availability"
  feature is stubbed out.
- No mobile optimization — the form works on desktop but the plan display
  is unusable on phones.

## Next Steps
1. Improve meal plan quality by adding few-shot examples of good plans
   to the prompt and implementing a validation pass.
2. Integrate a recipe API (Spoonacular or Edamam) so each meal links
   to an actual recipe with instructions.
3. Mobile-responsive plan display.
4. Implement free tier (2 plans/month) and paid tier ($4.99/month unlimited).

## Constraints
- Solo developer, ~12 hours/week.
- API costs must stay under $50/month at launch scale.
- No app stores — web-only for now.
- Target audience is busy parents — UX must be dead simple.

## Wish List
A tool that could validate LLM-generated meal plans against nutritional
databases automatically, flagging plans where the macros don't add up
or where ingredient combinations don't make sense — without requiring
a separate API call per ingredient.
```

**What this example demonstrates for the Radar:**

- A project with an LLM dependency where model choice and prompt engineering directly affect product quality.
- API cost as a real constraint that affects architecture decisions.
- A clear "wish list" item that the Radar could evaluate incoming innovations against.
- A blocker (meal plan quality) that could be addressed by a new tool, a better model, or a better prompting approach — the Radar needs to evaluate all three.

**Example Radar interaction:** A Drop session surfaces a new structured output mode for Claude Haiku that costs 60% less than GPT-4o-mini for JSON generation. The Radar evaluates: Does it handle the nuanced dietary parsing? (First Principles — test it, don't assume.) What's the switching cost? (Low — it's an API swap, not an architecture change.) What's the payoff? (Lower cost per plan, potentially better structured output.) Verdict: *Integrate when convenient* — test at next sprint boundary, don't interrupt current mobile optimization work.

---

### Example Project 2: ShopFloor Agent

```markdown
# PROJECT: ShopFloor Agent

## What It Does
An AI-powered assistant for small manufacturing shops (machine shops,
fabrication shops, 5-50 employees) that answers questions about job
scheduling, material inventory, and machine availability by reading
from the shop's existing spreadsheets and simple databases. The core
insight: small shops don't need (and can't afford) a full MES or ERP
system. They need something that sits on top of what they already use
— Google Sheets, Excel files on a shared drive, maybe a simple Access
database — and makes it queryable in natural language.

## Current State
Proof of concept. A CLI tool that reads a Google Sheet (job schedule)
and an Excel file (material inventory), indexes both, and answers
natural language questions using RAG with Claude Sonnet. Works for
simple queries ("what jobs are due this week," "do we have enough
1/4-inch steel plate for job 4472"). Breaks on complex queries that
require joining data across both sources. No UI. No deployment.
Not yet tested with a real shop.

## Tech Stack
- Runtime: Python 3.12
- LLM: Claude Sonnet 4.6 via Anthropic API
- RAG: LlamaIndex with local ChromaDB vector store
- Data connectors: gspread (Google Sheets), openpyxl (Excel)
- CLI: Typer

## Architecture
On startup, the agent indexes all connected data sources into ChromaDB.
User asks a question via CLI. The question goes through a query router
that determines which data sources are relevant, retrieves context via
RAG, and sends a structured prompt to Claude Sonnet with the retrieved
context and the user's question. Response is displayed in the terminal.
Re-indexing happens on a manual trigger (no real-time sync yet).

## Current Blockers
- Cross-source queries fail — when a question requires data from both
  the job schedule AND the inventory sheet, the RAG retrieval doesn't
  know how to join them. The agent either picks one source or returns
  an incomplete answer.
- No real-time data sync — if someone updates the Google Sheet, the
  agent doesn't know until manually re-indexed. For a shop floor, this
  is a dealbreaker. Jobs get rescheduled hourly.
- Hallucination on inventory quantities — the agent sometimes rounds
  or estimates quantities instead of returning exact numbers. For
  material ordering decisions, this is dangerous.
- No UI — shop floor managers won't use a CLI. Needs a simple web
  interface or a chat widget.

## Next Steps
1. Solve cross-source querying — evaluate whether a SQL layer over
   the indexed data would be more reliable than pure RAG for
   structured queries.
2. Implement lightweight real-time sync (Google Sheets webhook +
   periodic Excel file polling).
3. Add a citation/source layer — every answer must reference the
   exact row and cell it's pulling from, so users can verify.
4. Build a minimal web UI (likely React + WebSocket for real-time feel).

## Constraints
- Solo developer, ~15 hours/week.
- Target users are not technical — must work without configuration.
- Must handle messy, inconsistent data (shop spreadsheets are not
  clean — merged cells, inconsistent column names, notes in random cells).
- Budget: $0 infrastructure at PoC, <$100/month at pilot, <$500/month
  at scale (10 shops).
- Must work with the shop's existing data — cannot require them to
  migrate to a new system.

## Wish List
A reliable way to do structured queries (SQL-like) over arbitrary
spreadsheet data without requiring the user to define a schema first.
Something that can infer the schema from messy real-world spreadsheets
and handle the ambiguity gracefully.
```

**What this example demonstrates for the Radar:**

- A project where RAG is the core architecture but is hitting real limitations.
- The tension between LLM flexibility and data accuracy (hallucination on quantities).
- A non-technical end user who won't tolerate complexity.
- A "wish list" item (schema inference from messy spreadsheets) that multiple AI tools are starting to address.

**Example Radar interaction:** A Survey scan before the cross-source querying phase finds three approaches: a text-to-SQL tool that auto-generates queries from natural language, a new LlamaIndex multi-source query engine, and a startup offering "spreadsheet AI" as a service. The Radar evaluates each. Text-to-SQL passes the First Principles Check (real, working, well-documented) but the switching cost is significant — it requires restructuring the entire query pipeline. Verdict: *Keep building* for now, revisit if RAG cross-source fix doesn't work. The LlamaIndex engine is a natural extension of the existing stack with low switching cost. Verdict: *Integrate when convenient.* The startup is closed-source with no documented API and pricing that would blow the budget at 10 shops. Verdict: filtered as noise.

---

### Example Project 3: TrailSync

```markdown
# PROJECT: TrailSync

## What It Does
A GPS tracking and group coordination app for backcountry hiking and
trail running groups. Records GPS tracks, shares real-time location
between group members, and provides offline topo maps with trail
condition annotations. The differentiator: it works reliably in areas
with no cell coverage by using a mesh networking protocol between
nearby devices (Bluetooth + peer-to-peer Wi-Fi) and syncing to the
cloud only when connectivity is available.

## Current State
Early development. The React Native app shell exists with basic
navigation. The GPS tracking module works and records tracks to local
storage. The offline map tile caching (OpenStreetMap + USGS topo overlays)
is functional — users can download map regions before a trip. The mesh
networking layer is the primary development focus and is not yet working.
No backend deployed. No group features implemented.

## Tech Stack
- Mobile: React Native (Expo), targeting iOS and Android
- Maps: MapLibre GL + custom tile server (OpenStreetMap + USGS topo)
- Local storage: SQLite via expo-sqlite
- Mesh networking: react-native-ble-plx (Bluetooth) + experimental
  Wi-Fi Direct (platform-specific native modules)
- Backend (planned): Node.js + Express, PostgreSQL, hosted on Fly.io
- Sync (planned): CRDTs for conflict-free offline-first data merge

## Architecture
Each device records GPS tracks, trail annotations, and group messages
locally in SQLite. When within Bluetooth/Wi-Fi Direct range of other
group members, devices exchange data via mesh networking — location
pings, messages, track segments. Data is stored using CRDTs (conflict-free
replicated data types) so that out-of-order updates from multiple devices
merge cleanly without a central server. When any device reaches cell
coverage, it syncs accumulated data to the cloud backend, which becomes
the canonical source for post-trip review and sharing.

## Current Blockers
- Mesh networking is unreliable — Bluetooth LE has a practical range
  of ~30 meters in forest cover, and Wi-Fi Direct requires manual
  pairing on most Android devices. The mesh doesn't "just work" the
  way it needs to for non-technical hikers.
- CRDT library selection — evaluating Automerge vs. Yjs vs. building
  a minimal custom implementation. Need something lightweight enough
  for mobile and robust enough for multi-device sync with days of
  offline divergence.
- Battery drain — continuous Bluetooth scanning + GPS recording drains
  a phone battery in ~4 hours. Target is 10+ hours for a full day hike.
- Offline map tile storage — a single USGS quad at zoom level 15 is
  ~200MB. Need a smarter caching strategy that doesn't fill the user's
  phone storage.

## Next Steps
1. Get basic Bluetooth mesh working between two test devices — just
   exchanging GPS pings, no messages or annotations yet.
2. Benchmark battery drain with GPS + BLE scanning and determine
   acceptable polling intervals.
3. Select CRDT library and prototype a simple sync scenario (two devices
   recording tracks offline, then merging when in range).
4. Implement tile compression or selective detail levels to reduce
   offline map storage.

## Constraints
- Solo developer, ~10 hours/week.
- Must work with zero cell coverage for 8+ hours.
- Target users are group hike leaders — somewhat technical but not developers.
- Can't require special hardware — must work on standard smartphones.
- Battery life is a hard constraint — an app that kills your phone
  in the backcountry is worse than no app.

## Wish List
A reliable, low-power mesh networking library for React Native that
handles device discovery, connection management, and data exchange
without requiring manual pairing — something like Apple's MultipeerConnectivity
framework but cross-platform and with better range in outdoor environments.
```

**What this example demonstrates for the Radar:**

- A hardware-constrained project where battery life and connectivity are primary engineering challenges.
- Offline-first architecture where the innovation landscape (CRDTs, mesh networking) is active and evolving.
- Platform-specific challenges (Bluetooth behavior differs between iOS and Android) that narrow which innovations actually apply.
- A "wish list" item (cross-platform mesh networking) that's a genuine gap in the ecosystem.

**Example Radar interaction:** A Horizon update flags a trend: Apple and Google are both expanding their peer-to-peer networking APIs. Apple's Nearby Interaction framework now supports background data exchange, and Google's Nearby Connections API added a new "cluster" mode for 5+ devices. The Radar evaluates the portfolio impact. For TrailSync, this is a direct hit — platform-native APIs could replace the fragile BLE+Wi-Fi Direct approach. But First Principles Check: Apple's framework requires iOS 16+, and the cluster mode is Android 14+ only. Neither is cross-platform. Verdict: *Monitor* — the direction is right, but the cross-platform gap remains. The wish list item is getting closer but isn't solved yet. Log it, revisit in 60 days.

---

## Part 4: GitHub Presentation & Positioning Strategy

### Positioning — How to Frame This

**The core message:** The AI Innovation Radar is a decision framework for developers who ship real projects. It's not a tool list, not a newsletter, not a recommendation engine. It's a system for filtering AI innovation noise and making better adoption decisions, faster.

**The tagline (pick one, test with your audience):**

- "Stop chasing AI hype. Start making better adoption decisions."
- "A judgment system for developers who ship."
- "Filter the noise. Ship what matters."

**The pitch in 30 seconds:** "I build five projects simultaneously on 10-15 hours a week. The AI landscape changes daily. I needed a system to decide what to adopt, what to wait on, and what to ignore — connected to my actual projects, not generic recommendations. The AI Innovation Radar is that system. I'm open-sourcing the methodology so any developer can use it."

### What the GitHub Repo Should Look Like

**README.md structure (the most important document):**

```
# AI Innovation Radar

> A decision framework for developers who ship.

[One paragraph: the problem — too much AI noise, not enough signal
for your specific work]

[One paragraph: what this is — a structured methodology with five
modes, a consistent evaluation framework, and a file-based knowledge
system that connects to your actual projects]

[One paragraph: what this is NOT — not a tool directory, not a
newsletter, not a shared knowledge base. It's a personal/team
judgment system you fork and make your own]

## How It Works

[Simple visual diagram — can be Mermaid or a clean ASCII art flow:

Research Tool → Findings → AI Innovation Radar → Verdicts → Your Projects
(Perplexity,     (daily      (5 modes,           (Keep      (Status
 ChatGPT,         scans,      Disruption-to-       building,   updates,
 manual)          articles)   Value Test)          Integrate,  outcomes
                                                   Pause,      log)
                                                   Shift)
]

## The Five Modes

[Brief table: Mode | Trigger | What it does | Output]

## The Disruption-to-Value Test

[The four verdicts, one sentence each — this is the hook that
makes people understand this is serious methodology, not a template]

## Quick Start

1. Fork this repo
2. Replace example projects with your own (use the templates)
3. Set up your research pipeline (guides for Perplexity, ChatGPT, manual)
4. Drop your first batch of findings and run the evaluation
5. Start tracking outcomes

[Link to docs/quickstart.md for the full walkthrough]

## Example: A Drop Session in Action

[One compact, annotated example showing a real finding going through
the evaluation — verdict, rationale, action. This is what convinces
people the methodology is rigorous.]

## Built By

[Brief personal context — solo builder, multiple projects,
10-15 hrs/week. This is real infrastructure, not a side project.
The system has been running daily since March 2026.]

## Contributing

[Brief: how to share outcomes, propose methodology improvements,
add research tool configs]
```

**Visual presentation details:**

- Clean, minimal README. No badges beyond license and "contributions welcome."
- No screenshots of an app (there isn't one — this is a file-based system).
- The Mermaid diagram or clean ASCII flow is the only visual, and it should immediately communicate the pipeline concept.
- Use the GitHub "About" section: "A decision framework for filtering AI innovation and connecting it to real projects."
- Add topics: `ai-tools`, `developer-productivity`, `decision-framework`, `innovation`, `methodology`, `llm`, `ai-workflow`

### Messaging That Resonates With Builders

**What to emphasize:**

- *It's a methodology, not a product.* Developers respect frameworks they can understand, adapt, and improve. "Here's my system, take it and make it yours" is a stronger message than "here's a tool, use it as-is."
- *It runs on files.* No server, no account, no SaaS dependency. Markdown files in a folder. This resonates with developers who value simplicity and ownership.
- *It's tool-agnostic.* Works with Claude, ChatGPT, Gemini, or any LLM that accepts a system prompt. Works with Perplexity, manual scanning, RSS, or any research method. No vendor lock-in.
- *It's been running daily.* This isn't theoretical. The system has been processing real findings against real projects for weeks. The outcomes log proves it. Ship the evidence alongside the methodology.
- *Four verdicts, not five stars.* The Disruption-to-Value Test is the intellectual hook. Most developers have never seen a structured framework for "should I adopt this?" that produces a concrete decision rather than a score or a rating. Lead with this.

**What to avoid:**

- Don't call it a "framework for staying current with AI." That sounds like a newsletter. It's a judgment system.
- Don't oversell the automation. The Perplexity scanning is one input method. The core value is the methodology, not the pipeline.
- Don't position it as beginner-friendly. This is for developers who are actively shipping projects and making adoption decisions. Trying to broaden the audience dilutes the message.
- Don't compare it to specific products. It's not competing with anything — there's no direct competitor for "structured personal innovation evaluation methodology."

### Attracting the Right Collaborators

**The right collaborator profile:** Someone who is building 1-3 projects, has felt the pain of either missing an important tool or wasting time chasing one that didn't matter, and is willing to try a structured approach. They probably already have an informal version of this — bookmarked articles, a mental list of "things to try," scattered notes. The Radar gives them structure.

**How to attract them:**

1. **Ship with real examples.** The three example projects, the annotated Drop session, and the example outcomes log are what convince builders this is serious. Abstract methodology descriptions don't land. Worked examples do.

2. **Share the outcomes log.** Consider including a sanitized version of your actual outcomes log (with project-specific details generalized) as a "what two weeks of running the Radar looks like" artifact. This is the most powerful proof point — it shows the system in sustained operation, not just described.

3. **Post where builders are.** The right audiences are: r/ExperiencedDevs, Hacker News (Show HN), Indie Hackers, and relevant Discord/Slack communities for AI developers. Not r/learnprogramming, not Product Hunt (this isn't a product).

4. **Lead with the problem, not the solution.** The post that works: "I run five projects on 10-15 hours a week. Here's the system I built to decide which AI innovations to adopt and which to ignore." Not: "I built an open-source framework for evaluating AI tools."

5. **Invite methodology contributions, not just code.** The most valuable contributions won't be pull requests — they'll be "I used the Radar for my projects and here's what I learned about the evaluation framework." Create a space for that (GitHub Discussions, a CONTRIBUTIONS.md that tracks methodology insights, not just code changes).

### Launch Sequence

**Week 1: Soft launch.**
Push the repo with Phase 1 documentation (README, quickstart, templates, examples, skill file). Share with 3-5 trusted developer contacts for feedback. Fix what's confusing before going public.

**Week 2: Public launch.**
Post on Hacker News (Show HN), r/ExperiencedDevs, and one AI developer community. The post title should lead with the problem: "Show HN: I built a judgment system for filtering AI innovation noise — open-sourcing the methodology." Include a direct link to the annotated Drop session example — that's the hook.

**Week 3+: Iterate.**
Ship Phase 2 documentation based on what questions people ask. The FAQ and customization guide should be driven by real feedback, not guesses. Start a GitHub Discussion thread for "How I'm using the Radar" stories.

---

## Appendix: IP Protection Checklist

Before publishing, verify the following:

- [ ] No real project names appear in any public-facing document (README, examples, quickstart)
- [ ] Example projects are clearly fictional and do not map 1:1 to actual projects
- [ ] No GitHub repo URLs, API keys, or deployment details from actual projects
- [ ] The skill file (SKILL.md) is generalized — no references to specific Perplexity scan configurations, specific newsletter sources, or specific social accounts
- [ ] The Perplexity scout prompt example is generic — shows the structure but not your actual scan targets
- [ ] The outcomes log example is either fully fictional or thoroughly sanitized
- [ ] Project status files, survey results, and horizon entries are either fictional or generalized
- [ ] No personal identifying details beyond what you choose to share (name, GitHub handle)
- [ ] No references to professional relationships, regulatory contacts, or advisory board connections from real projects
- [ ] No hardware-specific details (specific device models, SIM providers, engine families) from real projects appear in examples

---

*End of deliverable. This document is the strategic foundation. The next step is to use it to write the actual files: README.md, quickstart.md, the three example projects, and the generalized SKILL.md for the public repo.*
