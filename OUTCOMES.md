# OUTCOMES — AI Innovation Radar Master Log
> Chronological record of all Drop sessions · Each finding tagged by project impact

This is the Radar's institutional memory. Every Drop session is logged here so the Radar never re-evaluates the same finding twice and can track what was tried, decided, and what actually happened.

**Format:** Each session is a dated entry. Each finding includes its verdict, affected projects, and action taken. Noise is not logged — only findings that passed the quality filter and received a verdict.

---

<!-- New entries are appended below this line, most recent first -->

---

## Drop Session — April 16, 2026 — Claude Code 2.1.91 + claude-mem traction (24-hr dev-tool scan)

**Batch source:** Perplexity 24-hr AI dev-tool scan (coding workflow focus)
**Findings evaluated:** 2 new verdicts · **Duplicates filtered:** 1 · **Noise filtered:** 1

**Duplicate log:**
- Gemini 3.1 Pro Preview → logged April 14 via Gemini Code Assist 2.77.x entry, verdict: Keep building (Agent Broker competitive landscape)

**Noise filtered:**
- Gemini CLI secure API key auth + sequential approval → UX/setup polish for Gemini's terminal tool; no active project maps to Gemini CLI as a workflow dependency

### Claude Code 2.1.91 — MCP Tool-Result Persistence + disableSkillShellExecution
- **Verdict:** Integrate when convenient (disableSkillShellExecution) · Keep building (MCP tool-result persistence)
- **Projects:** AI Innovation Radar (meta), Agent Broker, AI Innovation Radar Phase 2/3
- **Rationale:** Two distinct features evaluated separately. `disableSkillShellExecution` is a 15-min hygiene check — the Radar uses skills and slash commands actively, and if this flag silently alters execution behavior it needs to be caught before it breaks automation. MCP tool-result persistence (500K chars) is a reliability improvement already shipped; relevant to Agent Broker orchestration reliability and Radar Phase 2/3 headless MCP pipeline, but no action needed until those build phases begin.
- **Action taken:** disableSkillShellExecution added to 🟡 QUEUE as a 15-min config check for AI Innovation Radar meta. MCP persistence added to 🔵 MONITOR with Phase 2/3 MCP pipeline design session as trigger. STATUS_AI Innovation Radar.md updated.

### claude-mem — Claude Code persistent memory tool
- **Verdict:** Keep building
- **Projects:** AI Innovation Radar Phase 2/3
- **Rationale:** Persistent memory across Claude Code sessions addresses the Phase 2/3 headless automation need, but the Radar's current RADAR_CONTEXT.md architecture already handles session persistence effectively. claude-mem is a traction signal within the broader Claude Code ecosystem wave already in MONITOR — not a standalone queue item until star count and commit activity are confirmed (100+ stars threshold).
- **Action taken:** Absorbed into existing "Claude Code ecosystem traction wave" MONITOR entry with claude-mem cited as the first concrete tool name to verify during that scan. STATUS_AI Innovation Radar.md updated.

**Session summary:** Lean but directly relevant batch — two signals that map to the Radar's own infrastructure. The disableSkillShellExecution check is the highest-priority output (security/hygiene, 15 min, could silently break skill execution). claude-mem is a real Phase 2/3 signal surfaced from a traction report. Gemini items were correctly filtered: model announcement was a duplicate; CLI auth update had no project mapping.

---

## Drop Session — April 15, 2026 — DVIR Stack Scan (Second Pass — TimescaleDB + dbt)

**Batch source:** Perplexity — weekly scan for inspection/compliance reporting stack
**Findings evaluated:** 2 new verdicts · **Duplicates filtered:** 6 · **Noise filtered:** 0

**Duplicate log:**
- PostgreSQL → logged April 15 (morning), verdict: Integrate when convenient
- Metabase → logged April 15 (morning), verdict: Integrate when convenient
- Playwright print-to-PDF → logged April 15 (morning), verdict: Integrate when convenient
- Apache Superset → logged April 15 (morning), verdict: Keep building
- Evidence → logged April 15 (morning), verdict: Keep building
- QuestPDF → logged April 15 (morning), verdict: Noise filtered (wrong language ecosystem)

### TimescaleDB — PostgreSQL extension for time-series/event-heavy data
- **Verdict:** Keep building
- **Projects:** One-Touch DVIR
- **Rationale:** Adds continuous aggregates, compression, and retention policies on top of PostgreSQL. Real value only materializes at scale — multiple districts, high daily inspection volume, aggregate queries starting to hurt. DVIR is at pilot phase with one school district; basic PostgreSQL with materialized views handles current scale. TimescaleDB is additive (low switching cost) but has no payoff yet.
- **Action taken:** Added to MONITOR with trigger: DVIR reporting layer live and pilot expands beyond single district, or weekly dashboard queries exceed 3s.

### dbt (data build tool) + data governance patterns (contracts, lineage)
- **Verdict:** Keep building
- **Projects:** One-Touch DVIR
- **Rationale:** SQL transformation framework with version-controlled models, automated testing, schema contracts, and lineage tracking. Architecturally correct for DVIR's eventual compliance reporting needs. Timing is wrong — DVIR's current blocker is getting any reporting layer working at all. Adding dbt before PostgreSQL is even set up reverses the correct build sequence. Solo builder + pilot phase = maximize simplicity first.
- **Action taken:** Added to MONITOR with trigger: PostgreSQL + Metabase reporting layer complete and Bob needs formalized, testable SQL models before scaling to additional districts.

**Session summary:** This batch was a Perplexity synthesis of the same stack evaluated in the morning's DVIR scan — 6 of 8 findings were same-session duplicates. Two genuinely new signals (TimescaleDB, dbt) are architecturally correct for DVIR's future but premature for current pilot phase. High duplicate rate confirms the morning scan was thorough; the Radar is working as intended.

---

## Drop Session — April 15, 2026 — DVIR Reporting/Dashboard Stack Scan

**Batch source:** Perplexity — DVIR reporting/dashboard stack scan
**Findings evaluated:** 4 new verdicts · **Duplicates filtered:** 0 · **Noise filtered:** 1

**Noise filtered:**
- QuestPDF — .NET/C# PDF generation library. Wrong language ecosystem for DVIR's JS/Node.js stack. No path to relevance without re-architecting the project.

### PostgreSQL + TimescaleDB — Operational database for inspection data
- **Verdict:** Integrate when convenient
- **Projects:** One-Touch DVIR
- **Rationale:** DVIR's primary blocker is the reporting layer, and Google Sheets can't do aggregation, multi-table joins, or complex querying at scale. PostgreSQL via Supabase free tier is zero-cost for DVIR's scale and directly unblocks the data aggregation problem. TimescaleDB is overkill at current volume — defer unless a single garage's data actually warrants continuous aggregates. Switching cost (Sheets → PostgreSQL) is real but this is the right long-term foundation.
- **Action taken:** Added to MONITOR with trigger: DVIR reporting layer build begins — evaluate Supabase free tier as zero-cost PostgreSQL host.

### Metabase — Self-service supervisor dashboard
- **Verdict:** Integrate when convenient
- **Projects:** One-Touch DVIR
- **Rationale:** Directly addresses the stated primary blocker: supervisors need professional reports without friction. GUI query builder, scheduled PDF/CSV delivery, embedded analytics — no SQL required for end users. Metabase Cloud free tier supports up to 5 users, which fits a bus garage supervisor group at zero incremental cost. Gated behind "pipeline fixed + pilot tested" — no point building dashboards on a broken submission backend.
- **Action taken:** Added to MONITOR with trigger: DVIR submission pipeline confirmed fixed and pilot tested — evaluate Metabase Cloud free tier as supervisor dashboard layer.

### Apache Superset / Evidence — Alternative dashboard tools
- **Verdict:** Keep building
- **Projects:** None — informational only
- **Rationale:** The batch correctly routes away from both for DVIR's use case. Non-technical supervisors need a GUI, not SQL expertise (Superset) or code-first workflows (Evidence). Both are production-quality tools but wrong-fit for the specific user profile. Superset may be relevant if DVIR scales beyond a single garage to a fleet management product, but that is a future-phase problem.
- **Action taken:** No log entry. Informational context only.

### Playwright print-to-PDF — Browser-rendered PDF export
- **Verdict:** Integrate when convenient
- **Projects:** One-Touch DVIR
- **Rationale:** Correct PDF export approach for DVIR's JS stack. Playwright runs in Node.js, is open-source, and turns a rendered HTML supervisor dashboard page into a compliance packet PDF. The architecture: build supervisor dashboard as HTML → Playwright schedules weekly PDF exports → delivers via email. Achievable in a single build session once the data layer is in place. Directly superior to QuestPDF (.NET) for this stack.
- **Action taken:** Added to MONITOR with trigger: DVIR reporting layer build begins — use Playwright (Node.js) for PDF export.

**Session summary:** Tight, directly relevant batch. Three actionable stack recommendations (PostgreSQL → Metabase → Playwright) form a coherent architecture narrative for DVIR's reporting layer. All gated correctly behind pipeline fix + pilot test. One clean noise filter. No queue escalations — correct build sequence preserved.

---

## Drop Session — April 14, 2026 — Claude Code v2.1.101 + DeerFlow (24-hr scan)

**Batch source:** Perplexity — 24-hour AI dev-tool scan
**Findings evaluated:** 3 new verdicts · **Duplicates filtered:** 4 · **Noise filtered:** 1

**Duplicate log:**
- Gemini Flex/Priority tiers → logged April 10 (×4+), verdict Monitor
- Gemma 4 models → filtered April 13 + April 14, Keep building / no project mapping
- Claude Code computer-use in CLI → logged April 7 (Pause and adopt, full architecture analysis in STATUS_AI Innovation Radar.md)
- OpenClaw → queue item #1, ACT NOW — research task, not a new finding

**Noise filtered:**
- Perplexity Agent API/MCP direction note → editorial commentary, no new release

### Claude Code v2.1.101 — `/team-onboarding` + OS CA Certificate Trust
- **Verdict:** Keep building
- **Projects:** AI Innovation Radar Phase 2/3
- **Rationale:** April 13 session already logged team onboarding generation as integrate-when-convenient. This confirms the named command (`/team-onboarding`) and adds CA cert detail — production-quality confirmation, not an escalation. CA cert fix is passive; no project runs behind a corporate proxy. No new architecture decision required.
- **Action taken:** Updated existing MONITOR entry to note `/team-onboarding` as the specific command. No queue change.

### Google Gemini Code Assist 2.77.x — Gemini 3.1 Pro Preview in VS Code/IntelliJ
- **Verdict:** Keep building
- **Projects:** Agent Broker (market awareness only)
- **Rationale:** No active project uses Gemini Code Assist. Gemini 3.1 Pro + 3.0 Flash in IDE preview is a Google competitive move in the AI-native dev environment space — relevant context for Agent Broker's landscape once core research (#1/#2/#3/#5) is complete. Attribution fix (v2.77.1) is a telemetry correction, zero architecture relevance.
- **Action taken:** Added to MONITOR with trigger: Agent Broker competitive landscape research session. Logged to STATUS_Agent Broker.md.

### DeerFlow — ByteDance Open-Source Autonomous Workflow Agent
- **Verdict:** Keep building
- **Projects:** Agent Broker (competitive landscape)
- **Rationale:** Social/Instagram sourcing without verified star count or GitHub link — doesn't clear the evidence threshold at this stage. Concept is real (ByteDance has serious open-source AI output) and the "local AI employee" thesis overlaps directly with Agent Broker's problem space. Worth tracking, but additive to an already-long competitive landscape list. Must verify GitHub repo and commit activity before the competitive landscape research session.
- **Action taken:** Added to MONITOR with trigger: Agent Broker competitive landscape research session — verify GitHub repo/stars alongside agent-zero, Google ADK, Microsoft Agent Framework. Logged to STATUS_Agent Broker.md.

**Session summary:** High-noise batch — four clean duplicates, one editorial item. Three real findings, all keep-building. No queue changes warranted. The Agent Broker competitive landscape is growing (DeerFlow, Gemini Code Assist) but the core research block (#1/#2/#3/#5) must run first before any of it matters.

---

## Drop Session — April 14, 2026 — Embedded/Firmware Scan (Apr 7–14)

**Batch source:** Perplexity — embedded/firmware scan (April 7–14, 2026)
**Findings evaluated:** 2 new verdicts · **Duplicates filtered:** 0 · **Noise filtered:** 1

**Noise filtered:**
- arduino-esp32 ongoing commits (USB MIDI device naming, feature branches) → active maintenance confirmed, no new library or feature in window

### Embedder — AI Firmware Code Gen from Datasheets ($29/month)
- **Verdict:** Keep building
- **Projects:** Remote Base
- **Rationale:** Solves the wrong layer for Remote Base's current blocker. The J1939 PGN hardware read is a CAN bus parsing problem; Embedder addresses peripheral driver generation from datasheets. Closed-source at $29/month adds friction at a stage where the project is still proving the hardware read works at all. Return at peripheral integration phase (sensors, displays, GPS) where datasheet-to-driver generation is directly useful.
- **Action taken:** Added to MONITOR with trigger: Remote Base clears J1939 blocker and enters peripheral integration phase. Logged to STATUS_Remote Base.md.

### ESP-IDF v6.0 — Major Framework Update (March 2026)
- **Verdict:** Keep building
- **Projects:** Remote Base
- **Rationale:** Remote Base is confirmed on PlatformIO Core 6.1.19 + Freematics firmware_v5. Adopting ESP-IDF v6.0 before the first hardware read introduces breaking changes (legacy driver removals) with zero offsetting benefit at this stage. Freematics firmware_v5 targets an earlier ESP-IDF version — framework migration before the J1939 blocker is solved is actively counterproductive. Real update with a real migration guide; timing is the issue, not the quality of the update.
- **Action taken:** Added to MONITOR with trigger: Freematics firmware_v5 publishes v6.0 compatibility OR Remote Base enters new build phase requiring framework upgrade. Logged to STATUS_Remote Base.md.

**Session summary:** Clean no-action batch for the Radar. Two real findings, both correctly keep-building for Remote Base — the project has one job right now (J1939 hardware read) and neither finding moves that needle. Both filed for the right phase.

---

## Drop Session — April 14, 2026 — Gemini API Changelog Scan (Apr 7–14)

**Batch source:** Perplexity — Gemini API changelog scan (April 7–14, 2026)
**Findings evaluated:** 2 new verdicts · **Duplicates filtered:** 2 · **Noise filtered:** 3

**Duplicate log:**
- Gemma 4 models (gemma-4-26b-a4b-it, gemma-4-31b-it) → filtered April 13, same conclusion as April 10 (Keep building / no project mapping)
- Gemini Flex/Priority inference tiers → logged April 10 (×4 across two sessions), verdict Monitor

**Noise filtered:**
- Gemini in Workspace (Docs/Sheets/Slides/Drive) → latest activity ~March 25, predates window
- Gemini in Chrome → January 28, well outside window
- Google AI Studio billing tweaks → March 23, outside window

### Gemini CLI Nightly v0.39.0 (April 14) + Stable v0.37.1 (April 9)
- **Verdict:** Keep building
- **Projects:** AI Innovation Radar Phase 2/3 (reference), all active projects (Gemini CLI pairing)
- **Rationale:** MONITOR table already has "Gemini CLI plan mode + Claude Code pairing" as integrate-when-convenient. Nothing new here changes that verdict. Nightly failure April 13 followed by new build April 14 is normal beta churn. Stable v0.37.1 is the relevant reference. No active project is blocked on a Gemini CLI capability. No queue change warranted.
- **Action taken:** Updated MONITOR entry to note v0.37.1 as current stable reference.

### NotebookLM Integration in Gemini (Notebooks Sidebar, April 8–10)
- **Verdict:** Keep building
- **Projects:** Energy Codes App (future consideration)
- **Rationale:** UI integration surfacing NotebookLM within Gemini's chat interface for Pro subscribers. Doesn't change the Gemini API surface or expose new API capabilities. No current project is in an active phase where document synthesis adds value. Energy Codes App is the only candidate — code compliance requires analyzing standards PDFs — but it hasn't entered architecture phase, and API access to NotebookLM capabilities (not a UI sidebar) is the right integration point when it does. Monitor until architecture phase begins.
- **Action taken:** Added to MONITOR with trigger: Energy Codes App architecture phase — evaluate NotebookLM API access for code standards document analysis.

**Session summary:** Clean duplicate batch — the Gemini ecosystem produced nothing net-new for the Radar's active projects this week. Gemini CLI stable track confirmed, NotebookLM sidebar filed for Energy Codes App's future architecture phase.

---

## Drop Session — April 14, 2026 — Microsoft Agent Framework 1.0 (Apr 12 batch)

**Batch source:** Perplexity 24-hour scan (as of April 12, 2026)
**Findings evaluated:** 1 new verdict · **Duplicates filtered:** 2 · **Noise filtered:** 2

**Duplicate log:**
- Anthropic billing / third-party harness subscription access → logged April 13, verdict Pause and adopt (co-equal #2)
- Snowflake Cortex deprecations → filtered April 13, same conclusion as April 10

**Noise filtered:**
- Puzld.ai / ToolMaker (GitHub trending Apr 9) → no star data, no project mapping, no evidence threshold met
- "No major releases" filler content → not a finding

### Microsoft Agent Framework 1.0
- **Verdict:** Pause and adopt (schedule research session — escalate to ACT NOW)
- **Projects:** Agent Broker
- **Rationale:** March 30 verdict was already Pause and adopt at RC status. RC → v1.0 removes the instability risk that was the only reason to wait. v1.0 unifies Semantic Kernel and AutoGen with production-committed API surface and native MCP support. For Agent Broker this is one of three blocking research questions (#5 on queue, now escalated to ACT NOW tier). First Principles: not a capability claim — a versioning event on a Microsoft framework with Semantic Kernel lineage. Credible. The evaluation session is already queued; this finding removes the last reason to defer it. Agent Broker cannot make sound architecture decisions (build on top, alongside, or in competition) without completing this research.
- **Action taken:** Escalated queue #5 to ACT NOW tier. Logged to STATUS_Agent Broker.md. Note: run alongside #1 (OpenClaw) and #2 (Anthropic billing) in a single 2-hour research block — all three unblock the same decisions.

**Session summary:** Thin batch — slow 24-hour window. One real signal: Microsoft Agent Framework reaching v1.0 escalates an already-queued item from HIGH VALUE to ACT NOW. Two clean duplicates, two noise items filtered.

---

## Drop Session — April 14, 2026 — GitHub MCP + ContextCompass (Apr 7–14)

**Batch source:** Perplexity scan (April 7–14, 2026)
**Findings evaluated:** 2 new verdicts · **Duplicates filtered:** 1 · **Noise filtered:** 1

**Duplicate log:**
- Project Glasswing / Claude Mythos Preview → logged April 13, verdict Keep building (not publicly accessible, no public API)

**Noise filtered:**
- r/ClaudeAI discussion batch (hardware setups, CLAUDE.md best practices, token-saving techniques) → no specific tool, no evidence threshold, no project mapping

### GitHub MCP Server — Minor Maintenance Commit (April 2)
- **Verdict:** Keep building
- **Projects:** Agent Broker (future reference), AI Innovation Radar Phase 2/3
- **Rationale:** April 2 commit was cosmetic (added feedback link) — no new capability. GitHub MCP Server is already production-ready and in MONITOR. No active project is currently blocked on GitHub automation. Relevant when Agent Broker enters architecture phase as a reference MCP implementation.
- **Action taken:** No queue change. Already in MONITOR. Note: production-ready status and active maintenance confirmed for Agent Broker architecture reference.

### ContextCompass — Git History Context Bundling via MCP
- **Verdict:** Integrate when convenient
- **Projects:** Scene Genie, One-Touch DVIR, AI Innovation Radar Phase 2/3
- **Rationale:** Specific, measurable claims (35–80% token reduction, 86–92% recall) based on a genuinely different mechanism — Git history analysis rather than manual context curation. Unlike most token-optimization tools, this operates at the workflow layer with no architecture changes required. Scene Genie and One-Touch DVIR are already in GitHub and would benefit directly. The Radar itself is the highest-value target given its multi-file MCP workflow. Catch: experimental status and star count unverified — needs a quick GitHub check before committing. If 100+ stars and commits in last 30 days, promote to queue for Radar Phase 2/3.
- **Action taken:** Added to MONITOR table with promotion trigger. Logged to STATUS_AI Innovation Radar.md and STATUS_Scene Genie.md.

**Session summary:** Thin batch — one duplicate, one noise item, two real findings. ContextCompass is the only new signal worth tracking; GitHub MCP maintenance confirms existing monitor entry is current.

---

## Drop Session — April 13, 2026 — Claude Code Billing + Workflow Upgrades

**Batch source:** Perplexity / 24-hour AI dev-tool scan
**Findings evaluated:** 2 new verdicts · **Duplicates filtered:** 2 · **Noise filtered:** 0

**Duplicate log:**
- Gemini API Flex/Priority inference tiers → logged April 10 (×4 across two sessions), verdict Monitor
- Gemma 4 models (gemma-4-26b-a4-it, gemma-4-31b-a4-it) → logged April 10, verdict Keep building / no project mapping

### Claude Code Billing — Subscription Limits No Longer Cover Third-Party Harnesses
- **Verdict:** Pause and adopt (schedule research session)
- **Projects:** Agent Broker
- **Rationale:** Direct confirmation that Anthropic has decoupled subscription billing from third-party harness usage (e.g. OpenClaw now requires separate pay-as-you-go API billing). This partially closes Agent Broker research item #2 ("Research Anthropic billing policy shift") and materially validates the thesis — the cost-control problem is a deliberate policy decision, not an edge case. First principles check: credible, policy-sourced via TechCrunch, not a capability claim. Switching cost to evaluate: zero (research already queued).
- **Action taken:** Elevated Agent Broker queue items #2 and #1 to co-equal urgency. Logged to STATUS_Agent Broker.md. Added MONITOR note for open harness migration wave.

### Claude Code — Workflow and Reliability Upgrades (latest release)
- **Verdict:** Integrate when convenient
- **Projects:** AI Innovation Radar (primary), Agent Broker (secondary awareness)
- **Rationale:** Team onboarding generation and improved MCP/plugin handling are the two items with project relevance. Onboarding gen aligns with Radar Phase 2/3 pipeline standardization. MCP handling improvements reinforce Agent Broker's design assumption that MCP is a reliable primitives layer. Brief/focus modes and reliability fixes are quality-of-life with no architecture impact. Zero switching cost — Claude Code is already in use.
- **Action taken:** Logged to STATUS_AI Innovation Radar.md. Added to MONITOR table for Agent Broker (MCP layer signal).

**Session summary:** Small but signal-rich batch — billing change directly validates Agent Broker thesis, workflow upgrades are additive to the Radar's Phase 2/3 roadmap. Two obvious duplicates filtered cleanly.

---

## Drop Session — April 13, 2026 — Agent Frameworks + Model Previews (Apr 11–12)

**Batch source:** Perplexity — 24-hour AI dev tool scan (April 12–13, 2026)
**Findings evaluated:** 3 new verdicts · **Duplicates filtered:** 1 · **Noise filtered:** 0

**Duplicate log (1 item):**
- Snowflake Cortex deprecations (Claude Sonnet 3.5 / others) → Gemini deprecation pattern already logged April 10 (same conclusion: non-issue, no stack dependency). New surface, identical verdict. Not re-evaluated.

### Archon
- **Verdict:** Keep building — monitor closely
- **Projects:** AI Innovation Radar (Phase 2/3 pipeline design), Agent Broker (YAML-orchestrated agent workflows — future reference)
- **Rationale:** YAML workflow harness for deterministic AI coding with Claude Code integration. Hit #1 GitHub trending April 11 — meaningful social signal but not a durability signal. The problem it solves (non-deterministic AI coding) is real. Relevant to Phase 2/3 Radar pipeline design, but `--bare` mode + scheduled tasks already in queue cover this at lower risk. Let Archon accumulate 30–60 days of commit history before evaluating seriously.
- **Action taken:** Added to MONITOR table. Trigger: Phase 2/3 pipeline design session or 30+ days active commits + stable API surface.

### Claude Mythos Preview
- **Verdict:** Keep building
- **Projects:** Scene Genie (future model tier evaluation), Agent Broker (competitive landscape — Anthropic capability ceiling)
- **Rationale:** Restricted enterprise preview (Project Glasswing) with claimed zero-day vulnerability discovery. Not publicly accessible. No near-term integration path. Scene Genie is on Haiku for cost reasons; no active project is model-capability bottlenecked. When/if public API availability is announced, revisit for Scene Genie model tier evaluation.
- **Action taken:** Monitor. No queue or STATUS update. Trigger: public API availability or pricing announcement.

### OpenAI Codex CLI Update (Realtime V2 + MCP fixes)
- **Verdict:** Keep building
- **Projects:** Agent Broker (competitive landscape — MCP standardization signal), AI Innovation Radar (MCP ecosystem background signal)
- **Rationale:** Active stack is Claude Code; no Codex CLI dependency across any project. MCP fix is a thesis-supportive signal for Agent Broker: OpenAI reinforcing MCP as the interoperability standard strengthens the ecosystem Agent Broker operates within. No action warranted.
- **Action taken:** Awareness note. No STATUS or PRIORITY_QUEUE update.

**Session summary:** Quiet 24-hour window with three moderate-signal findings. Archon earns a MONITOR slot — it's the only item with genuine future relevance (Phase 2/3 pipeline). Claude Mythos is capability theater until public release. Codex CLI MCP investment is background-positive for Agent Broker thesis. No Pause and Adopt verdicts. Best move unchanged: PRIORITY_QUEUE #2 (verify OpenClaw) or #3 (Anthropic billing research).

---

## Drop Session — April 10, 2026 — Claude Code 2.1.92 Commands + Cost Tooling

**Batch source:** Perplexity — 24-hour AI dev tool scan (Claude Code 2.1.92, Google AI Studio Antigravity, Gemini)
**Findings evaluated:** 3 new verdicts · **Duplicates filtered:** 4 · **Noise filtered:** 0

**Duplicate log (4 items):**
- Gemini Flex/Priority tiers → logged April 6, confirmed duplicate ×4. Confirmed duplicate.
- Gemma 4 models → logged April 6, confirmed duplicate. Confirmed duplicate.
- Gemini-in-Workspace (Docs/Sheets/Slides/Drive) → logged April 10 session 2, verdict Keep building. Confirmed duplicate.
- `gemini-2.5-flash-lite-preview-09-2025` shutdown + `gemini-3-pro-preview` alias → logged April 6 (closed) + April 10 session 3. Confirmed duplicates.

### Claude Code 2.1.92 — `/tag` and `/vim` Command Removal
- **Verdict:** Keep building
- **Projects:** AI Innovation Radar (developer workflow awareness)
- **Rationale:** UX-layer change only. `/vim` requires a one-time `/config` → editor mode update if vim mode is in use. `/tag` removal has no scripted or pipeline dependency. Zero build impact. Worth a 2-minute check, not a blocker.
- **Action taken:** Awareness note. No STATUS or PRIORITY_QUEUE update. If vim mode used: run `/config` → set editor mode.

### Claude Code 2.1.92 — Bedrock Setup Wizard + Cost Insights (`/cost` improvements)
- **Verdict:** Integrate when convenient
- **Projects:** Scene Genie (API cost visibility), AI Innovation Radar (developer tooling)
- **Rationale:** Per-model cost breakdowns and cache hit visibility in `/cost` are directly useful for Scene Genie once real-user traffic begins. Bedrock wizard irrelevant (not on AWS Bedrock). Cost tooling is a built-in improvement — no new dependency, already live in 2.1.92. Log now, use when Scene Genie gets traffic.
- **Action taken:** Added to MONITOR table with Scene Genie traffic trigger. Noted in Scene Genie STATUS.

### Google AI Studio — Antigravity Coding Agent
- **Verdict:** Keep building (noise filtered)
- **Projects:** None
- **Rationale:** AI Studio-native browser coding agent. No active project uses AI Studio as a dev environment. Claude Code covers the coding agent need. Fifth+ iteration of Google "vibe-coding" framing with no evidence threshold met beyond a roundup mention. No project mapping.
- **Action taken:** None. Filtered at quality layer.

**Session summary:** Batch had high duplicate density from ongoing Gemini changelog recycling. Two new Claude Code 2.1.92 items surfaced: a trivial command removal and a genuinely useful cost instrumentation improvement for Scene Genie. Antigravity correctly filtered as noise. No PRIORITY_QUEUE position changes.

---

## Drop Session — April 10, 2026 — Gemini Alias Drift + Deprecation Deadline Check

**Batch source:** Perplexity — 24-hour AI dev tool scan (Gemini tiers, Claude Code, OpenClaw, deprecations)
**Findings evaluated:** 1 new verdict · **Duplicates filtered:** 4 · **Noise filtered:** 0

**Duplicate log (4 items):**
- Gemini Flex/Priority inference tiers → logged April 6, confirmed duplicate ×3. MONITOR table. Confirmed duplicate again.
- Claude Code MCP env vars (`CLAUDE_CODE_MCP_SERVER_NAME` / `_URL`) → logged March 30, upgraded April 3. Confirmed duplicate.
- OpenClaw 200K+ stars → logged April 3, escalated to PRIORITY_QUEUE #2. Confirmed duplicate.
- "No new Claude/Perplexity API deprecations" → scan negative, not a finding.

### Gemini 3.x Alias Drift + June 1, 2026 Flash-Lite Deprecation Deadline
- **Verdict:** Keep building — but run the deprecation check
- **Projects:** None expected — confirmation grep required
- **Rationale:** `gemini-3-pro-preview` now silently aliases to `gemini-3.1-pro-preview`; Gemini 2.0/2.5-Flash-Lite variants deprecated with June 1, 2026 hard cutoff. Prior April 6 check confirmed no stack dependency on `gemini-2.5-flash-lite-preview-09-2025` — this is the same answer for the same reason, but the June 1 deadline and alias drift make a 5-minute confirmation grep worth running before closing. No active project is expected to touch these strings. Scene Genie is Anthropic Haiku. All others have no Gemini model calls.
- **Action taken:** Added to PRIORITY_QUEUE ACT NOW as a fast-close item (#4a — 5-minute grep). June 1, 2026 deadline logged.

**Session summary:** High duplicate rate (4/5 items) — Radar memory working correctly. One new finding: a real deprecation deadline (June 1) with a silent failure mode (alias drift), but almost certainly a non-issue given the stack. Worth 5 minutes to confirm and close before the deadline, not worth slowing down active work.

---

## Drop Session — April 10, 2026 — Claude Code Policy + Google Workspace + ADK

**Batch source:** Perplexity — 24-hour AI dev tool scan (Claude Code, Google Workspace, GitHub, agent frameworks)
**Findings evaluated:** 3 new verdicts · **Duplicates filtered:** 3 · **Noise filtered:** 1

**Duplicate log (3 items):**
- `disableSkillShellExecution` → logged April 7, verdict Keep building. Confirmed duplicate.
- MCP result-size override 500K chars → logged April 7, verdict Integrate when convenient. Confirmed duplicate.
- Claude Code ecosystem plugins (`claude-hud`, `last30days-skill`, etc.) → subsumed by April 8 Monitor entry (Claude Code ecosystem traction wave — verification required). No new evidence meets verification threshold. No new verdict.

**Noise filter log:**
- "No breaking model changes in your core stack" → informational scan negative. Not a finding.

### Claude Code 2.1.91/92 — `forceRemoteSettingsRefresh` + Managed Settings Policy
- **Verdict:** Keep building
- **Projects:** None
- **Rationale:** Org-managed policy enforcement change. Solo builder stack — no org constraints in play, no cached config behavior relied upon. Enterprise-facing change, zero solo-builder impact. `disableSkillShellExecution` from the same release (already logged April 7) was the only 2.1.91/92 item with solo-builder relevance.
- **Action taken:** Awareness note only. No STATUS or PRIORITY_QUEUE update.

### Gemini-in-Workspace Beta — Docs, Sheets, Slides, Drive
- **Verdict:** Keep building
- **Projects:** Vehicle Inspection Agent (peripheral — Sheets logging context), Energy Codes App (future architecture consideration)
- **Rationale:** No active project uses Workspace as a core delivery surface. One-Touch DVIR uses Sheets but is already built and waiting on OAuth authorization — not a Sheets AI feature problem. Real and broad rollout but solves problems in a different layer. Revisit when Energy Codes App enters architecture phase.
- **Action taken:** Added to MONITOR table with Energy Codes App trigger.

### Google Agent Development Kit (ADK) — Vertex AI + Gemini
- **Verdict:** Keep building
- **Projects:** Agent Broker (competitive landscape only — fold into existing research)
- **Rationale:** Single-provider (Google/Vertex AI) by design — the exact architectural constraint Agent Broker operates above. Less compelling than Microsoft Agent Framework (multi-provider, MCP/A2A native) for the Agent Broker thesis, and Microsoft Framework is already #5 in the queue. ADK adds 15 minutes to existing competitive landscape research scope, not a new queue item.
- **Action taken:** Folded into Agent Broker competitive landscape research note. No new queue item. No STATUS file update.

**Session summary:** Clean filter pass — 3 Keep building verdicts, 3 duplicates caught, 1 scan negative. The Workspace AI wave is real but lands in the wrong layer for any active project right now. ADK is the least interesting entry in the multi-agent framework competitive pile. No queue changes. Best move unchanged: #2 (verify OpenClaw) or #3 (Anthropic billing research).

---

## Drop Session — April 10, 2026 — Claude Code v2.1.81 + Gemini API Batch

**Batch source:** Perplexity — 24-hour AI dev tool scan (April 9–10)
**Findings evaluated:** 3 new verdicts · **Duplicates filtered:** 3 · **Noise filtered:** 1

**Duplicate log (3 items — all previously closed):**
- Gemini Flex/Priority tiers → logged April 6, verdict Monitor (Agent Broker). Confirmed duplicate.
- Gemma 4 models (`gemma-4-26b-a4b-it`, `gemma-4-31b-a4b-it`) → logged April 6, verdict Monitor. Confirmed duplicate.
- `gemini-2.5-flash-lite-preview-09-2025` shutdown → confirmed non-issue April 6, closed. Confirmed duplicate.

**Noise filter log:**
- Claude Code leak → 100K-star clean-room rewrite community event. Social signal, not a tool. Fails quality filter (no documented capability, no maintenance track record, unverified quality). Subsumed by existing Monitor entry on Claude Code ecosystem traction wave (April 8). Not logged as a finding.

### Claude Code v2.1.81 — `--bare` mode + MCP OAuth for CIMD/SEP-991
- **Verdict:** Integrate when convenient
- **Projects:** AI Innovation Radar (Phase 2/3 scripted pipeline design), Agent Broker (MCP auth architecture reference — upgrades April 3 monitor entry to production-confirmed)
- **Rationale:** `--bare` strips hooks, LSP, plugin sync, and skill directory walks from scripted `-p` calls — directly relevant to any Phase 2/3 automated pipeline invoking Claude Code headlessly. Zero switching cost (it's a flag). MCP OAuth CIMD/SEP-991 support upgrades the April 3 Agent Broker auth reference from "spec support" to "production shipped." Both fold naturally into next relevant build sessions — no reason to stop active work.
- **Action taken:** Noted in AI Innovation Radar STATUS. April 3 Agent Broker MCP OAuth monitor entry upgraded to production-confirmed status in Agent Broker STATUS.

### claudefa.st — Claude Code changelog tracking source
- **Verdict:** Integrate when convenient
- **Projects:** AI Innovation Radar (Drop workflow quality)
- **Rationale:** Dedicated changelog mirror for granular Claude Code version notes. Sharper signal source than scattered social posts for future Drop sessions. Qualifies as a Radar meta-improvement (operating rule #5). Zero integration cost — a reference/bookmark, not a tool.
- **Action taken:** Logged in AI Innovation Radar STATUS as workflow upgrade. Noted as explicit target for Perplexity Custom Skill build (#7 in queue).

**Session summary:** High duplicate rate (3/7 items) confirms institutional memory working correctly. Three genuine new items: one operational improvement (`--bare` mode) with direct Phase 2/3 relevance, one source discovery (claudefa.st), and one community event correctly filtered as noise. No PRIORITY_QUEUE position changes warranted — best move remains #2 (verify OpenClaw) or #3 (Anthropic billing research).

---

## Drop Session — April 9, 2026 — 24-Hour Quiet Scan (April 8–9)

**Batch source:** Perplexity — 24-hour scan, April 8–9, 2026
**Findings evaluated:** 1 new verdict · **Clean negatives / noise filtered:** 2 (Zencoder Zenflow Work, service incident) · **Scan negative confirmed:** 1 (no major releases in window)

**Noise filter log:**
- Claude Sonnet 4.6 service incident (April 9, resolved) → operational noise, incident closed, no stack impact. Not logged as finding.
- Zencoder Zenflow Work → enterprise Jira/Slack/GWorkspace orchestration. Not solo-builder relevant. Fails quality filter for stack applicability. Not logged.
- "No new Gemini/Perplexity/GitHub releases" → scan negative, confirms filter working correctly.

### Claude Code — Dynamic MCP Tool Updates (`list_changed` notifications)
- **Verdict:** Integrate when convenient
- **Projects:** AI Innovation Radar (Phase 2/3 MCP architecture), all projects using Claude Code + MCP
- **Rationale:** MCP servers can now push live tool/prompt list updates mid-session without reconnect. Production, documented, active maintenance confirmed — passes quality filter. Minor but real quality-of-life improvement and a useful Phase 2/3 building block for any MCP server whose tool list evolves. Zero switching cost; already live. Subordinate to the Phase 2/3 gate test (#1 in PRIORITY_QUEUE) — no independent action warranted yet.
- **Action taken:** Noted for Phase 2/3 design session. No PRIORITY_QUEUE position change.

**Session summary:** Quiet 24-hour window. High filter rate — 1 finding through out of 4 items, and that finding is a minor convenience improvement, not a directional signal. Best move unchanged: test Claude Code computer use with Perplexity (#1).

---

## Drop Session — April 8, 2026 — Claude Code Week 14 + Gemini + GitHub Traction Wave

**Batch source:** Perplexity — Claude Code Week 14 changelog, Gemini API changelog, GitHub traction roundup
**Findings evaluated:** 2 new verdicts · **Duplicates filtered:** 8 · **Below threshold:** 1 (included in Monitor with scan flag)

**Duplicate log (8 items — all correctly handled in prior sessions):**
- Claude Code computer use → logged April 7, verdict Pause and adopt, PRIORITY_QUEUE #1
- MCP result-size override (500K chars) → logged April 7, verdict Integrate when convenient
- Plugin executables on PATH → logged April 7, verdict Integrate when convenient
- `disableSkillShellExecution` → logged April 7, verdict Keep building
- Gemini Flex/Priority tiers → logged April 6, confirmed duplicate ×3
- Gemma 4 models → logged April 6, confirmed duplicate ×3
- `gemini-2.5-flash-lite-preview-09-2025` shutdown → confirmed non-issue April 6, closed
- `gemini-3.1-flash-live-preview` (audio-to-audio) → logged March 30, already in Scene Genie STATUS

### Claude Code — Thinking Summaries Off by Default (Interactive Sessions)
- **Verdict:** Keep building
- **Projects:** AI Innovation Radar (Phase 2/3 awareness only)
- **Rationale:** Display behavior change only — thinking still runs, summaries now suppressed in interactive terminal UI by default. No active workflow depends on reading thinking summaries as a signal. Consistent with `--bare` scripted mode design for Phase 2/3 automated pipelines. If you've been using thinking summaries as a visual sanity check during sessions, they're gone — re-enable via config if desired. Zero breaking impact.
- **Action taken:** Note for awareness. No STATUS updates, no PRIORITY_QUEUE changes.

### GitHub Traction Wave — Claude Code Ecosystem (Skills / Memory / Multi-Agent Harnesses)
- **Verdict:** Monitor (below threshold — verification required before acting)
- **Projects:** AI Innovation Radar (Phase 2/3 primitives), Agent Broker (competitive/foundation landscape)
- **Rationale:** Real category signal — community is converging on a wave of Claude Code skill frameworks, memory systems, security layers, and multi-agent coordination tooling. Sourced from YouTube/Facebook roundup coverage with no direct GitHub URLs, star counts, or maintenance data confirmed. Quality filter not met for individual repos. The category matters for Phase 2/3 Radar design and Agent Broker architecture, but individual repos can't be verdicted without a direct scan. 20-minute GitHub search ("Claude Code skills," "Claude Code memory," "Claude Code multi-agent," sorted by stars, last 30 days) would resolve this.
- **Action taken:** Added to PRIORITY_QUEUE Monitor table with targeted scan flag.

**Session summary:** 80% duplicate rate — the Radar's institutional memory is working correctly. High-volume scan, high filter, 2 items through. Neither rises above Keep building / Monitor. The thinking summaries change is the only item with any potential workflow impact and it's minor. The GitHub traction wave is the most interesting signal but needs a 20-minute verification pass before it can be acted on. Best move still hasn't changed: test Claude Code computer use with Perplexity (#1).

---

## Drop Session — April 8, 2026 — GitHub Trending + Gemini/Google (Catch-up Batch)

**Batch source:** Perplexity — GitHub trending + Gemini API / Google AI scan (April 7–8)
**Findings evaluated:** 2 new (Onlook, agent-zero) · **Duplicates filtered:** 2 (Gemma 4, Flex/Priority tiers — both already logged April 6/7) · **Noise/already closed:** 2 (Gemini flash-lite deprecation — closed April 6; Snowflake Cortex deprecation — no stack dependency) · **Clean negatives (not logged):** 0

**Duplicate check:** Gemma 4 models logged April 6 (verdict Monitor, Agent Broker) — confirmed same models, minor model ID typo corrected in prior entry. Flex/Priority tiers logged April 6 (verdict Monitor, Agent Broker) — confirmed same announcement, no new information.

### onlook-dev/onlook ("Cursor for Designers")
- **Verdict:** Monitor
- **Projects:** Scene Genie (Phase 2 UI), Energy Codes App (future UI phase)
- **Rationale:** Open-source visual AI coding editor for React apps, 15K+ stars, active community — passes quality filter. Genuine new layer in the AI coding stack targeting designers doing React work. Not a thin wrapper. No active project has a UI iteration blocker this addresses right now — Scene Genie frontend polish items are nearly done, Energy Codes App isn't in a heavy UI phase. First Principles: real capability, wrong timing. File and revisit when either project enters active visual UI iteration work.
- **Action taken:** Added to PRIORITY_QUEUE Monitor table. No STATUS file updates.

### frdel/agent-zero
- **Verdict:** Monitor
- **Projects:** Agent Broker
- **Rationale:** Open-source Python autonomous agent framework, 8K+ stars — passes quality filter. Traction is real but "autonomous coding agents" is broad; unclear how this maps to Agent Broker's specific thesis (cross-provider budget enforcement, model routing). Needs the same verification treatment as OpenClaw and Microsoft Agent Framework already in the queue. Don't stack a fourth separate "verify this framework" task — fold into the existing competitive landscape research when those are resolved. If agent-zero turns out to be autonomous *coding* agents (not routing/budget agents), overlap with Agent Broker may be minimal.
- **Action taken:** Added to PRIORITY_QUEUE Monitor table. Folded into existing Agent Broker competitive landscape research items — no new queue item added.

**Session summary:** Lean batch. Two genuine new finds (Onlook and agent-zero) both clear quality filter but land at Monitor — no active blocker is addressed, and the Agent Broker competitive queue is already full. Two duplicates caught cleanly by the Radar's institutional memory. Two noise items filtered (both already closed or out of stack). No PRIORITY_QUEUE position changes needed. Keep building.

---

## Drop Session — April 7, 2026 — Remote Base / Embedded (Batch 2)

**Batch source:** Manual — Espressif release announcement + Freematics blog
**Findings evaluated:** 2 · **Duplicates filtered:** 0 · **Clean negatives (not logged):** everything else in the batch

**Duplicate check:** ESP-IDF was noise-filtered in the March 31 Remote Base batch as "esp-idf background SDK" with no version specificity — ESP-IDF v6.0 as a named stable release is new and distinct. The Freematics ONE+ Arduino library update (SIM7600/SIM7070 auto-detect, improved telelogger) was not present in any prior batch; the March 31 entry covered only the firmware_v5 datalogger branch reference. Both items cleared the duplicate check.

### ESP-IDF v6.0
- **Verdict:** Integrate when convenient
- **Projects:** Remote Base
- **Rationale:** Stable release from Espressif (~March 27, 2026) for the exact chip Remote Base runs on. The standout feature for this portfolio is the **MCP Server for AI tool integration** — ESP-IDF now ships a native MCP server, meaning Claude Code can connect directly to ESP32 build/flash/monitor tooling. For a solo builder on a hardware project, AI-assisted firmware development directly on the target chip is a genuine workflow improvement worth a 30-minute evaluation. Secondary features (EIM installer for easier setup, Picolibc as a lighter C library, PSA Crypto, WPA3) are solid production improvements but not Remote Base blockers. Safe bootloader OTA on ESP32-C5/C61 is chip-specific and may not apply to the Freematics ONE+ hardware directly. First Principles: this is a versioned stable SDK release with documented features — evidence-backed, not marketing. Even if the MCP Server integration proves limited in practice, v6.0 is the right SDK baseline to start a new firmware project against. Action: confirm ESP-IDF version at next firmware session setup; evaluate MCP Server integration with Cowork/Claude Code (30 min max — is it working today?). Note: PlatformIO/Arduino IDE toolchain wrappers may not yet expose v6.0 — check.
- **Action taken:** Logged to Remote Base STATUS Relevant Innovations. No PRIORITY_QUEUE change — fits within existing "next firmware session setup" cadence.

### Freematics ONE+ Arduino Library Update
- **Verdict:** Integrate when convenient
- **Projects:** Remote Base
- **Rationale:** Update to the canonical Freematics ONE+ Arduino library — the same codebase the March 31 firmware_v5 entry pointed to as the starting reference. Key new feature: **auto-detect SIM7600/SIM7070 cellular modules**. The Hologram IoT SIM running on SIMCOM hardware is one of Remote Base's active blockers — if the Freematics ONE+ Model H uses SIM7600 or SIM7070 (common in this hardware family), auto-detection reduces implementation work Bob would otherwise have to write and debug manually. Improved telelogger with BLE/WiFi/cellular switching is directly relevant — Remote Base needs reliable Hologram cellular, and a tested switching layer is better than building one from scratch. iOS/Android app support is out of scope for Remote Base but signals active maintenance. Zero switching cost — this is an update to the library already on the stack, not a new dependency. First Principles: this is a production update to hardware-vendor-maintained library; the cellular module detection feature addresses a documented blocker. Action: pull latest Freematics library at next firmware session; confirm whether Freematics ONE+ Model H uses SIM7600 or SIM7070 — if yes, auto-detect is an immediate active improvement to the cellular initialization layer.
- **Action taken:** Logged to Remote Base STATUS Relevant Innovations.

**Session summary:** Two clean finds, both new (confirmed not duplicates), both "integrate when convenient." Neither rises to "pause and adopt" — Remote Base has no working baseline yet and the right move is still to get J1939 PGNs reading first. The ESP-IDF v6.0 MCP Server is the most interesting signal: it's a new AI-assisted firmware development primitive worth a 30-minute evaluation at the next session setup. The Freematics library update is straightforward — pull it, check the cellular module, confirm auto-detect applies. Both items are pointers that make the next firmware session marginally more efficient; neither changes the primary blocker or the project trajectory.

---

## Drop Session — April 7, 2026 — Claude/Anthropic (2) — API Deprecation + Claude Code 2.1.92 Remainder

**Batch source:** Manual — Anthropic API changelog + Claude Code 2.1.92 changelog (remaining unlogged items)
**Findings evaluated:** 2 · **Noise filtered:** 1 (Bedrock setup wizard — Bob uses Claude API directly, not AWS Bedrock; no portfolio impact)

### Claude API — Message Batches Deprecation (Hard Deadline: April 30, 2026)
- **Verdict:** Keep building — confirmed non-issue for Scene Genie · ACT NOW (verify)
- **Projects:** Scene Genie (stack check required) · All API projects (awareness)
- **Rationale:** The 1M-token beta for the Message Batches API on `claude-sonnet-4-5` and `claude-sonnet-4` (older models) retires April 30, 2026. Any project calling `client.messages.batches.*` or `beta.messages.batches` against those model strings must migrate or stop using batch mode by that date. First Principles check: Scene Genie is a real-time app (users expect instant results) — batch processing would be architecturally unusual. Stack check confirmed: grepped `C:\Users\Bob\Desktop\Scene-Genie-2.0\server\` for "batches", "message_batches", and "beta.messages.batches" excluding node_modules — **zero matches in application code**. Scene Genie's server calls `claude-haiku-4-5-20251001` via standard `messages.create()` only. No batch API usage anywhere in the codebase. Separate positive signal: `max_tokens` cap raised to 300K for Opus 4.6 and Sonnet 4.6 — relevant if any future project needs very long single-turn outputs, but no current project is affected. Deadline still warrants a 15-minute explicit verification pass to close it formally.
- **Action taken:** Scene Genie codebase grepped and confirmed clean. New ACT NOW #4 added to PRIORITY_QUEUE.md for formal close-out before April 30 hard deadline.

### Claude Code 2.1.92 — Remaining Unlogged Items
- **Verdict:** Keep building (infrastructure hardening — passive benefit across all projects)
- **Projects:** AI Innovation Radar (Phase 2/3 automation relevance) · All projects (passive)
- **Rationale:** Five items from 2.1.92 not yet logged. Evaluated as a group since they share a verdict tier. (1) **Fail-closed remote settings refresh** — if the settings endpoint is unreachable, Claude Code now fails closed (restrictive) rather than open. Relevant to Radar Phase 2/3 scheduled unattended scans: a network hiccup won't silently expand permissions. Passive safety improvement. (2) **Faster large-file writes** — directly benefits any session working with large files; OUTCOMES.md is already 300+ lines and growing. Passive performance improvement for all Radar file operations. (3) **Multi-line deep links** — enables linking to specific line ranges, not just files. Useful for referencing specific STATUS or OUTCOMES sections in future Radar tooling. Low immediate impact, good Phase 2/3 primitive. (4) **`disableSkillShellExecution`** — new setting that blocks shell execution within skills. Relevant if Bob ever packages Radar workflows as a distributable plugin or shares the Radar with others. No current impact to solo use. (5) **Removed `/tag` and `/vim` commands** — potential breaking change for any workflow or documentation that references these commands. First Principles check: neither command appears in any of Bob's project STATUS files, OUTCOMES log, or documented workflows. Clean break — no portfolio impact. All five items pass quality filter as confirmed changelog entries in a production tool. None individually rises above "keep building" — no switching cost, no action required. Collectively they confirm 2.1.92 is a solid upgrade worth staying current on.
- **Action taken:** Logged for record. No STATUS file updates required. Confirms upgrade recommendation from April 6 session remains correct. No new PRIORITY_QUEUE entries.

**Session summary:** Two items evaluated, both resolved cleanly. The Message Batches deprecation is the only time-sensitive item and Scene Genie is confirmed clean on first pass — but the April 30 hard deadline warrants a formal 15-minute verification close-out (new PRIORITY_QUEUE #4). The 2.1.92 remainder is quiet infrastructure hardening with no action required. The positive news — 300K `max_tokens` for Opus 4.6/Sonnet 4.6 — has no current project application but is good capability headroom to know about. Keep building.

---

## Drop Session — April 7, 2026 — Gemini/Google AI Batch (2)

**Batch source:** Perplexity — Gemini/Google AI scan (Gemma 4 models, Flex/Priority tiers, Gemini CLI v0.36.0)
**Findings evaluated:** 0 new verdicts · **Duplicates filtered:** 3 · **Below threshold:** 1 · **Clean negatives:** 7 (Workspace, Chrome, AI Studio, Gemini apps, extensions, Deep Think, Gems — all confirmed quiet this week)

**Duplicate log:**
- **Gemma 4 models** (`gemma-4-26b-a4b-it`, `gemma-4-31b-a4b-it`) — already logged April 6, verdict Monitor (Agent Broker). Note: the April 6 log had a minor typo in the model IDs (dropped the `b` in `a4b`) — same models confirmed via web search. Existing verdict stands.
- **Gemini API Flex/Priority inference tiers** — already logged April 6, verdict Monitor (Agent Broker — pricing architecture signal). No new information.
- **Gemini CLI plan mode** — already logged March 31, verdict Integrate when convenient (AI Innovation Radar) / Monitor (Agent Broker). In PRIORITY_QUEUE Monitor section.

**Below threshold:**
- **Gemini CLI v0.36.0 — git worktree isolation** — genuine new feature not previously logged. Enables parallel isolated repo sessions in Gemini CLI. Below threshold for this portfolio: Remote Base is firmware (not Gemini CLI territory), Scene Genie is live/polish phase, Agent Broker has no code yet, Energy Codes App isn't at multi-branch parallel session work. Real capability, wrong timing. File as ambient awareness — revisit if Agent Broker enters active multi-branch build phase.

**Session summary:** Clean sweep — everything in this batch was already captured or below threshold. The Radar's duplicate detection is working correctly. Deep Think confirmed Ultra-only, correctly skipped. No new actions, no STATUS updates, no PRIORITY_QUEUE changes. Correct response: keep building.

---

## Drop Session — April 7, 2026 — Claude/Anthropic Ecosystem Batch

**Batch source:** Perplexity — Claude/Anthropic ecosystem scan (billing changes, Claude Code changelog, MCP, API pricing, community)
**Findings evaluated:** 2 · **Historical/duplicate filtered:** 1 (Claude Code v2.1.78/v2.1.81 — both older than v2.1.85 already logged March 30; current recommended version is 2.1.92) · **Clean negatives (not logged):** 3 (MCP no new releases, community no new tools/configs, API pricing unchanged — confirms Scene Genie cost baseline stable at $3/$15 per million tokens Sonnet input/output)

### Anthropic Billing Model Shift — Flat Plan Restrictions for Agent Workflows
- **Verdict:** Pause and adopt for evaluation (Agent Broker) · Keep building (all other projects — unaffected)
- **Projects:** Agent Broker
- **Rationale:** Anthropic restricted Claude Pro/Max subscribers from running OpenClaw and third-party agents under flat-plan pricing, shifting heavy agent users to pay-as-you-go billing that can reach 50x the flat rate. First Principles check: this is confirmed policy, not hype. Anthropic is now explicitly separating "personal assistant" usage from "autonomous agent" usage in their pricing model. Dual effect on Agent Broker: (1) **Thesis validation** — users are actively being hit with cost spikes from agent workflows. The pain Agent Broker is designed to solve is real and Anthropic just surfaced it publicly. (2) **Threat escalation** — Anthropic is building billing controls at the platform layer, adjacent to what Agent Broker does. The strategic question sharpens: how much runway does Agent Broker have before Anthropic closes this natively? Critical scope note: this restriction applies to Pro/Max *subscriber* accounts running third-party agents — not to API customers. Scene Genie, Energy Codes App, and Remote Base all use the API server-side and are completely unaffected. Agent Broker's target customers are API developers, but this policy signals where Anthropic's attention and billing architecture are heading at every tier. Research required before any Agent Broker architecture work: (1) Exact policy terms — what triggers pay-as-you-go threshold? (2) Any signals of this extending to API customers? (3) Does this change Agent Broker's market sizing or urgency calculus?
- **Action taken:** Logged to Agent Broker STATUS. New #3 item added to PRIORITY_QUEUE (ACT NOW). Escalates existing competitive validation urgency.

### Claude Code Source Leak + "Claude Code Unlocked" Malware Bait
- **Verdict:** Keep building — hygiene note, no project impact
- **Projects:** All (awareness only)
- **Rationale:** March 31 npm packaging error exposed 512k+ lines of Claude Code source code. No Anthropic security breach confirmed. Separately, cybercriminals are distributing fake "Claude Code Unlocked" packages that install Vidar infostealer malware as a supply chain attack. First Principles check: the real risk is supply chain — someone installs a fake package. None of Bob's projects have this exposure. Active API projects (Scene Genie, Energy Codes App) make server-side Anthropic API calls; Remote Base is firmware. Risk is real in general, zero for this portfolio. One rule: only install Claude Code from the official `@anthropic-ai/claude-code` npm package. Never install "unlocked," "enhanced," or unofficial Claude Code variants.
- **Action taken:** Hygiene note logged. No STATUS file updates required. No project impact.

**Session summary:** One real signal in an otherwise quiet week. The billing model shift is Agent Broker's most direct market validation to date — not because Anthropic announced a new capability, but because they revealed the pain explicitly through a pricing policy. The strategic clock is clearer now. All active build projects (Scene Genie, Remote Base, Energy Codes App) are unaffected and confirmed clean. API pricing stable — no cost baseline changes.

---

## Drop Session — April 7, 2026 — AI Dev Tools / Claude Code / Google Workspace

**Batch source:** Perplexity — AI dev tools scan (Claude Code computer use, scripted mode, MCP overrides, Google Workspace GA)
**Findings evaluated:** 6 · **Duplicates filtered:** 1 (OpenClaw 210K — already logged April 3) · **Noise filtered:** 3 (Google Workspace Chat API, Meet Smart Notes API, Apps Script deprecation — no active project impact)

### Claude Code — Native Computer Use in the CLI
- **Verdict:** Pause and adopt for evaluation
- **Projects:** AI Innovation Radar (Phase 2/3 — Drop automation, scheduled intelligence)
- **Rationale:** Claude Code can now open native apps, click through GUI workflows, take screenshots, and verify changes end-to-end from the terminal. Research preview status. The Radar-specific implication: this could enable autonomous Drop sessions — Claude Code drives Perplexity, runs the scout prompt, reads results, evaluates, and writes to OUTCOMES.md and STATUS files without a human relay step. That is exactly Phase 2/3. But it may also be a parallel path alongside scheduled MCP tasks — MCP for API-reachable sources, computer use for GUI-only surfaces. The Phase 2/3 architecture question needs a deliberate answer before building: which layer handles which part of the Radar's automation workflow? Don't build yet — think first.
- **Action taken:** Logged to AI Innovation Radar STATUS as Phase 2/3 design decision item. Explicit evaluate-before-build flag set.

### Claude Code — MCP Tool Result-Size Override (500K chars) + Plugin Executables
- **Verdict:** Integrate when convenient (Phase 2/3) — upgrades April 6 Batch 1 entry
- **Projects:** AI Innovation Radar
- **Rationale:** Confirms and extends the `_meta["anthropic/maxResultSizeChars"]` primitive logged yesterday — ceiling is 500K chars, large enough to pass the full OUTCOMES.md through an MCP tool result. Plugin executables in `bin/` add composability for scheduled Radar scan tooling. Higher confidence in Phase 2/3 design primitives, no new action.
- **Action taken:** No new STATUS write — upgrades yesterday's entry. Noted here for record.

### Claude Code — `--bare` Scripted Mode + `--channels` Approval Relay
- **Verdict:** Integrate when convenient (Phase 2/3)
- **Projects:** AI Innovation Radar
- **Rationale:** `--bare` gives clean parseable output from scripted `-p` sessions — directly useful for automated Radar scan pipelines. `--channels` relays permission approvals to a remote endpoint (phone), solving the "automated scan hits a permission gate at 2am" failure mode. Both are Phase 2/3 design primitives.
- **Action taken:** Logged to AI Innovation Radar STATUS for Phase 2/3 design reference.

**Session summary:** Claude Code is on a meaningful capability run — three consecutive entries mapping to Radar Phase 2/3, with native computer use earning the first "Pause and adopt for evaluation" verdict in weeks. The Phase 2/3 architecture question is now live: computer use vs. scheduled MCP tasks vs. both. Answer that before building. All Google Workspace items and the OpenClaw duplicate filtered cleanly.

---

## Drop Session — April 6, 2026 (Batch 2) — Weekend Scan / April 4–5

**Batch source:** Perplexity — weekend AI dev tools scan (April 4–5, 2026)
**Findings evaluated:** 2 · **Duplicates filtered:** 1 (Gemma 4 models — logged April 6 Batch 1) · **Noise filtered:** 2 (clean negatives — no traction, no breaking changes)

### Netflix void-model — VLM Video Object Deletion
- **Verdict:** Monitor
- **Projects:** Vehicle Inspection Agent
- **Rationale:** Open-source VLM reasoning tool for identifying and deleting objects from video frames, released by Netflix. Not a direct fit for VIA (deletion ≠ detection), but the underlying pattern — VLM reasoning applied to specific objects within video frames — is in VIA's design space. Signals that VLM-over-video tooling is maturing from research into usable open-source. File for VIA architecture phase.
- **Action taken:** Logged to Vehicle Inspection Agent STATUS. No action now.

### Claude Opus 4.6 — Elevated Errors (April 3, Under Resolution)
- **Verdict:** Keep building — confirmed non-issue
- **Projects:** None
- **Rationale:** Scene Genie runs on `claude-haiku-4-5-20251001`. No active project uses Opus 4.6. Stack check passed. Scene Genie's existing rate limiting and error handling is the right mitigation regardless of which model tier has an incident.
- **Action taken:** None. Hygiene confirmation only.

**Session summary:** Lowest-signal batch to date — correct for a weekend scan. One genuine new find (void-model → VIA watchlist). One hygiene confirmation. Everything else filtered. Correct response: keep building.

---

## Drop Session — April 6, 2026 — AI Dev Tools / Claude Code / Gemini API

**Batch source:** Perplexity — AI dev tools scan (Claude Code 2.1.90–2.1.92, Gemini API inference tiers, Gemma models, deprecation)
**Findings evaluated:** 5 · **Duplicates filtered:** 0 · **Noise filtered:** 1 (Claude Code 2.1.90 `/powerup` — onboarding feature, superseded by 2.1.92)

### Claude Code 2.1.92 — Hook Semantics Fix + tmux Subagent Fix + Cost Breakdowns
- **Verdict:** Integrate when convenient
- **Projects:** AI Innovation Radar (Phase 2/3 scheduled tasks), Scene Genie (cost visibility)
- **Rationale:** Hook semantics fix and tmux subagent failure fix are directly relevant to multi-pane/background agent workflows that Radar Phase 2/3 scheduled scans will depend on — these were silent failure modes. Per-model cache-hit cost breakdowns in `/cost` give Bob visibility into what Haiku calls in Scene Genie actually cost vs. what cache hits save. Plugin MCP connection fix is passive stability improvement for the Cowork stack. Upgrade if not already on 2.1.92.
- **Action taken:** Logged to AI Innovation Radar STATUS. Upgrade Claude Code recommended.

### Gemini API — Flex + Priority Inference Tiers + New Gemma Models (`gemma-4-26b-a4-it`, `gemma-4-31b-a4-it`)
- **Verdict:** Monitor (Agent Broker — thesis + architecture signal) · Keep building (all others)
- **Projects:** Agent Broker
- **Rationale:** Flex (lower cost, higher latency tolerance) and Priority (faster, higher cost) tiers mean providers are now competing on *pricing architecture*, not just model capability. A routing layer could assign workloads by latency tolerance and cost target — not just model selection. This adds a new dimension to Agent Broker's budget enforcement layer design. File alongside Gemini prepay/postpay billing note (already in Agent Broker STATUS). Gemma models are open-weight local options — no immediate project impact but relevant if Agent Broker ever needs a local/cheap tier.
- **Action taken:** Logged to Agent Broker STATUS.

### Gemini API — `gemini-2.5-flash-lite-preview-09-2025` Shutdown (Breaking Change)
- **Verdict:** Keep building — confirmed non-issue
- **Projects:** None
- **Rationale:** Stack check passed. Scene Genie uses Anthropic API + Google Neural2 TTS — no Gemini dependency. All other projects confirmed clean. Migration target is `gemini-3.1-flash-lite-preview` for anyone affected. Model churn pattern continues — reaffirms the "don't pin to preview model strings" hygiene note from April 3.
- **Action taken:** No action. Dismissed.

### Claude Code 2.1.91 — MCP Tool-Result Persistence (`_meta["anthropic/maxResultSizeChars"]`)
- **Verdict:** Integrate when convenient (AI Innovation Radar Phase 2/3)
- **Projects:** AI Innovation Radar
- **Rationale:** MCP tool results can now declare a max size via metadata, preventing silent truncation of large schemas or rich tool outputs. Directly relevant to Radar Phase 2/3 scheduled intelligence workflows — autonomous Radar scans that pass full STATUS files, OUTCOMES log content, or large search results through MCP will need this to avoid information loss. Not an action item now, but the right primitive to design around.
- **Action taken:** Logged to AI Innovation Radar STATUS for Phase 2/3 design reference.

**Session summary:** Clean batch, good signal-to-noise. No stack-breaking changes. Key upgrade: Claude Code 2.1.92 for hook/tmux fixes relevant to Radar Phase 2/3. Key strategic signal: Gemini's Flex/Priority inference tiers confirm that provider pricing architecture is evolving in exactly the direction Agent Broker is designed to operate above — routing by latency tolerance and cost target, not just model capability. Model deprecation churn continues as expected.

---

## Drop Session — April 3, 2026 — AI Dev Tools / Copilot / Claude Code / Gemini

**Batch source:** Perplexity — AI dev tools scan (GitHub Copilot, Claude Code, Gemini API, OpenClaw)
**Findings evaluated:** 5 · **Duplicates filtered:** 1 (Gemini 24-hr session resumption — already logged Batch 2/March 30) · **Noise filtered:** 0

### GitHub Copilot — Gemini 3 Pro Deprecated (March 26, 2026)
- **Verdict:** Keep building
- **Projects:** Dev workflow only (no active project code impact)
- **Rationale:** Gemini 3 Pro removed from all Copilot surfaces (chat, inline edits, ask/agent modes, completions). None of Bob's production stacks have a Copilot-Gemini dependency. Dev workflow impact only if Gemini routing was in active use. Broader signal: model availability is volatile — don't build hard dependencies on specific model strings without a fallback. Scene Genie and Energy Codes App both have direct API dependencies worth keeping an eye on as this pattern continues.
- **Action taken:** No STATUS file update. Monitor for similar deprecation patterns affecting project stacks.

### Claude Code — `--mcp-config` Policy Enforcement + PreToolUse/AskUserQuestion (Headless)
- **Verdict:** Integrate when convenient
- **Projects:** Agent Broker, AI Innovation Radar
- **Rationale:** PreToolUse hook satisfying `AskUserQuestion` via `updatedInput` + `permissionDecision: "allow"` is now confirmed production-stable (previously logged March 30 as experimental). This is the hook Agent Broker would use to intercept and route prompts — confirmed foundation, not beta pattern. `--mcp-config` policy enforcement fix is a reliability prerequisite for Radar Phase 2/3 scheduled MCP task setup.
- **Action taken:** Agent Broker STATUS updated — PreToolUse/AskUserQuestion marked confirmed production. AI Innovation Radar STATUS updated — `--mcp-config` fix noted for Phase 2 setup.

### Claude Code — MCP OAuth (Client ID Metadata Document) + Plugin Freshness
- **Verdict:** Integrate when convenient
- **Projects:** AI Innovation Radar, Agent Broker
- **Rationale:** Plugin freshness improvements passively improve Cowork/Radar tooling stability — no action needed. MCP OAuth via Client ID Metadata Document is the right auth spec reference for Agent Broker's routing layer design when it reaches the auth phase.
- **Action taken:** AI Innovation Radar STATUS updated — plugin freshness noted as passive stability improvement. Agent Broker STATUS updated — MCP OAuth spec filed as routing layer auth reference.

### OpenClaw — Star Surge 9K → 210K (Traction Escalation)
- **Verdict:** Monitor — high urgency, verification required (upgrading from March 30 "Monitor pending verification")
- **Projects:** Agent Broker, AI Innovation Radar
- **Rationale:** First logged March 30 with "rapid star growth — monitor pending verification." 210K+ stars in days is a significant traction escalation. ByteBytego coverage adds credibility but doesn't confirm technical quality. At this star count, the community is clearly responding to something real. Must determine if it competes with or informs Agent Broker architecture before next build session.
- **Action taken:** Agent Broker STATUS updated — traction urgency escalated. Verification checklist issued: find repo, check docs/commits/issues, determine what problem it solves, map against Agent Broker thesis.

**Session summary:** Clean batch — good signal-to-noise. Two items confirmed/upgraded existing entries (PreToolUse, OpenClaw traction). Two genuinely new (Gemini 3 Pro Copilot deprecation, MCP OAuth/plugin freshness). Model churn pattern worth watching across all projects with API dependencies.

---

## Drop Session — March 31, 2026 — Gemini/Google AI Batch

**Batch source:** Perplexity — Gemini/Google AI focus scan (Gemini API, CLI, Workspace, Chrome, Gemini App, NotebookLM)
**Findings evaluated:** 2 · **Duplicates filtered:** 3 (gemini-3.1-flash-live-preview — already logged Batch 3; Gemini API tool composition — already logged Batch 2; Gemini Workspace features — already filtered Batch 1) · **Noise filtered:** 4 (Gemini conversation history rollout — platform feature; Gemini in Chrome geo-expansion — consumer rollout; Gemini App consumer updates — not developer-facing; NotebookLM Cinematic Video Overviews — no active project fit)

### Gemini CLI Plan Mode + Claude Code Pairing — Confirmed Stable
- **Verdict:** Integrate when convenient (AI Innovation Radar workflow) · Monitor (Agent Broker — reference implementation)
- **Projects:** AI Innovation Radar, Agent Broker
- **Rationale:** Plan mode is now confirmed as a stable Gemini CLI feature — not just the nightly signal from Batch 3 that earned a Monitor verdict. The concrete workflow: Gemini CLI plan mode does read-only codebase analysis and uses an `ask_user` clarification tool before touching anything, then hands a structured plan to Claude Code for edit-heavy implementation. Bob has immediate access — Pro models in Gemini CLI are paid-tier as of March 25, and his Google AI Pro subscription ($20/month) covers it. For the AI Innovation Radar: actionable workflow upgrade available today — Gemini as the architecture/analysis layer, Claude Code as the execution layer. First Principles check: this isn't theoretical; both tools are live, the workflow is documented, and the switching cost is zero (Bob already has both). For Agent Broker: the `ask_user` clarification step before taking action is a live reference implementation of the human-in-the-loop pattern Agent Broker is designing. This upgrades the Batch 3 Monitor verdict for the Radar to "Integrate when convenient" based on confirmed stable release.
- **Action taken:** Logged to AI Innovation Radar STATUS and Agent Broker STATUS. Supersedes Batch 3 nightly-status Monitor entry for AI Innovation Radar. Try the pairing workflow at next coding session.

### Gemini API — Maps Grounding (Gemini 3 Models)
- **Verdict:** Monitor (Energy Codes App — future architecture signal)
- **Projects:** Energy Codes App
- **Rationale:** Maps grounding enables location-aware context in Gemini API calls. No immediate project impact. Energy Codes App is the only project where this is directionally relevant — building codes are location-specific, and a location-grounded API layer could simplify jurisdiction lookups later. Batch description was thin (no code link, no docs depth) — quality filter partially applied. File for architecture phase, do not act now.
- **Action taken:** Monitor. No STATUS file update warranted at this signal strength. Note for Energy Codes App architecture review.

**Session summary:** Weakest Gemini batch to date — most items were consumer feature rollouts, geographic expansions, or clean duplicates. The only actionable find is the Gemini CLI plan mode upgrade from nightly to stable, which gives Bob a usable Claude Code pairing workflow today. Everything else filtered correctly. No active build projects disrupted — keep building across the board.

---

## Drop Session — March 31, 2026 — Remote Base Firmware Batch

**Batch source:** Perplexity — embedded/firmware focus scan (ESP32, J1939/CAN bus, fleet telematics, cellular IoT, TinyML, AI for embedded)
**Findings evaluated:** 6 · **Noise filtered:** 7 (esp-arduino-libs background infra, arduino-esp32 pre-release, esp-idf background SDK, Hologram Hyper SIM platform watch — no code, TinyML existing repos — not current phase, AI for embedded — clean negative/no new tools, Freematics+Traccar gist — thin community note, below quality threshold)

### Open-SAE-J1939 / J1939-Framework / libj1939
- **Verdict:** Integrate when convenient
- **Projects:** Remote Base
- **Rationale:** Three established J1939 over CAN bus codebases. Open-SAE-J1939 is the most actively maintained of the three. No fresh commits in the last 7 days, but these are the best working code references for J1939 PGN parsing — directly addressing Remote Base's primary technical blocker. First Principles check passes: real working implementations, not wrappers. No competing commercial alternative at this layer. Evaluate all three; prototype against Open-SAE-J1939 first.
- **Action taken:** Logged to Remote Base STATUS Relevant Innovations. Evaluate Open-SAE-J1939 at next firmware session.

### Freematics firmware_v5
- **Verdict:** Integrate when convenient
- **Projects:** Remote Base
- **Rationale:** Official Freematics ONE+ firmware — firmware_v5 is the ESP32-based datalogger branch, exactly the hardware Remote Base is built on. This is not a new discovery but a confirmed canonical reference. First Principles: don't build what the hardware vendor already ships. Bob should be building on or alongside firmware_v5, not from scratch. Maturity: production-grade, actively maintained by Freematics.
- **Action taken:** Logged to Remote Base STATUS Relevant Innovations. Confirm firmware_v5 is the active reference at next firmware session.

### cantools (Python CAN toolchain)
- **Verdict:** Keep building — flag for server-side architecture phase
- **Projects:** Remote Base
- **Rationale:** Mature Python toolchain: DBC parsing, CAN encoding/decoding, diagnostic DID support, and a live CAN monitor. High quality — production-grade, well-documented, actively maintained. Not relevant to the current firmware milestone (get J1939 PGNs reading first), but directly applicable to the server-side ingestion and log decoding work that comes after. No switching cost — it's a dev tool, not an architectural commitment.
- **Action taken:** Logged to Remote Base STATUS Relevant Innovations. No action now — revisit at server-side architecture phase.

### PlatformIO Core 6.1.19
- **Verdict:** Integrate when convenient
- **Projects:** Remote Base
- **Rationale:** Python 3.14 support and dependency/build updates. If Bob's dev environment is on Python 3.12+, upgrading removes potential toolchain friction before it becomes a problem. Zero disruption cost — it's a toolchain upgrade, not an architecture change. Production tooling, active maintenance confirmed.
- **Action taken:** Logged to Remote Base STATUS Relevant Innovations. Upgrade at next firmware session setup.

### HologramSIMCOM Arduino Library
- **Verdict:** Keep building
- **Projects:** Remote Base
- **Rationale:** Arduino-compatible library for SIMCOM-based cellular modules — the connectivity layer Remote Base is using. Older library but functional, with documented APIs for sending data, SMS, and cloud connectivity via Hologram. Directly relevant to the Hologram cellular transmission blocker. Confirmation that working code exists for this path; no alternative needed. Review the library interface before implementing the cellular transmission layer.
- **Action taken:** Logged to Remote Base STATUS Relevant Innovations. Review before implementing cellular layer.

### awesome-canbus (curated CAN/J1939 resource list)
- **Verdict:** Monitor
- **Projects:** Remote Base
- **Rationale:** Well-maintained curated list of CAN/J1939 tools and libraries, including lesser-known packages like python-can-j1939 and embedded J1939 libraries. Good discovery surface — worth a periodic check for new additions as the J1939 ecosystem evolves. Not an action item now.
- **Action taken:** Add to watchlist. No immediate action.

**Session summary:** Highest-relevance batch for Remote Base to date — this scan was purpose-built for the stack. No finding reaches "pause and adopt" — the J1939 codebases and Freematics firmware_v5 are confirmations of what should already be on Bob's radar, not surprises. The batch does meaningfully clarify the implementation path: Open-SAE-J1939 is the first J1939 parsing reference to prototype against; firmware_v5 is the canonical Freematics starting point; cantools is the server-side log decoding tool when that phase arrives. No Remote Base blockers are removed by this batch, but the path through them is better defined. All other active projects unaffected.

---

## Survey Session — March 30, 2026 — Scene Genie

**Source:** AI Innovation Radar Survey mode — first Scene Genie landscape scan
**Findings evaluated:** 10 · **Noise filtered:** 3 (Rafy, Muse, general roleplay apps — no actionable verdict)

### ActorLab — New Competitor (Platform Play) #SceneGenie
- **Verdict:** Monitor closely
- **Projects:** Scene Genie
- **Rationale:** Most significant new competitor found in this scan. Web-based, 16+ tools, free tier, Pro/Studio tiers, student pricing (.edu 50% off). Scene Partner Pro uses 162 pre-built practice scenes — not user script upload with reactive AI. Different architecture from Scene Genie. Moat holds, but they're explicitly targeting the same student actor segment and building breadth. Threat level rises if they pivot to user-uploaded scripts with reactive characters.
- **Action taken:** Logged as new competitor. Verify whether scene partner is reactive or cue-based. Monitor for script upload + reactive AI feature addition.

### Hume AI — EVI 3 (Emotional Speech-to-Speech) #SceneGenie
- **Verdict:** Integrate when convenient (Phase 2, post-launch)
- **Projects:** Scene Genie
- **Rationale:** Highest-signal find in this survey. Speech-to-speech model that detects 53+ emotions and can be instructed to act with specific emotional range. Outperformed GPT-4o, Gemini, and Sesame on emotional acting instruction tasks. $50M Series B — well-funded and serious. No acting app has integrated it. EVI 3 could transform Scene Genie's scene partner from "reads lines with expression" to "acts opposite you with genuine emotional responsiveness." Direct moat-deepening opportunity. Not a pre-deploy consideration — evaluate in Phase 2.
- **Action taken:** Flagged as Phase 2 priority. Added to Scene Genie STATUS Relevant Innovations.

### Gemini 3.1 Flash Live (March 26, 2026) #SceneGenie
- **Verdict:** Keep building (post-launch eval — confirmed priority)
- **Projects:** Scene Genie
- **Rationale:** Survey confirms Batch 3 signal. Native audio-to-audio pipeline (no STT + LLM + TTS) released in preview March 26. Could materially reduce latency and cost vs. current three-step stack. Not architecture-ready pre-deploy. Post-launch: benchmark vs. current stack on latency and per-session cost.
- **Action taken:** Post-launch eval confirmed as priority. Previously logged in STATUS — no new file write needed.

### ElevenLabs Eleven v3 (alpha) #SceneGenie
- **Verdict:** Keep building (alpha, high latency — not real-time ready)
- **Projects:** Scene Genie
- **Rationale:** Expressive output (sighs, whispers, laughs) is interesting for premium tier. Alpha status + higher latency rules out real-time use. Flash v2.5 (75ms) remains the post-launch evaluation target. API pricing confirmed: $0.06/1k chars Flash/Turbo, $0.12/1k chars v2/v3.
- **Action taken:** Flash v2.5 post-launch eval unchanged. Watch v3 for GA + latency improvements.

### Acting Pal — Status Update #SceneGenie
- **Verdict:** Keep building — moat still holds
- **Projects:** Scene Genie
- **Rationale:** Expanded to 53 voices (from 42). Added free reader community (WhatsApp-based — actors read for each other 3x to earn free app use). "Projects" feature in development (AI filmmaker collaboration). Still $9.99/month single tier. Still a line-reader — does not act opposite the user. No moat threat confirmed.
- **Action taken:** STATUS updated. Monitor Projects feature.

### Market Pricing — Annual Plan Gap #SceneGenie
- **Verdict:** Keep building (add annual pricing to post-launch roadmap)
- **Projects:** Scene Genie
- **Rationale:** Competitors RehearseNow ($100/year) and ScenePartner ($288/year) both offer annual plans. Scene Genie's model is monthly-only. Annual plan = lower churn + better cashflow. Scene Genie's free tier (10 sessions/month) is a genuine differentiator — no competitor offers real free utility, only trials.
- **Action taken:** Annual pricing flagged for post-launch roadmap.

**Session summary:** Moat confirmed intact across full competitive scan. Two high-signal findings: ActorLab (new platform competitor targeting same student segment — monitor) and Hume EVI 3 (moat-deepening opportunity in Phase 2 — potential to make the scene partner emotionally reactive, not just expressive). Primary verdict across all findings: deploy now. The window is real.

## Drop Session — March 30, 2026 (Batch 5)

**Batch source:** Perplexity daily scan
**Findings evaluated:** 5 · **Duplicates filtered:** 1 (Gemini tool composition — logged Batch 2)

### Gemini API — Prepay / Postpay Billing Structure
- **Verdict:** Monitor (Agent Broker — domain research) · No action (all active projects)
- **Projects:** Agent Broker
- **Rationale:** No active project uses Gemini API. For Agent Broker, provider billing structure (prepay/postpay, quota behavior, overage handling) is core research material for designing the budget enforcement layer. File for architecture phase.
- **Action taken:** Noted in Agent Broker STATUS. No active project impact.

### Anthropic / Claude — No New Dev Changes
- **Verdict:** Keep building — all projects
- **Rationale:** Confirmed clean — no new Claude Code, MCP, or Cowork changes. Opus 3 retired January 5 (old news). Hygiene note: confirm Scene Genie and Energy Codes App API calls reference Sonnet 4.6 or Opus 4.6.
- **Action taken:** No disruption. Hygiene flag added.

### GitHub Trending — No Breakout AI Repos
- **Verdict:** Keep building
- **Rationale:** Clean negative. OpenClaw verification (Batch 2) still pending. No new GitHub action items.
- **Action taken:** No action.

### InsForge — Agentic Full-Stack App Builder (Product Hunt)
- **Verdict:** Monitor — quality filter partially applied, verification needed
- **Projects:** Agent Broker (competitive landscape)
- **Rationale:** Product Hunt listing only — weak quality signal. Adjacent to Trigger.dev and Helicone in agent automation space. Potentially relevant to Agent Broker competitive landscape. Needs GitHub/docs verification before any verdict.
- **Action taken:** Bundled with Microsoft Agent Framework research task for next Agent Broker session.

**Session summary:** Lowest-signal batch of the day. No false urgency applied. Correct response: keep building. Microsoft Agent Framework research and Perplexity Custom Skills test remain the two most important open items from today's sessions. Scan bias recommendation unchanged: Claude ecosystem primary.

---

## Drop Session — March 30, 2026 (Batch 4)

**Batch source:** Perplexity daily scan
**Findings evaluated:** 5 · **Duplicates filtered:** 2 (Gemini audio model, session resumption — already logged in Batches 1 and 3)

### Microsoft Agent Framework — RC, Multi-Provider, MCP/A2A Interoperability
- **Verdict:** Pause and adopt for evaluation (Agent Broker)
- **Projects:** Agent Broker
- **Rationale:** Microsoft-backed agent orchestration framework at RC status with multi-provider support (Anthropic, Google, OpenAI, local) and explicit MCP/A2A interoperability. Highest-signal new finding today. Binary question for Agent Broker: competitor or foundation? Must answer before any architecture decisions. Research tasks: (1) Does it handle budget enforcement/token tracking? (2) Static vs. dynamic routing? (3) Developer-facing API or internal framework? (4) Does Agent Broker's thesis survive on top of it?
- **Action taken:** Logged to Agent Broker STATUS as urgent research task. Must be addressed at next Agent Broker session before any build decisions.

### Perplexity Custom Skills + Model Council
- **Verdict:** Integrate when convenient (AI Innovation Radar — Custom Skills) · Monitor (Agent Broker — Model Council)
- **Projects:** AI Innovation Radar, Agent Broker
- **Rationale:** Custom Skills = user-defined reusable workflows. Could encode the Radar's quality filters and project mapping directly into Perplexity, shortening the Drop workflow. Model Council = multi-model routing for research queries — reference implementation pattern for Agent Broker. Partially extends Batch 2 Perplexity finding (Computer + Codex already logged).
- **Action taken:** Logged to both STATUS files. Custom Skills flagged for testing at next Radar session.

### Claude Code / Cowork — Computer-Use Preview + Add-ins (held)
- **Verdict:** Insufficient evidence — verify before acting
- **Projects:** TBD pending verification
- **Rationale:** Description too vague to evaluate. No specific version number, changelog entry, or evidence of what's net-new vs. existing capability. Held for verification at next session.
- **Action taken:** Flagged for changelog verification.

### MCP Ecosystem Momentum — Trend Signal
- **Verdict:** Keep building — ambient confirmation only
- **Projects:** Agent Broker (thesis reinforcement)
- **Rationale:** Trend observation, no specific tool or repo cited. MCP going cross-ecosystem validates existing direction but doesn't pass quality filter for a discrete action item.
- **Action taken:** No action. Noted as ambient signal.

**Session summary:** Microsoft Agent Framework RC is the standout finding — first item to earn a "pause and adopt for evaluation" verdict for Agent Broker. Perplexity Custom Skills is the most actionable personal workflow upgrade. Two duplicates correctly filtered. Across all four batches today: Agent Broker now has eight signals, including its most urgent research task yet. The competitive validation session is no longer optional.

---

## Drop Session — March 30, 2026 (Batch 3)

**Batch source:** Perplexity daily scan
**Findings evaluated:** 3 (2 logged, 1 monitor)

### Claude Code 2.1.85 / 2.1.84
- **Verdict:** Integrate when convenient (Agent Broker, AI Innovation Radar) · Keep building (all others)
- **Projects:** Agent Broker, AI Innovation Radar
- **Rationale:** Four workflow-relevant changes in a stability release. Standout: `PreToolUse` hooks can satisfy `AskUserQuestion` via external UI (`updatedInput` + `permissionDecision: "allow"`) — Anthropic is explicitly enabling the pattern where a middleware layer owns the interaction interface. Direct technical validation of Agent Broker's core thesis. Also: MCP server env vars for multi-endpoint setups (Radar) and transcript timestamp markers for scheduled tasks (Radar Phase 2/3). No breaking changes — upgrade to ≥2.1.85.
- **Action taken:** Logged to Agent Broker and AI Innovation Radar STATUS files. Upgrade Claude Code recommended.

### Gemini `gemini-3.1-flash-live-preview` + `gemini-2.5-flash-lite-preview-09-2025` Deprecation
- **Verdict:** Keep building (Scene Genie, Energy Codes App) · Deprecation confirmed non-issue
- **Projects:** Scene Genie (post-launch note), Energy Codes App (future eval)
- **Rationale:** Audio-to-audio model is interesting for voice-first apps but touching voice stack pre-deploy is out of scope. Active project stacks confirmed clean — no references to the deprecated model ID. No action on deprecation.
- **Action taken:** Added post-launch audio eval note to Scene Genie STATUS. Deprecation dismissed.

### Gemini CLI Nightly — Research Subagents + Remote Agents
- **Verdict:** Monitor
- **Projects:** AI Innovation Radar (workflow monitor), Agent Broker (weak ecosystem signal)
- **Rationale:** Research subagents in plan mode push Gemini CLI toward the Radar's research→evaluate→act pattern. Nightly status — quality filter applies, not production yet. Remote agent / Google credentials adds to the growing pattern of providers building native agent orchestration.
- **Action taken:** Flagged for evaluation when it hits stable release. No action now.

**Session summary:** `PreToolUse` → external UI pattern in Claude Code 2.1.85 is the standout signal of the day across all three batches — clearest technical validation of Agent Broker's thesis yet. Upgrade Claude Code. Scene Genie unaffected across all three batches. Scan bias recommendation: Claude ecosystem primary, Gemini secondary until Agent Broker enters active build phase.

---

## Drop Session — March 30, 2026 (Batch 2)

**Batch source:** Perplexity daily scan
**Findings evaluated:** 5 (2 logged to project STATUS files, 1 filtered as noise, 1 meta-Radar, 1 monitor-pending-verification)

### Claude Code MCP/Plugin/Worktree Improvements
- **Verdict:** Keep building
- **Projects:** AI Innovation Radar (incidental)
- **Rationale:** Overlaps materially with Batch 1 MCP findings. Worktree and startup improvements are incremental. Cowork stack benefits automatically.
- **Action taken:** No action. Subsumed into Batch 1 MCP log entry.

### Gemini API Tool Composition + Gemini 3 Pro Preview Deprecation
- **Verdict:** Monitor (Agent Broker) · Breaking change check passed — not affecting Bob's stack
- **Projects:** Agent Broker (thesis signal)
- **Rationale:** Built-in tools + function calling in one API call is a real ergonomics improvement for agentic apps. Providers abstracting multi-tool complexity natively = Agent Broker must operate above the single-provider layer. Deprecation of Gemini 3 Pro Preview (March 9) confirmed as non-issue — no active projects are pinned to it.
- **Action taken:** Logged to Agent Broker STATUS. Added to growing threat model pattern.

### GitHub Copilot Agent Mode GA
- **Verdict:** Noise — filtered
- **Projects:** None
- **Rationale:** Bob's stack is Claude Code / Cowork. Copilot GA is competitor ecosystem news, not an adoption candidate.
- **Action taken:** Dismissed.

### Perplexity Computer + GPT-5.3-Codex Coding Subagent
- **Verdict:** Integrate when convenient
- **Projects:** AI Innovation Radar (workflow upgrade)
- **Rationale:** Perplexity is already the Radar's intelligence layer. Adding Computer + coding subagent shortens research-to-build handoff. Near-zero switching cost — already a paid user. Live for Pro/Enterprise Max.
- **Action taken:** Logged to AI Innovation Radar STATUS. Flagged for evaluation at next Radar session.

### OpenClaw — Modular Agent Skills/Harnesses (GitHub Trending)
- **Verdict:** Monitor — quality filter partially applied, verification pending
- **Projects:** Agent Broker (concept signal)
- **Rationale:** Modular agent skills/harnesses are directly relevant to Agent Broker's architecture. But the batch description was thin — no direct link, no confirmed star count or docs. Must verify before acting.
- **Action taken:** Flagged for GitHub verification at next Agent Broker session. Check: docs exist, stars are real, active maintenance.

**Session summary:** Perplexity Computer is the most actionable find for Bob personally — worth testing at next Radar session. Agent Broker picks up two more signals. Cross-batch pattern today: providers are racing to build the agentic infrastructure layer Agent Broker wants to occupy. Competitive validation is increasingly time-sensitive.

---

## Drop Session — March 30, 2026

**Batch source:** Perplexity daily scan
**Findings evaluated:** 5 (2 logged, 1 filtered as noise, 2 logged as monitor)

### Claude Code MCP Elicitation Support
- **Verdict:** Integrate when convenient (Agent Broker) · Keep building (all others)
- **Projects:** Agent Broker, AI Innovation Radar (meta)
- **Rationale:** Real protocol addition — MCP servers can now request structured user input mid-task via interactive dialog or browser URL. For Agent Broker: Anthropic is building human-in-the-loop hooks at the MCP layer, which validates the problem space and adds to the threat model. For the Radar itself: Cowork/Claude Code benefits automatically.
- **Action taken:** Logged to Agent Broker STATUS as Relevant Innovation. Include MCP elicitation in threat model during Agent Broker competitive validation session.

### Claude Code MCP OAuth + UX Fixes
- **Verdict:** Keep building
- **Projects:** AI Innovation Radar (incidental)
- **Rationale:** Infrastructure hardening — OAuth improvements, cleaner logging, plugin freshness re-cloning. Automatic benefit to Cowork stack, no action required.
- **Action taken:** Monitor. No action.

### Gemini API 24-Hour Session Resilience + Context Compression
- **Verdict:** Keep building (active projects) · Monitor (Agent Broker)
- **Projects:** Agent Broker (thesis signal)
- **Rationale:** Legit infrastructure feature. Validates that stateful agentic session management is a real and investable problem. Agent Broker differentiation must be cross-provider, not single-provider — Gemini building this natively compresses the single-provider moat.
- **Action taken:** Logged to Agent Broker STATUS as Relevant Innovation.

### Gemini Workspace Editable AI (Docs/Sheets/Slides/Drive)
- **Verdict:** Noise — filtered
- **Projects:** None
- **Rationale:** Irrelevant to this portfolio. Bob builds custom apps, not Workspace integrations.
- **Action taken:** Dismissed.

### Gemini CLI v0.34.0 (Chat Resume, A2A Timeout, Tracker CRUD)
- **Verdict:** Keep building
- **Projects:** Agent Broker (weak signal only)
- **Rationale:** Incremental CLI update. A2A timeout extension signals Google's investment in agent-to-agent infrastructure — mild thesis validation for Agent Broker but no action warranted.
- **Action taken:** Monitor alongside session resilience signal.

**Session summary:** Low disruption, moderate signal. Two findings filed against Agent Broker's thesis and threat model. Biggest takeaway: Anthropic and Google are both actively building the agentic infrastructure layer — validates the space, compresses the window. Scene Genie unaffected — keep shipping.

---

## Briefing Session — March 27, 2026

**Source:** Scene Genie Briefing (desktop Cowork, first live Radar session)
**Findings evaluated:** 3 (1 competitive signal, 2 innovation signals)

### Acting Pal
- **Verdict:** Monitor closely — competitive threat
- **Projects:** Scene Genie
- **Rationale:** Closest competitor. Cross-platform (iOS + Android + web), using Anthropic API in zero-retention mode, positioning privacy as a feature. Already live and shipping. The real-time AI scene partner moat still holds — they read lines, don't act opposite you — but they are active and funded.
- **Action:** Do not slow down. Moat is real but window is not infinite.

### ElevenLabs Flash v2.5
- **Verdict:** Integrate when convenient
- **Projects:** Scene Genie
- **Rationale:** 75ms model latency, 135ms end-to-end TTFA — roughly 4x faster than OpenAI TTS (~200ms). Directly relevant to Scene Genie's premium ElevenLabs tier. The latency story for premium is materially better than when originally scoped. Does not pull from deployment blockers, but worth evaluating post-launch for base tier upgrade.
- **Action:** Flag for post-deployment evaluation. Revisit when scoping premium tier rollout.

### Murf Falcon
- **Verdict:** Monitor
- **Projects:** Scene Genie
- **Rationale:** New entrant targeting real-time conversational TTS at 130ms TTFA. Benchmarked faster than ElevenLabs Turbo in production. Not a threat to Scene Genie, but a potential alternative to OpenAI TTS for the base voice tier if cost or speed becomes a pressure point.
- **Action:** Log and watch. No action needed pre-launch.

**Session summary:** First live Radar session confirmed system is functional. Primary signal: Acting Pal is live on Claude — urgency to ship is real. ElevenLabs Flash is the most actionable innovation find, deferred to post-deployment.

---

## Drop Session — March 27, 2026 — System Initialization
*No Drop session run. OUTCOMES.md initialized as part of Cowork migration.*
