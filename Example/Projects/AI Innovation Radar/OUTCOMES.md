# OUTCOMES — AI Innovation Radar Master Log
> Chronological record of all Drop sessions · Each finding tagged by project impact

This is the Radar's institutional memory. Every Drop session is logged here so the Radar never re-evaluates the same finding twice and can track what was tried, decided, and what actually happened.

**Format:** Each session is a dated entry. Each finding includes its verdict, affected projects, and action taken. Noise is not logged — only findings that passed the quality filter and received a verdict.

---

<!-- New entries are appended below this line, most recent first -->

---

## Drop Session — April 5, 2026 — AI Dev Tools / Claude Code / Competitors

**Batch source:** Grok Bot scout — daily AI dev tools scan
**Findings evaluated:** 4 · **Duplicates filtered:** 1 (LiteLLM — already logged April 3) · **Noise filtered:** 2

### Castmagic — Bulk Processing Feature (10 episodes at once)
- **Verdict:** Monitor
- **Projects:** PromptCast
- **Rationale:** Castmagic added bulk processing — 10 episodes in a single job. Power user feature. PromptCast's current free tier (3/month) and Pro tier (unlimited, single job) don't support bulk. Not an immediate threat to the core use case, but worth watching if they move down-market on pricing. Moat still holds on output quality and focused UX.
- **Action taken:** Logged to PromptCast STATUS. Monitor pricing changes.

### Anthropic Billing API — Org-Level Spend Tracking
- **Verdict:** Monitor (RouteIQ — architecture signal)
- **Projects:** RouteIQ
- **Rationale:** Anthropic released organization-level spend tracking via API. Provider-native cost visibility is improving. RouteIQ's differentiation must be cross-provider intelligence, not single-provider cost tracking — Anthropic building this natively compresses the single-provider moat. File alongside OpenAI usage API finding (April 3). RouteIQ must operate above the single-provider layer.
- **Action taken:** Logged to RouteIQ STATUS. No build action.

**Session summary:** Low-signal batch. One competitive note for PromptCast (Castmagic bulk feature — monitor), one architecture signal for RouteIQ (provider-native cost tracking improving). Correct response: keep building.

---

## Drop Session — April 3, 2026 — AI Dev Tools / LiteLLM / OpenAI

**Batch source:** Grok Bot scout — daily AI dev tools scan
**Findings evaluated:** 5 · **Duplicates filtered:** 0 · **Noise filtered:** 2

### LiteLLM v1.x — Open Source LLM Proxy with Provider Routing
- **Verdict:** Pause and adopt for evaluation
- **Projects:** RouteIQ
- **Rationale:** LiteLLM is an open source proxy layer supporting 100+ LLM providers with a unified API, load balancing, fallbacks, and cost tracking. 10K+ GitHub stars, active maintenance, production deployments documented. This is the most significant open question for RouteIQ — is it a competitor or the best foundation to build on? Must determine: (1) Does it handle budget enforcement at the developer level? (2) Is routing static config or dynamic intelligence? (3) Can RouteIQ's thesis survive on top of it? Do not make RouteIQ architecture decisions until this is answered.
- **Action taken:** Logged to RouteIQ STATUS as urgent research task. Research checklist issued.

### OpenAI Usage API — Per-Request Cost Tracking
- **Verdict:** Monitor (RouteIQ — architecture signal)
- **Projects:** RouteIQ
- **Rationale:** OpenAI added a usage API returning per-request token costs. Relevant to RouteIQ's cost tracking layer — one less thing to build if providers expose this natively. Reinforces the "build above the single-provider layer" thesis. File for architecture phase.
- **Action taken:** Logged to RouteIQ STATUS.

### Claude Code 2.x — MCP Tool Result Size Override
- **Verdict:** Integrate when convenient
- **Projects:** AI Innovation Radar (Phase 2 automation)
- **Rationale:** MCP server authors can now set per-tool result size limits up to 500K chars. Relevant to Phase 2 Radar automation — large file contents (OUTCOMES.md, STATUS files) can pass through MCP tool results without truncation. No action now — file for Phase 2 design.
- **Action taken:** Logged to AI Innovation Radar STATUS.

**Session summary:** LiteLLM is the standout finding — first "pause and adopt for evaluation" verdict issued for RouteIQ. This is the most important open research task in the portfolio right now. Everything else was clean signal or clean noise.

---

## Drop Session — April 1, 2026 — AI Dev Tools / Whisper / ESP ecosystem

**Batch source:** Grok Bot scout — daily AI dev tools scan
**Findings evaluated:** 4 · **Duplicates filtered:** 0 · **Noise filtered:** 1

### OpenAI Whisper v3 Turbo — Faster, Cheaper Transcription
- **Verdict:** Integrate when convenient
- **Projects:** PromptCast
- **Rationale:** Whisper v3 Turbo is faster and cheaper than the current Whisper model PromptCast uses, with comparable accuracy on clean audio. At current PromptCast usage levels the cost difference is small, but it scales. The upgrade path is low friction — same API, different model string. Benchmark on a test set of 10 episodes before switching.
- **Action taken:** Logged to PromptCast STATUS. Benchmark task added to next session focus.

### ESP-IDF v5.2 Stable — WiFi Stack Improvements
- **Verdict:** Integrate when convenient
- **Projects:** GardenNode
- **Rationale:** ESP-IDF v5.2 stable includes memory management improvements and WiFi stack stability fixes. Directly relevant to GardenNode's intermittent MQTT reconnect issue — the reconnect drop may be a known WiFi stack bug addressed in this release. Review the v5.2 changelog before the next GardenNode debug session.
- **Action taken:** Logged to GardenNode STATUS.

### GitHub Copilot Workspace GA
- **Verdict:** Keep building — noise for this stack
- **Projects:** None
- **Rationale:** Jordan's stack is Claude Code / Cowork. Copilot GA is competitor ecosystem news, not an adoption candidate. No active project has a Copilot dependency.
- **Action taken:** Dismissed.

**Session summary:** Two clean actionable finds — Whisper v3 Turbo for PromptCast (low-friction cost improvement) and ESP-IDF v5.2 for GardenNode (potential fix for the active blocker). One noise item filtered. Good signal-to-noise ratio for a daily scan.
