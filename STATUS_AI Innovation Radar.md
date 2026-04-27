# STATUS: AI Innovation Radar
> Last Updated: April 10, 2026

---

## Current State

Successfully migrated from Claude Projects to Cowork. The full operating system is now live in Cowork with material upgrades over the Projects version: file write capability (OUTCOMES.md, STATUS files, SURVEY files), autonomous web search for Survey mode, and scheduled task capability for future automation. All five operating modes (Drop, Survey, Briefing, Build, Horizon) are defined in the skill file. Project files and STATUS files are initialized for all 6 tracked projects.

## Active Evolution Items

- Phase 2: session-end automation — Build mode auto-drafts STATUS updates, Drop mode auto-logs to OUTCOMES.md
- Phase 3: scheduled intelligence — weekly Horizon scan digest, project staleness alerts
- Perplexity scan instructions are in `Perplexities AI research tool instructions.txt` — review and update quarterly

## Next Session Focus

Run the first live Drop session in Cowork to validate the system end-to-end. Then evaluate whether the skill trigger description catches all natural language cues correctly.

## Relevant Innovations

> *Meta: innovations that improve the Radar's own workflow are flagged here.*

**[2026-04-16] Claude Code 2.1.91 — disableSkillShellExecution** — New security control that can disable shell execution triggered by skills, slash commands, and plugin commands. Directly relevant to the Radar's active skill stack (radar-drop, schedule, Cowork plugins). If enabled by default or set in Cowork config, could silently break skill execution. 15-min changelog + config check added to QUEUE (#12). Verdict: Integrate when convenient → See OUTCOMES.md.

**[2026-04-16] Claude Code 2.1.91 — MCP tool-result persistence (500K chars)** — MCP servers can now signal Claude Code to retain up to 500K chars of tool output per agent turn without truncation. Relevant to Phase 2/3 headless MCP pipeline — large schemas and API specs will survive across turns. Already shipped; zero switching cost when Phase 2/3 MCP architecture session begins. Added to MONITOR. Verdict: Keep building → See OUTCOMES.md.

**[2026-04-16] claude-mem — Claude Code persistent memory tool** — Open-source tool gaining GitHub traction for persistent memory across Claude Code sessions. The Radar's RADAR_CONTEXT.md architecture already handles session persistence effectively. claude-mem may be relevant for Phase 2/3 headless automation where there's no human to trigger context load. Star count unconfirmed — quality filter applies. Added as first concrete tool name to verify in existing Claude Code ecosystem traction MONITOR scan. Verdict: Keep building → See OUTCOMES.md.

**[2026-03-30] Perplexity Computer + GPT-5.3-Codex Coding Subagent** — Perplexity Pro/Enterprise Max now includes Computer (agentic browser/desktop control) and a dedicated Codex coding subagent. Shortens the Radar's research-to-build handoff — Perplexity can now not just surface findings but kick off coding tasks. Near-zero switching cost (already a paid user). Verdict: Integrate when convenient. Evaluate at next Radar session. → See OUTCOMES.md for full analysis.

**[2026-03-30] Claude Code 2.1.85 — MCP Env Vars + Scheduled Task Timestamps (Batch 3)** — New `CLAUDE_CODE_MCP_SERVER_NAME` / `CLAUDE_CODE_MCP_SERVER_URL` env vars simplify multi-endpoint MCP setups. Transcript timestamp markers now log when scheduled tasks fire, making autonomous agent logs parseable. Both relevant to Radar Phase 2/3 (scheduled intelligence scans). Upgrade to ≥2.1.85. Verdict: Integrate when convenient · → See OUTCOMES.md for full analysis.

**[2026-03-31] ✅ Gemini CLI Plan Mode + Claude Code Pairing — CONFIRMED STABLE (upgrades Batch 3 Monitor)** — Plan mode is now confirmed as a stable Gemini CLI feature (Bob has access via Google AI Pro subscription). Concrete workflow: Gemini CLI plan mode runs read-only codebase analysis + `ask_user` clarification, hands a structured plan to Claude Code for edit-heavy implementation. This is the architecture/analysis → execution handoff the Radar has been watching for. Zero switching cost — Bob already has both tools. Test this pairing at next coding session. Verdict: Integrate when convenient · → See OUTCOMES.md for full analysis.

**[2026-03-30] Gemini CLI — Research Subagents in Plan Mode (Batch 3)** — ⬆️ Superseded by March 31 entry above. Nightly signal has graduated to stable. Original entry retained for chronological record. Verdict was: Monitor · → See OUTCOMES.md for full analysis.

**[2026-04-03] Claude Code — MCP OAuth (Client ID Metadata Document) + Plugin Freshness** — Plugin freshness improvements now keep ref-tracked plugins current during active development without manual intervention — passive stability improvement for the Radar's Cowork tooling. MCP OAuth now supports Client ID Metadata Document spec — relevant if any Phase 2/3 Radar tooling uses remote MCP servers with auth. No action needed now; note for Phase 2 setup. Verdict: Integrate when convenient · → See OUTCOMES.md for full analysis.

**[2026-04-07] ⚠️ Claude Code — Native Computer Use in the CLI — PHASE 2/3 ARCHITECTURE DECISION REQUIRED** — Claude Code (research preview) can now open native apps, click through GUI workflows, take screenshots, and verify changes end-to-end from the terminal. Radar-specific implication: this could enable fully autonomous Drop sessions — Claude Code drives Perplexity, runs the scout prompt, evaluates findings, writes to OUTCOMES.md and STATUS files without a human relay step. That is exactly Phase 2/3. But it may be a parallel path alongside scheduled MCP tasks rather than a replacement. Architecture question to answer before any Phase 2/3 build: which layer handles which part of the automation workflow? Computer use for GUI-only surfaces (Perplexity interface), MCP for API-reachable sources? Or does computer use subsume the MCP approach entirely at this use case scale? Verdict: Pause and adopt for evaluation · → See OUTCOMES.md for full analysis.

**[2026-04-07] DEEP DIVE — Computer Use Integration Analysis**

*First Principles verdict:* The Radar's value is judgment, not relay. Computer use closes the relay gap — the human step that currently requires copy/paste from Perplexity into Cowork. Automating relay does not compromise judgment; the Disruption-to-Value evaluation still runs through the Radar skill with full project context.

*What the automated flow looks like:*
Scheduled task fires → Claude Code opens Perplexity via computer use → runs scout prompt → reads output → evaluates via Radar skill → writes OUTCOMES.md + STATUS files → `--channels` relay sends phone summary. Human role shifts from **relay** to **review**.

*Alpha impact:* Positive net. The Radar currently only fires when Bob initiates. Automation means it fires on schedule regardless of whether Bob is heads-down in code. Intelligence stays current. For a 10–15hr/week builder that's a meaningful upgrade — the Radar works on days you don't.

*Risk:* Research preview instability. If Perplexity's UI shifts, automation breaks silently. Mitigation: `--channels` daily notification means a missing ping = something stalled. Easy to catch.

*Setup dependencies in order:*
1. **Test** — 15-minute check: can Claude Code navigate Perplexity and return clean output? This is the only real unknown. Test before building anything.
2. **Harden the scout prompt** — `Perplexities AI research tool instructions.txt` becomes the canonical input file. Needs explicit output format instructions for automated reading (no human to normalize messy output).
3. **Wire the scheduled task** — Cowork scheduled tasks tool + `--bare` mode + computer use flag. `--mcp-config` reliability fix (April 3) makes this layer trustworthy.
4. **Set up `--channels` relay** — Safety net + daily heartbeat signal to phone.

*Timing:* If the 15-minute test passes, this is a 1–2 hour setup. If computer use is flaky at research preview, build Phase 2/3 on scheduled MCP tasks first and layer computer use on top at production stable. Decision point is the test, not a build session.

**[2026-04-10] Claude Code v2.1.81 — `--bare` mode confirmed production** — `--bare` strips hooks, LSP, plugin sync, and skill directory walks from scripted `-p` calls. Confirmed as a production flag in the v2.1.81 release. Note for Phase 2/3 pipeline design: all headless Claude Code invocations should use `--bare` for cleaner, more predictable output. claudefa.st surfaced as the best source for granular Claude Code version tracking — add as explicit source target when building Perplexity Custom Skill (#7). Verdict: Integrate when convenient · → See OUTCOMES.md for full analysis.

**[2026-04-07] Claude Code — `--bare` Scripted Mode + `--channels` Approval Relay** — `--bare` gives clean parseable output from scripted `-p` sessions — directly useful for automated Radar scan pipelines. `--channels` relays permission approvals to a remote endpoint (phone), solving the "automated scan hits a permission gate at 2am" silent failure mode. Both are Phase 2/3 design primitives. Verdict: Integrate when convenient (Phase 2/3 reference) · → See OUTCOMES.md for full analysis.

**[2026-04-06] Claude Code 2.1.92 — Hook Semantics Fix + tmux Subagent Fix + Per-Model Cost Breakdowns** — Hook semantics and tmux subagent failures are now fixed — both were silent failure modes relevant to Phase 2/3 scheduled/multi-pane workflows. Per-model cache-hit cost breakdown in `/cost` gives visibility into actual Scene Genie API costs. Plugin MCP connection fix is passive Cowork stack stability improvement. Upgrade to 2.1.92. Verdict: Integrate when convenient · → See OUTCOMES.md for full analysis.

**[2026-04-07] Claude Code — MCP Tool Result-Size Override (500K chars) + Plugin Executables** — Confirms and extends the April 6 `_meta["anthropic/maxResultSizeChars"]` entry — ceiling is now confirmed at 500K chars, large enough to pass the full OUTCOMES.md through an MCP tool result without truncation. Plugin executables in `bin/` add composability for scheduled scan tooling. Higher confidence in Phase 2/3 design primitives. Verdict: Integrate when convenient (Phase 2/3) · → See OUTCOMES.md for full analysis.

**[2026-04-06] Claude Code 2.1.91 — MCP Tool-Result Persistence (`_meta["anthropic/maxResultSizeChars"]`)** — MCP tool results can declare a max size via metadata, preventing silent truncation of large content (STATUS files, OUTCOMES log, rich search results) passed through MCP in Phase 2/3 automated workflows. Design around this primitive when building Phase 2/3 scheduled scans. No action now. Verdict: Integrate when convenient (Phase 2/3 design reference) · → See OUTCOMES.md for full analysis.

**[2026-04-03] Claude Code — `--mcp-config` Policy Enforcement Fix** — Policy enforcement for `--mcp-config` is now reliable. This is a prerequisite for Radar Phase 2/3 scheduled MCP task setup — unreliable policy enforcement would have been a hidden fragility in automated Radar workflows. Platform fix, no action needed. Verdict: Keep building · → See OUTCOMES.md for full analysis.

**[2026-04-13] Archon — YAML AI Coding Harness (Phase 2/3 pipeline reference)** — Open-source YAML workflow builder for deterministic AI coding with Claude Code integration. Hit #1 GitHub trending April 11. Relevant to Phase 2/3 automated Radar pipeline design (same problem space as `--bare` mode + scheduled tasks). Too new to adopt — let commit history mature 30–60 days before evaluating seriously. Verdict: Keep building, monitor closely · → See OUTCOMES.md for full analysis.

**[2026-04-13] Claude Code — Team Onboarding Generation + Improved MCP/Plugin Handling** — Latest Claude Code release adds team onboarding generation, stronger remote-session setup, brief/focus modes, and improved plugin + MCP handling. Team onboarding gen is directly relevant to Phase 2/3 pipeline standardization (structuring how Radar sessions hand off context). MCP handling improvements reinforce confidence in the MCP primitives layer for automated scan workflows. Verdict: Integrate when convenient · → See OUTCOMES.md for full analysis.

**[2026-04-14] ContextCompass — Git History Context Bundling via MCP** — Open-source tool that analyzes Git history to surface contextually relevant code snippets for LLM prompts, claiming 35–80% token reduction and 86–92% recall. The Radar's multi-file MCP workflow is the highest-value target — reduced token burn per session with no architecture changes. Verdict: Integrate when convenient — verify GitHub stars (100+ threshold) and recent commits before integrating into Phase 2/3 pipeline. → See OUTCOMES.md.

**[2026-03-30] Perplexity Custom Skills (Batch 4)** — Perplexity now supports user-defined Custom Skills — reusable workflows the AI can execute. Could encode the Radar's quality filters, project list, and output format directly into Perplexity, shortening the Drop workflow from "surface → paste → evaluate" toward "surface + pre-filter → confirm." Near-zero switching cost. Test at next Radar session: build a Custom Skill for the drop scanning format. Verdict: Integrate when convenient · → See OUTCOMES.md for full analysis.

---

## Progress Journal

### March 27, 2026 — Cowork Migration Complete
Migrated AI Innovation Radar from Claude Projects to Cowork. Key decisions made during architecture design:
- Three-layer system: CLAUDE.md (ambient) → Skill (deep context) → File system (living knowledge base)
- OUTCOMES.md format: hybrid — single chronological master log with project tags + "Relevant Innovations" section in each project's STATUS file
- STATUS file format: hybrid — current state header (overwritten each update) + running dated journal (appended, never deleted)
- Skill location: `Documents/.claude/skills/ai-innovation-radar/SKILL.md`
- All 6 project folders now have PROJECT_ and STATUS_ files

Material upgrade over Claude Projects: can write files, run web searches (Survey mode is now autonomous), and will support scheduled tasks in Phase 2/3.
