# HORIZON LOG — AI Innovation Radar
> Running log of macro AI trend entries · Triggered by "horizon update"

Each entry captures big-picture AI trends filtered through the lens of a solo builder with 5 active projects. Not tool evaluations — these are signals about where the landscape is shifting and what it means for Bob's portfolio over the next 3–12 months.

---

<!-- New entries are appended below this line, most recent first -->

---

## Horizon Entry — March 30, 2026

> Source: Five Perplexity daily scans processed in a single session. Signals synthesized across Claude Code, Gemini API/CLI, Microsoft Agent Framework, Perplexity, GitHub Trending. Filtered through all 6 active projects.

---

### Signal 1 — The Agentic Infrastructure Land Grab

Three major players — Anthropic, Google, and Microsoft — are simultaneously building the full agentic stack, and the velocity is high. In a single week: Anthropic shipped MCP elicitation support (structured mid-task input), conditional hooks, external UI interception of prompts, and multi-endpoint MCP env vars. Google shipped session resumption (24hr), audio-to-audio live models, tool + function calling composition, and research subagents in CLI plan mode. Microsoft shipped an Agent Framework release candidate with multi-provider support and MCP/A2A interoperability baked in.

This is not incremental. Three well-resourced players are racing to own the orchestration, routing, and human-in-the-loop layers that define what agentic apps can do. The infrastructure is getting dramatically more capable, fast.

**Portfolio implications:** For Agent Broker, the window is real but compressing — the competitive validation session is no longer optional. For Scene Genie and Energy Codes App, this is a gift: better infrastructure to build on at lower cost. For the Radar itself, the Cowork/Claude Code/MCP stack is being actively hardened by Anthropic week over week.

---

### Signal 2 — MCP Is Going Cross-Ecosystem

MCP started as an Anthropic-specific protocol. It is no longer. Microsoft's Agent Framework RC explicitly includes MCP/A2A interoperability. Google's Gemini CLI extended A2A timeouts. Perplexity's Computer integrates with agentic tool patterns. Multiple trend reports cited MCP as the default connector layer, not an Anthropic-only pattern.

The analogy is HTTP becoming the web standard — if it holds, building on MCP means your tools become broadly interoperable regardless of which model provider powers them. This is a significant validation of any bet placed on MCP-native tooling.

**Portfolio implications:** Agent Broker's thesis becomes more defensible if it speaks MCP/A2A natively — the connector layer is widening, not narrowing. The Radar's Cowork/MCP stack is positioned correctly. Any new project that involves tool integration should default to MCP from day one.

---

### Signal 3 — Provider-Native Middleware Compression

The features that would have been indie developer opportunities 12 months ago are being absorbed into provider stacks: session continuity (Gemini), structured billing and quota management (Gemini prepay/postpay), human-in-the-loop hooks (Claude Code PreToolUse → external UI), research subagents (Gemini CLI, Perplexity), multi-tool composition (Gemini API). The commodity middleware layer — thin API wrappers, simple routing, basic logging — is being foreclosed by the providers themselves.

The opportunity is shifting upward. What survives is the intelligence and UX layer that providers aren't building: cross-provider routing decisions, efficiency optimization, developer-facing budget enforcement, and the UX layer above the raw API surface. Simple wrapping is not a business. Intelligent brokering with real cross-provider value might still be.

**Portfolio implications:** Agent Broker's minimum provable thesis must operate above the commodity layer. The architecture question — validated by Claude Code 2.1.85's PreToolUse hook and Microsoft's Agent Framework RC — is whether Agent Broker owns the intelligence layer on top of existing frameworks, or tries to compete with them at the infrastructure layer. The former is viable for a solo builder. The latter is not.

---

### Signal 4 — Real-Time Voice Is Becoming a Production-Grade Stack Component

Three independent signals in one week: Gemini's `gemini-3.1-flash-live-preview` audio-to-audio model (no separate STT/TTS pipeline, streaming dialogue), ElevenLabs Flash v2.5 (75ms model latency, 135ms end-to-end TTFA), Murf Falcon (130ms TTFA, benchmarked faster than ElevenLabs Turbo). The latency bar for real-time voice agents has dropped by roughly 4x compared to where it was when Scene Genie's voice stack was originally scoped.

Voice is no longer an experimental or premium-only interface. It's becoming a standard production component with multiple viable providers at competitive price points and latencies that support natural conversation.

**Portfolio implications:** Scene Genie's post-launch voice tier evaluation is more interesting than originally anticipated. ElevenLabs Flash, Murf Falcon, and Gemini audio-to-audio are all candidates for a base tier upgrade that could meaningfully improve the core experience. Energy Codes App's Dr. Sue voice interface has a similar upgrade path. Neither warrants scope changes pre-deployment, but the post-launch roadmap for both projects should treat voice as a first-class upgrade target, not a secondary feature.

---

### Signal 5 — The Research-to-Action Gap Is Collapsing

Perplexity shipped Computer (agentic browser/desktop control), a GPT-5.3-Codex coding subagent, and Custom Skills (user-defined reusable workflows) in a single week. The gap between "finding information" and "doing something with it" is compressing rapidly. AI research tools are eating their own handoff layer — the step between research and execution that used to require a human to bridge.

For a solo builder running 10–15 hours per week, this is one of the most practically significant macro shifts of the quarter. Every hour saved in the research-to-action handoff is an hour that goes to building. The Radar's Perplexity-based scanning workflow has a direct upgrade path via Custom Skills — encoding quality filters, project mapping, and output format directly into Perplexity so the Drop workflow becomes tighter and faster.

**Portfolio implications:** Evaluate Perplexity Custom Skills at the next Radar session — this is a near-zero-cost Radar upgrade with meaningful time savings. Longer term, the research-to-action collapse also accelerates the Survey mode protocol: landscape scans before new build phases get faster and cheaper as research tools get more capable. The "baseline before building" rule becomes easier to follow when baseline research takes minutes instead of hours.

---

**Horizon summary — March 30, 2026:** The defining macro theme of this week is that the agentic infrastructure layer is being built by everyone simultaneously and faster than expected. For Bob's portfolio, the practical implications split cleanly: Agent Broker needs a competitive validation session urgently before the window closes further; Scene Genie and Energy Codes App are beneficiaries of better infrastructure and should ship as planned; the Radar itself has a concrete upgrade path via Perplexity Custom Skills. The MCP cross-ecosystem signal is the most strategically durable finding — it validates the direction of the entire stack.

---

### March 27, 2026 — System Initialization
*HORIZON_log.md initialized as part of Cowork migration. First Horizon scan to be run on demand ("horizon update").*
