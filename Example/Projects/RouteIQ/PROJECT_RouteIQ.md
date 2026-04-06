# PROJECT: RouteIQ
> Last Updated: April 2026
> Status: Concept / validation phase

---

## What It Is

RouteIQ is a proposed API middleware layer that sits between indie developers' applications and major LLM providers (Anthropic, OpenAI, Google). It handles intelligent model routing — automatically selecting the right model and provider based on the request type, cost budget, and latency requirements — so developers don't have to hardcode model choices or manage provider switching logic themselves.

---

## Why I'm Building It

Indie developers building AI-powered apps are making expensive, fragile decisions at the code level: hardcoding model names, manually switching providers when prices change, having no visibility into what each request actually costs. RouteIQ would make these decisions automatically and transparently. The window may be open before the major providers build this natively.

---

## Current Stack

None yet — concept phase. Likely: Node.js API layer, provider SDKs, SQLite or Postgres for usage tracking.

---

## Key Decisions NOT Yet Made

- Is this developer-facing (an npm package / API endpoint) or a hosted proxy service?
- Freemium SaaS vs. open source with a hosted option?
- Start with two providers (Anthropic + OpenAI) or build multi-provider from day one?
- Does RouteIQ own the API keys or pass them through?

---

## Open Questions (must answer before building)

1. Does a credible competitor already exist that solves this well? (Research required)
2. What is the minimum provable version — the smallest thing that demonstrates the core value?
3. Does this solve Jordan's own problem first? (First customer rule)
4. What's the threat model — could Anthropic or OpenAI build this natively in 6 months?

---

## Moat / Differentiation (hypothesis, unvalidated)

Cross-provider intelligence — no single provider will build a routing layer that fairly evaluates their competitors. An indie-built neutral layer has a structural advantage. Usage transparency and budget enforcement are underserved for small developers.

---

## Phase Plan

### Phase 0 — Validation (CURRENT)
Answer the open questions. Competitive landscape research. Define the minimum provable API spec. Do not build before this is done.

### Phase 1 — Minimum provable version
Two-provider routing (Anthropic + OpenAI), cost tracking, basic budget caps. One developer (Jordan) using it in production.

### Phase 2 — Third provider + dashboard
Add Google/Gemini. Build usage dashboard. Open beta.
