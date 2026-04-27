# STATUS: Agent Broker
> Last Updated: April 13, 2026
> Priority: 🔵 Brainstorm / Concept Phase

---

## Current State

Concept phase. Core thesis: AI agent workflows are hitting cost spikes (up to 50x flat rate for Pro/Max users) — Agent Broker sits above the model layer to enforce budget controls, route intelligently across providers, and give developers visibility and control that doesn't exist natively. No architecture decisions finalized. Active research backlog blocking design decisions.

## Open Research Items (must complete before architecture decisions)

1. **Verify OpenClaw on GitHub** (#2 in PRIORITY_QUEUE) — 210K+ stars confirmed by ByteBytego. Either a competitor (changes differentiation) or a foundation (accelerates build). 30 minutes.
2. **Research Anthropic billing policy shift** (#3 in PRIORITY_QUEUE) — Thesis validation + threat signal. Anthropic publicly confirmed agent cost spikes. Need to know: what triggers pay-as-you-go, does it extend to API customers, what native budget controls exist, how much runway before Anthropic builds this natively. 30 minutes.
3. **Microsoft Agent Framework research** (#5 in PRIORITY_QUEUE) — **v1.0 RELEASED April 3 (escalated to ACT NOW)** — Production-ready, unified Semantic Kernel + AutoGen, native MCP/A2A support. Biggest open question: competitor or best foundation? 60 minutes. Run with #1 and #2 in a single 2-hour block.

## Relevant Innovations

**[2026-03-30] frdel/agent-zero** — Python autonomous agent framework, 8K stars. Add to competitive landscape research alongside OpenClaw + Microsoft Agent Framework. Verdict: Monitor. → See OUTCOMES.md.

**[2026-03-30] Microsoft Agent Framework** — Multi-provider (Anthropic + Google + OpenAI + local), MCP/A2A interoperability built in. RC status at time of logging. Verdict: Pause and adopt for evaluation — research session required. → See OUTCOMES.md.

**[2026-04-14] Microsoft Agent Framework — v1.0 Production Release (April 3)** — RC → v1.0. Unified Semantic Kernel + AutoGen with production-committed API surface and native MCP support. Instability risk removed. Escalated from HIGH VALUE to ACT NOW. Run research session alongside OpenClaw (#1) and Anthropic billing (#2) in a single 2-hour block. Verdict: Pause and adopt (escalated). → See OUTCOMES.md.

**[2026-04-14] Google Gemini Code Assist 2.77.x — Gemini 3.1 Pro + 3.0 Flash Preview in IDE** — VS Code and IntelliJ plugin now exposes Gemini 3.1 Pro and 3.0 Flash in preview. Attribution telemetry bug fixed in 2.77.1. Market signal: Google competing in AI-native dev environment space. No active project uses Gemini Code Assist. Relevant context for Agent Broker competitive landscape once core research block completes. Verdict: Keep building / Monitor — trigger: competitive landscape session. → See OUTCOMES.md.

**[2026-04-14] DeerFlow — ByteDance Open-Source Autonomous Workflow Agent** — Positioned as "local AI employee" for research, coding, web, content multi-step workflows. Strong GitHub momentum reported (social sourcing — verify GitHub repo + stars before competitive landscape session). Thesis overlaps directly with Agent Broker's problem space. Additive to competitive landscape list alongside agent-zero, Google ADK, Microsoft Agent Framework. Verdict: Keep building / Monitor — trigger: competitive landscape session. → See OUTCOMES.md.

**[2026-04-03] Claude Code — MCP OAuth (CIMD/SEP-991, production confirmed)** — MCP OAuth is production-shipped. Relevant if Agent Broker uses remote MCP servers with auth. Architecture reference for build phase. Verdict: Integrate when convenient. → See OUTCOMES.md.

**[2026-04-06] Gemini Flex/Priority inference tiers** — Flex tier (background batch, up to 50% cheaper) + Priority tier (guaranteed capacity). Relevant to Agent Broker routing/cost logic — model tier selection is part of the budget enforcement thesis. Verdict: Monitor — revisit when entering architecture phase. → See OUTCOMES.md.

**[2026-04-07] Anthropic billing policy shift — agent cost spikes up to 50x** — Thesis validation AND threat signal. Anthropic confirmed the pain Agent Broker solves. Strategic question: how much runway before Anthropic builds native budget controls at the API tier? Research session required. → See OUTCOMES.md.

**[2026-04-10] Google Agent Development Kit (ADK) — Vertex AI** — Single-provider (Google/Vertex) by design — the constraint Agent Broker operates above. Less compelling than Microsoft Framework. Add 15 minutes to existing competitive landscape research. Verdict: Monitor. → See OUTCOMES.md.

**[2026-04-13] OpenAI Codex CLI — MCP fixes (April 11, 2026)** — OpenAI investing in MCP interoperability. Evidence that MCP is becoming table stakes across providers — thesis-supportive. Verdict: Keep building / awareness note. → See OUTCOMES.md.

**[2026-04-13] Claude Mythos Preview** — Anthropic's capability ceiling moving up. Restricted enterprise-only for now. Note for competitive landscape: model capability gap is narrowing industry-wide. Verdict: Monitor — trigger: public availability. → See OUTCOMES.md.

**[2026-04-13] Claude Code Billing — Third-Party Harness Pay-As-You-Go Requirement** — Anthropic has formally decoupled subscription limits from third-party harness usage (tools like OpenClaw now require separate pay-as-you-go API billing). Direct confirmation of the cost-control pain Agent Broker is built around. Research item #3 is now co-equal top priority with #2 (OpenClaw). Additional signal: the billing change may trigger migration toward open harnesses — worth mapping in the #3 research session. Verdict: Pause and adopt (schedule research). → See OUTCOMES.md.

---

## Progress Journal

### March 30, 2026 — Concept Initialized
Thesis established. Competitive landscape research backlog identified. Architecture decisions on hold pending OpenClaw verification, Anthropic billing research, and Microsoft Agent Framework evaluation.
