# RADAR CONTEXT
> Single read operation per Drop session · Last rebuilt: April 16, 2026 (Drop — Claude Code 2.1.91 + claude-mem traction)
> Radar rebuilds Queue Snapshot + Recent Sessions automatically each Drop.
> Bob updates Project Snapshots after build sessions (2 min per project).

---

## Project Snapshots
> Bob owns this section. Update the relevant paragraph after any build session.

**[Scene Genie]** — Live in production at scene-genie-rust.vercel.app. Post-deploy polish pass not yet confirmed closed: browser tab title still shows "client" (fix in client/index.html), and end-to-end flow test (upload PDF → character select → record → AI response → playback) hasn't been run. Custom domain (scenegenie.app) under consideration. Phase 2 not started — will explore emotional TTS upgrades (Hume EVI 3, ElevenLabs Flash v2.5) when post-deploy checklist is closed. **Primary blocker: AI listening loop — STT needs to accurately detect actor's spoken lines, assess line accuracy against script, and trigger next-line delivery in real time. Direction: nail the listening loop before any other Phase 2 feature work. Key areas: STT accuracy, response detection latency, line-match confidence scoring.** Priority: PRIMARY.

**[Remote Base]** — Hardware in hand (Freematics ONE+ Model H received, USB drivers installed). Firmware is code-complete at Phase 0.5: J1939 PGN decoder (9 PGNs), SPN lookup table (53 Cummins ISB/ISL entries), JSON payload builders (4 event types), DM1 fault debounce logic — all desktop compile-verified (4.5% flash, 8.2% RAM), committed to local git, not yet pushed to GitHub. Next session: install VS Code + PlatformIO, flash firmware, plug into live bus, verify J1939 frames on serial monitor. One critical unknown: BAM reassembly — whether Freematics co-processor handles multi-frame DM1 transparently or a BAM handler needs to be built (serial monitor on live bus will answer this). Phase 1 (cellular HTTP POST via SIM7600/Hologram) and Phase 2 (store-and-forward to microSD) stubbed with TODOs, waiting on hardware test. **Live bus testing beginning this week — no current blocker. Watch areas: J1939 multi-ECU behavior on live bus (address claiming, PGN collisions), cellular reconnect resilience under real vehicle power cycling.** Priority: SECONDARY.

**[Energy Codes App]** — App is complete. No active development. **Radar status: excluded from Drop evaluation — no scout coverage needed.** Priority: DORMANT.

**[One-Touch DVIR]** — FULLY OPERATIONAL. Mobile-first PWA on Netlify + Apps Script/Google Sheets zero-cost backend. Single-tap no-defect logging, real-time defect alerts (email + SMS), compliance archiving all working. GPS and digital signature intentionally descoped (no regulatory requirement). **Primary blocker: back-end report execution, data aggregation, and database architecture. Bus garage supervisors need to generate and store professional-looking reports without friction — current back end isn't there yet. Direction: build the data aggregator and reporting layer to production quality.** GitHub: https://github.com/MrPickl3s/Vehicle-Inspection-One-Touch-App.git. Priority: SECONDARY.

**[Agent Broker]** — Concept / brainstorm phase. Thesis: sit above the model layer to enforce budget controls and intelligent routing across providers — solving the cost spike problem (up to 50x for Pro/Max agent workflows) that Anthropic has publicly confirmed. No architecture decisions made. Three blocking research items must be completed first: (1) verify OpenClaw on GitHub — 30 min, (2) research Anthropic billing policy shift — 30 min, (3) Microsoft Agent Framework evaluation — 60 min. **Direction: still defining the core problem. Radar should accumulate broad signals — multi-agent orchestration, AI workflow automation, open-source agent infrastructure — and let patterns emerge before any architecture decisions are made.** Priority: BRAINSTORM.

**[AI Innovation Radar]** — Meta / always evolving. Successfully migrated to Cowork. Five operating modes live: Drop, Survey, Briefing, Build, Horizon. radar-drop skill installed and validated. Option B architecture (RADAR_CONTEXT.md consolidation) now active — this file is the result. Phase 2/3 automation (scheduled scans, headless pipeline) still on the roadmap; `--bare` mode and MCP dynamic tool updates are the key primitives. **SKILL.md routing rule updated April 15: Integrate when convenient → QUEUE; Keep building + worth watching → MONITOR with trigger. Project Snapshots updated with primary blockers and directions.** Priority: META.

---

## Priority Queue Snapshot — Top 5
> Radar syncs this from PRIORITY_QUEUE.md after each Drop.
> #1 (radar-drop install) closed to COMPLETED — confirmed live in production April 16. disableSkillShellExecution added to QUEUE (#12).

1. **Verify OpenClaw on GitHub** ⚡ CO-EQUAL — Agent Broker — 30 min — unblocks all architecture decisions
2. **Research Anthropic billing policy shift** ⚡ CO-EQUAL — Agent Broker — 30 min — subscription limits no longer cover third-party harnesses; run alongside #1
3. **Scene Genie Message Batches check** ⚠️ HARD DEADLINE April 30 (14 days) — 15 min grep — confirm zero usage before deprecation
4. **Gemini model alias drift check** ⚠️ HARD DEADLINE June 1 — 5 min grep — confirm zero stack dependency
5. **Microsoft Agent Framework research** ⚡ ACT NOW — Agent Broker — 60 min — v1.0 released April 3; run in same 2-hr block as #1 + #2

---

## Recent Sessions (last 3)
> Radar maintains this section. Oldest session drops off when a new one is added.
> Used for duplicate checking — no need to load OUTCOMES.md for routine Drops.

### Session: April 16, 2026 — Claude Code 2.1.91 + claude-mem traction (24-hr dev-tool scan)
Findings evaluated: 2 · Duplicates filtered: 1 · Noise filtered: 1
- **Claude Code 2.1.91 — disableSkillShellExecution** (Integrate when convenient) — Security control that disables shell execution for skills/slash commands/plugins. Radar-relevant hygiene check (15 min). Added to QUEUE #12. MONITOR: check defaults + Cowork config.
- **Claude Code 2.1.91 — MCP tool-result persistence 500K chars** (Keep building) — Reliability upgrade for large tool outputs across agent turns. No action until Phase 2/3 MCP session. Added to MONITOR.
- **claude-mem** (Keep building) — Claude Code persistent memory tool gaining GitHub traction. Absorbed into Claude Code ecosystem traction MONITOR entry; claude-mem named as first tool to star-count verify during Phase 2/3 design session.
- Duplicate filtered: Gemini 3.1 Pro Preview → covered April 14 via Gemini Code Assist 2.77.x (Keep building).
- Noise filtered: Gemini CLI auth/sequential approval → no active project mapping.

### Session: April 15, 2026 — DVIR Stack Second Pass: TimescaleDB + dbt
Findings evaluated: 2 · Duplicates filtered: 6 · Noise filtered: 0
- **TimescaleDB** (Keep building) — PostgreSQL extension for continuous aggregates and retention. Premature for DVIR pilot phase; correct architecture for multi-district scale. MONITOR: reporting layer live + pilot expands beyond single district.
- **dbt + governance patterns** (Keep building) — SQL transformation layer with contracts and lineage. Architecturally correct for future compliance reporting; wrong timing pre-reporting layer. MONITOR: PostgreSQL + Metabase complete, multi-district expansion pending.
- Duplicates filtered (×6): PostgreSQL, Metabase, Playwright, Superset, Evidence, QuestPDF — all logged April 15 morning session.

### Session: April 15, 2026 — DVIR Reporting/Dashboard Stack Scan
Findings evaluated: 4 · Duplicates filtered: 0 · Noise filtered: 1
- **PostgreSQL + Supabase** (Integrate when convenient) — Zero-cost DB foundation for DVIR reporting layer. Replaces Sheets bottleneck. MONITOR: reporting layer build begins.
- **Metabase** (Integrate when convenient) — GUI BI for non-technical supervisors, free Cloud tier ≤5 users. Directly addresses DVIR primary blocker. MONITOR: pipeline fixed + pilot tested.
- **Playwright print-to-PDF** (Integrate when convenient) — Node.js HTML→PDF export. Correct tool for DVIR's JS stack (not QuestPDF). MONITOR: reporting layer build begins.
- **Superset / Evidence** (Keep building) — Alternatives to Metabase, wrong fit for non-technical supervisors. No action.
- Noise filtered: QuestPDF (.NET/C# library — wrong language ecosystem for DVIR).

