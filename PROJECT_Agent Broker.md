# PROJECT: Agent Broker
> Last Updated: April 13, 2026
> Priority: 🔵 Brainstorm / Concept Phase

---

## Current State
Concept phase. Thesis established, no code written, no architecture decided. Three blocking research items must be completed before any architecture decisions are made: verify OpenClaw, research Anthropic billing policy, evaluate Microsoft Agent Framework. All architecture decisions are on hold until these are done.

---

## Full Notes

### What It Does (Thesis)
Agent Broker sits above the model layer to enforce budget controls, route intelligently across AI providers, and give developers visibility and control over agent spend that doesn't exist natively. The core problem: AI agent workflows are hitting cost spikes up to 50x the flat rate for Pro/Max users — Anthropic has publicly confirmed this. No good native solution exists at the API tier yet.

### The Opportunity
- Anthropic confirmed the pain publicly (April 7, 2026 — agent billing policy shift announcement)
- Strategic question: how much runway before Anthropic builds native budget controls at the API tier?
- That research (item #2 below) directly sizes the window

### Blocking Research Items (must complete before architecture decisions)

**#1 — Verify OpenClaw on GitHub** (30 min)
210K+ stars confirmed by ByteBytego. Either a competitor (changes differentiation) or a foundation (accelerates build). Cannot make good architecture decisions while this is unknown.
- Find the repo, check: docs quality, last commit date, issue tracker activity, what problem it actually solves
- Map against Agent Broker thesis: competitor or foundation?

**#2 — Research Anthropic billing policy shift** (30 min)
- What exactly triggers pay-as-you-go threshold?
- Does it extend to API customers or subscriber-only?
- What billing controls does Anthropic expose natively — overlap with Agent Broker core features?
- Update market sizing assumptions

**#3 — Microsoft Agent Framework evaluation** (60 min)
RC status, multi-provider (Anthropic + Google + OpenAI + local), MCP/A2A interoperability built in.
- Does it handle budget enforcement / token spend tracking?
- Static config or dynamic routing intelligence?
- Developer-facing API or internal framework?
- Does Agent Broker's thesis survive on top of it?

### Competitive Landscape (research in progress)
- OpenClaw — unverified, 210K+ stars, unknown problem mapping
- Microsoft Agent Framework — RC, multi-provider, MCP/A2A native — most significant open question
- frdel/agent-zero — Python autonomous agent framework, 8K stars — lower priority
- Google ADK (Vertex AI) — single-provider by design, less relevant to multi-provider thesis
- OpenAI Codex CLI MCP investment (April 2026) — evidence MCP is becoming cross-provider table stakes

### MCP / Architecture Notes
- MCP OAuth (CIMD/SEP-991) now production-shipped — relevant if Agent Broker uses remote MCP servers with auth
- Gemini Flex/Priority inference tiers (cheaper background batch, guaranteed capacity) — relevant to routing/cost logic when architecture phase begins

---

## Progress Journal

### March 30, 2026 — Concept Initialized
Thesis established. Competitive landscape research backlog identified. Architecture decisions deferred pending research.

### April 7, 2026 — Thesis Validated + Threat Signal
Anthropic publicly confirmed agent cost spikes (up to 50x). Validates the problem Agent Broker is designed to solve. Adds urgency to billing policy research — how much runway before Anthropic builds this natively?
