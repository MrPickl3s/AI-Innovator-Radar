# PRIORITY QUEUE — AI Innovation Radar
> Last Updated: April 16, 2026 (updated: disableSkillShellExecution → QUEUE for AI Innovation Radar; Claude Code 2.1.91 MCP persistence + claude-mem → MONITOR; radar-drop install closed to COMPLETED)
> Maintained by the Radar across all five modes. Updated every session.
> Purpose: instant answer to "what's the best thing I can work on right now?"

---

## ⚡ BEST MOVE RIGHT NOW

**Scene Genie Message Batches clean check** — 15 minutes, April 30 hard deadline (14 days out).
Search Scene Genie server code for `client.messages.batches`, `beta.messages.batches`, and `message_batches` in all .js/.ts files. Confirm zero matches. Mark #4 closed before the deadline. Fast to do, non-negotiable to confirm.

---

## 🔴 ACT NOW — High impact, time-sensitive or blocking

### ~~#1 — Install the radar-drop skill~~ ✅ DONE — April 16, 2026
Skill installed, validated in production. Moved to COMPLETED.

### #2 — Verify OpenClaw on GitHub ⚡ CO-EQUAL TOP PRIORITY
**Project:** Agent Broker
**Effort:** 30 minutes
**Why now:** 210K+ stars confirmed by ByteBytego. The community is responding to something real at scale. Agent Broker's architecture decisions are currently on hold partly because this repo is unverified. It's either a competitor (changes your differentiation) or a foundation (accelerates your build). You cannot make good Agent Broker architecture decisions while this is an unknown.
**What to do:** Find the repo (search GitHub for "OpenClaw" or "openclaw"), check: docs quality, last commit date, issue tracker activity, what problem it actually solves. Map against Agent Broker thesis — competitor or foundation?
**Source:** April 3 Drop (escalated from March 30 original)

### #3 — Research Anthropic's agent billing policy shift ⚡ CO-EQUAL TOP PRIORITY
**Project:** Agent Broker
**Effort:** 30 minutes
**Why now:** April 13 Drop confirmed: Anthropic has now formally decoupled subscription limits from third-party harness usage — tools like OpenClaw require separate pay-as-you-go API billing. This is the policy shift the Agent Broker thesis was built around, now fully confirmed in production. The strategic question is sharper than ever: (1) what exactly triggers the pay-as-you-go threshold, (2) does it extend to API customers or only subscribers, (3) what native budget controls does Anthropic expose, and (4) does OpenClaw's user migration away from Claude subscriptions open an addressable market for Agent Broker? Also worth monitoring: whether this billing change accelerates migration toward open harnesses and agent frameworks — that wave is the competitive landscape Agent Broker needs to map.
**What to do:** Find Anthropic's billing policy announcement. Answer the four questions above. Update market sizing assumptions. Run alongside #2 (OpenClaw) in the same 60-minute research block if possible.
**Source:** April 7 Drop (original) · April 13 Drop (confirmed + escalated)

### #4a — Gemini model alias drift check ⚠️ HARD DEADLINE: June 1, 2026
**Project:** All projects (preventive check)
**Effort:** 5 minutes
**Why now:** `gemini-3-pro-preview` now silently aliases to `gemini-3.1-pro-preview`; Gemini 2.0/2.5-Flash-Lite variants deprecated with June 1, 2026 hard cutoff. Silent alias drift (no error thrown) is the failure mode. Prior April 6 check confirmed clean for `gemini-2.5-flash-lite-preview-09-2025` — this extends that check to the broader 3.x alias range. Almost certainly a non-issue given no active project uses Gemini model strings, but the deadline makes a fast confirmation pass non-negotiable.
**What to do:** Grep all project files, `.env` files, and config/script files for: `gemini-3`, `gemini-2.5-flash-lite`, `gemini-2.0-flash-lite`. Confirm zero hits. Mark closed. If hits found: identify the call site and migrate to `gemini-3.1-flash-lite-preview` or `gemini-3.1-pro-preview` before June 1.
**Source:** April 10 Drop — Gemini deprecation batch

### #4 — Verify Scene Genie Message Batches clean ⚠️ HARD DEADLINE: April 30, 2026
**Project:** Scene Genie 🔴 PRIMARY
**Effort:** 15 minutes
**Why now:** Anthropic retires the 1M-token beta for Message Batches API on older Sonnet 4.5 and Sonnet 4 models on April 30, 2026 — hard deprecation, no extension expected. Initial grep of Scene Genie server code (excluding node_modules) returned zero matches for "batches", "message_batches", and "beta.messages.batches". Scene Genie is a real-time app so batch usage would be architecturally unusual. This 15-minute pass formally closes the item before the deadline. Fast to do, zero risk to skip if clean — but the deadline makes it non-negotiable to confirm.
**What to do:** (1) Open Scene Genie server code. (2) Search for any use of `client.messages.batches`, `beta.messages.batches`, or `message_batches` in all .js/.ts files. (3) Confirm zero matches. (4) Mark closed in PRIORITY_QUEUE. If any matches are found: identify the call site, assess whether it can be removed or migrated before April 30, and escalate.
**Source:** April 7 Drop — Claude/Anthropic (2) — API Deprecation batch

### #5 — Microsoft Agent Framework research session ⚡ NOW PRODUCTION — ESCALATED
**Project:** Agent Broker
**Effort:** 60 minutes
**Why now:** **v1.0 released April 3** — no longer RC. Unified Semantic Kernel + AutoGen with production-committed API surface and native MCP/A2A support in .NET and Python. This removes the last reason to defer: the API won't shift under you mid-evaluation. This is the most significant open question for Agent Broker — is it a competitor or the best foundation to build on? No Agent Broker architecture decisions should be made until this is answered. Run in the same 2-hour block as #2 and #1 — all three unblock the same decisions.
**What to do:** Find the v1.0 repo/docs (search "Microsoft Agent Framework 1.0" or check AutoGen + Semantic Kernel GitHub). Answer four questions: (1) Does it handle budget enforcement / token spend tracking? (2) Static config or dynamic routing intelligence? (3) Developer-facing API or internal framework? (4) Does Agent Broker's thesis survive on top of it?
**Source:** March 30 Drop Batch 4 (original) · April 14 Drop (v1.0 confirmed — escalated to ACT NOW)

---

## 🟠 HIGH VALUE — Do within the next 1–2 weeks

### #6 — Scene Genie: end-to-end practice session test + polish pass
**Project:** Scene Genie 🔴 PRIMARY
**Effort:** 60–90 minutes
**Why:** Scene Genie is live in production but the post-deploy checklist items haven't been confirmed closed. This is the last mile before the product is genuinely done and you can shift attention elsewhere.
**What to do:** (1) Full flow test: upload PDF → character select → record → AI response → playback. (2) Fix browser tab title (currently shows "client" — update `client/index.html`). (3) Consider custom domain (`scenegenie.app`).
**Source:** Scene Genie STATUS — Next Session Focus

### #7 — Test Perplexity Custom Skills for Drop workflow
**Project:** AI Innovation Radar — workflow upgrade
**Effort:** 30 minutes
**Why:** Could encode the Radar's quality filters, project list, and output format directly into Perplexity — shortening Drop from "surface → paste → evaluate" toward "surface + pre-filter → confirm." You're already a paid Pro user. Near-zero switching cost.
**What to do:** Build a Custom Skill in Perplexity that applies the Radar's quality filter and project-mapping format to AI dev tool findings. Test it on a live batch.
**Source:** March 30 Drop Batch 4

### #8 — Remote Base: first J1939 PGN read on hardware
**Project:** Remote Base 🟠 SECONDARY
**Effort:** 2–3 hour firmware session
**Why:** This is the primary technical blocker for the entire project. Everything else (server-side, cellular, dashboard) waits on this. Open-SAE-J1939 is the confirmed starting point — prototype against it.
**What to do:** (1) Upgrade PlatformIO Core to 6.1.19. (2) Pull Freematics firmware_v5 as the base. (3) Integrate Open-SAE-J1939 for PGN parsing. (4) Push initial firmware to GitHub.
**Source:** March 31 Drop (Remote Base firmware batch)

---

## 🟡 QUEUE — Good value, no time pressure

### #9 — Evaluate Hume EVI 3 for Scene Genie Phase 2
**Project:** Scene Genie — Phase 2 post-launch
**Effort:** 45 minutes research
**Why:** Emotional speech-to-speech model (53+ emotions, instruction-following). No acting app has integrated it. If it works as described, it's a moat-deepening upgrade — the scene partner goes from "expressive" to "genuinely reactive." Highest-signal Phase 2 innovation found to date.
**What to do:** Read EVI 3 docs, check pricing and API access, test a demo. Assess latency against Scene Genie's real-time requirements.
**Source:** March 30 Scene Genie Survey

### #10 — Evaluate ElevenLabs Flash v2.5 as TTS upgrade
**Project:** Scene Genie — Phase 2 post-launch
**Effort:** 30 minutes
**Why:** 75ms model / 135ms end-to-end TTFA (~4x faster than current Google Neural2 baseline). Better latency story for premium tier.
**What to do:** Benchmark Flash v2.5 against current Neural2 on a set of Scene Genie lines. Check per-character pricing against current cost.
**Source:** March 27 Briefing session

### #12 — Check disableSkillShellExecution flag impact on Radar skill execution
**Project:** AI Innovation Radar (meta)
**Effort:** 15 minutes
**Why:** Claude Code 2.1.91 added `disableSkillShellExecution` — a security control that can disable shell execution triggered by skills, slash commands, and plugin commands. The Radar uses skills and slash commands actively (radar-drop, schedule, Cowork plugin stack). If this flag is enabled by default or set somewhere in the Cowork configuration, it could silently break skill shell execution without a clear error. The batch specifically flagged it as worth reviewing before it alters automation behavior. 15-minute changelog read + config check.
**What to do:** (1) Read Claude Code 2.1.91 changelog entry for `disableSkillShellExecution`. (2) Confirm whether it's off by default or requires explicit opt-in. (3) Check Cowork/plugin config for any reference to this flag. (4) Mark closed if confirmed as opt-in only (expected). Escalate if default behavior changed.
**Source:** April 16 Drop — Claude Code 2.1.91 features batch

### #11 — One-Touch DVIR: Authorize Apps Script email + end-to-end pilot test
**Project:** Vehicle Inspection Agent / One-Touch DVIR App 🔵 → 🟠 Elevated
**Effort:** 30–45 minutes
**Why:** Build/configure/white-label decision is closed — built from scratch (Zero-Dollar Stack). Frontend is live on Netlify. Apps Script backend is written. The only blocker before a real pilot test is the Gmail OAuth authorization step. One session completes it.
**What to do:** (1) Open Apps Script editor, run `sendAlert()` manually to trigger OAuth grant. (2) Redeploy as Web App. (3) End-to-end test: submit inspection → verify Sheets log entry + mechanic email + SMS. (4) Test Known Issues flow: add defect to Bus_Status → confirm yellow banner + button text change in frontend.
**GitHub:** https://github.com/MrPickl3s/Vehicle-Inspection-One-Touch-App.git
**Source:** April 9, 2026 — project elevated from research to pilot test phase

---

## 🔵 MONITOR — Logged, no action yet

These are filed and tracked. They will move up the queue when conditions change.

| Finding | Project | Trigger to act |
|---------|---------|---------------|
| Gemini Flex/Priority inference tiers | Agent Broker | Agent Broker enters architecture phase |
| onlook-dev/onlook (visual React AI editor, "Cursor for Designers") | Scene Genie Phase 2 / Energy Codes App | Project enters active UI iteration phase |
| frdel/agent-zero (Python autonomous agent framework, 8K stars) | Agent Broker | Fold into competitive landscape research alongside OpenClaw + Microsoft Agent Framework |
| Claude Code ecosystem traction wave (skills/memory/multi-agent harness repos) — **claude-mem** is the first concrete tool to check (April 16 signal: gaining strong GitHub traction) | AI Innovation Radar Phase 2/3 / Agent Broker | Run 20-min GitHub scan ("Claude Code skills", "Claude Code memory", sorted by stars, last 30 days) before next Phase 2/3 design session — verify claude-mem: 100+ stars + active commits required before promoting to queue |
| Claude Code MCP `list_changed` dynamic tool updates (April 8, production) | AI Innovation Radar Phase 2/3 / all MCP-using projects | Note for Phase 2/3 MCP architecture session — tool list auto-refresh now native, no reconnect required |
| Claude Code 2.1.91 MCP tool-result persistence — `_meta["anthropic/maxResultSizeChars"]` up to 500K chars; full schemas/docs/API specs now survive across agent turns without truncation | Agent Broker (orchestration reliability), AI Innovation Radar Phase 2/3 | Phase 2/3 MCP pipeline design session, or Agent Broker enters architecture phase — raises capability floor for large tool-output workflows |
| Netflix void-model (VLM video reasoning) | Vehicle Inspection Agent / One-Touch DVIR | Post-pilot — when evaluating photo-capture + anomaly detection features |
| Embedder — AI firmware code gen from datasheets, closed-source $29/month (embedder.com) | Remote Base | Remote Base clears J1939 hardware read blocker and enters peripheral integration phase (sensors, displays, GPS) |
| ESP-IDF v6.0 — major framework update, breaking changes from v5.x, migration guide available (Mar 2026) | Remote Base | Freematics firmware_v5 publishes v6.0 compatibility, OR Remote Base enters new build phase requiring framework upgrade |
| Gemini CLI plan mode + Claude Code pairing — stable v0.37.1 (April 9) | AI Innovation Radar / all projects | Next coding session — zero switching cost; v0.37.1 is current stable reference |
| NotebookLM integration in Gemini (Notebooks sidebar, Apr 8–10, Pro subscribers) | Energy Codes App | Energy Codes App enters architecture phase — evaluate NotebookLM API access (not the sidebar UI) for code standards document analysis |
| Claude Code v2.1.81 `--bare` mode (strips hooks/LSP/plugins for scripted `-p` runs) | AI Innovation Radar Phase 2/3 | Phase 2/3 scripted pipeline design session — zero switching cost, just a flag |
| claudefa.st — Claude Code changelog mirror | AI Innovation Radar (Drop workflow) | Add as explicit source target when building Perplexity Custom Skill (#7) |
| Gemini-in-Workspace beta (Docs/Sheets/Slides/Drive AI features) | Energy Codes App | Energy Codes App enters architecture phase — evaluate as delivery surface |
| Google Agent Development Kit (ADK) on Vertex AI | Agent Broker | Fold into competitive landscape research session alongside OpenClaw, Microsoft Agent Framework, agent-zero |
| Claude Code 2.1.92 `/cost` improvements — per-model cost breakdowns + cache hit visibility | Scene Genie | Scene Genie gets real user traffic — run `/cost` to audit API spend and cache efficiency |
| ActorLab platform competitor | Scene Genie | If they add user script upload + reactive AI |
| Gemini Maps Grounding | Energy Codes App | Energy Codes App enters architecture phase |
| Hume EVI 3 | Scene Genie | Phase 2 build begins |
| Gemini 3.1 Flash Live audio pipeline | Scene Genie | Phase 2 — benchmark vs. current stack |
| Archon — YAML AI coding harness (Claude Code integration, #1 GitHub trending Apr 11) | AI Innovation Radar Phase 2/3, Agent Broker | Phase 2/3 pipeline design session, or when Archon has 30+ days of active commits + stable API surface |
| Claude Mythos Preview — restricted enterprise model (zero-day vuln discovery, Project Glasswing) | Scene Genie (model tier), Agent Broker (competitive landscape) | Public API availability or pricing announcement from Anthropic |
| OpenAI Codex CLI — Realtime V2 streaming + MCP fixes (April 11, 2026) | Agent Broker (competitive landscape — MCP standardization) | Agent Broker competitive landscape research session — note as evidence MCP is table stakes across providers |
| Claude Code billing — third-party harness open migration wave | Agent Broker | #3 research session — map which harnesses users are migrating toward; OpenClaw user flow is the key signal |
| Claude Code v2.1.101 `/team-onboarding` command + OS CA cert trust defaults (April 14, production) | AI Innovation Radar Phase 2/3 | Phase 2/3 pipeline design session — `/team-onboarding` is the specific production command for ramp-up guide generation |
| Google Gemini Code Assist 2.77.x — Gemini 3.1 Pro + 3.0 Flash preview in VS Code/IntelliJ (April 14) | Agent Broker (competitive landscape) | Agent Broker competitive landscape research session — Google IDE plugin expanding model access |
| DeerFlow — ByteDance open-source autonomous workflow agent ("local AI employee", strong GitHub momentum) | Agent Broker (competitive landscape) | Agent Broker competitive landscape session — verify GitHub repo + star count alongside agent-zero, Google ADK, Microsoft Agent Framework |
| ContextCompass — Git history context bundling via MCP (experimental, Apr 9) · Repo: https://github.com/iv-ora/contextcompass | Scene Genie, One-Touch DVIR, AI Innovation Radar Phase 2/3 | Check GitHub stars (100+ threshold) and commits (last 30 days) — if both met, promote to Phase 2/3 queue |
| GitHub MCP Server — production-ready, actively maintained (minor commit Apr 2) | Agent Broker (architecture phase), AI Innovation Radar Phase 2/3 | Agent Broker competitive landscape / architecture session — reference MCP implementation for multi-repo orchestration |
| PostgreSQL + Supabase — structured relational database for inspection records, defects, repairs, sign-offs; Supabase free tier is zero-cost host | One-Touch DVIR (reporting layer) | DVIR reporting layer build begins — evaluate Supabase free tier as zero-cost PostgreSQL host; replaces/augments Google Sheets as data backend |
| Metabase — open-source self-service BI, GUI query builder, scheduled PDF/CSV delivery, free Cloud tier (≤5 users) | One-Touch DVIR (supervisor dashboard) | DVIR submission pipeline confirmed fixed and pilot tested — evaluate Metabase Cloud free tier as supervisor-facing dashboard and report delivery layer |
| Playwright print-to-PDF — Node.js browser automation, renders HTML dashboard page to PDF with @media print and pagination support | One-Touch DVIR (reporting layer) | DVIR reporting layer build begins — use Playwright (Node.js) for scheduled weekly PDF export; do NOT use QuestPDF (.NET — wrong stack) |
| TimescaleDB — PostgreSQL extension adding continuous aggregates, time-series compression, and retention policies for event-heavy workloads | One-Touch DVIR (reporting layer) | DVIR reporting layer live and pilot expands beyond single district, OR weekly dashboard queries exceed 3s — evaluate as additive layer on top of base PostgreSQL |
| dbt (data build tool) — SQL transformation framework with version-controlled models, automated testing, schema contracts, and data lineage tracking | One-Touch DVIR (reporting layer) | PostgreSQL + Metabase reporting layer complete and Bob needs formalized, testable SQL models before scaling to additional districts |

---

## ✅ COMPLETED / CLOSED

| Item | Date closed | Outcome |
|------|-------------|---------|
| Phase 2/3 architecture decision + radar-drop skill install | April 16, 2026 | Manual search + automated evaluation. radar-drop.skill built, packaged, installed, and validated in production. Running live as of April 16. |
| Test Claude Code computer use with Perplexity | April 9, 2026 | Closed — browser blocked, API uneconomical, Claude-native search is quality downgrade. Manual paste + radar-drop skill is the right architecture. |
| Scene Genie: deploy to production | April 2, 2026 | Live at scene-genie-rust.vercel.app |
| Scene Genie: Day 2 code complete | April 1, 2026 | All tasks shipped, deployed |
| Scene Genie: Day 1 sprint | March 30–31, 2026 | Model migration, parser hardening, UI polish |
| Claude Code upgrade to ≥2.1.85 | Ongoing | Recommended — upgrade to 2.1.92 |
| Gemini `gemini-2.5-flash-lite-preview-09-2025` deprecation check | April 6, 2026 | Non-issue — no stack dependency |
| Claude Opus 4.6 incident check | April 6, 2026 | Non-issue — Scene Genie on Haiku |
