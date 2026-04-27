# STATUS: RouteIQ
> Last Updated: April 7, 2026

---

## Current State

Concept / validation phase. Thesis is intact but unvalidated. No build has started and none should start until the competitive landscape is understood and the minimum provable spec is defined. Two open research tasks are blocking architecture decisions.

## Active Blockers

- Competitive analysis not done — who's already building this?
- Minimum provable version not yet defined
- Time constraint: 2–3 hrs/week available for this project at current priority
- First customer rule: must solve Jordan's own routing problem before pitching externally

## Next Session Focus

Validation session — not a build session. Answer: (1) what exists in this space already, (2) what is the smallest thing that proves the thesis, (3) does this solve a problem Jordan actually has today?

---

## Relevant Innovations

> This section is updated by the AI Innovation Radar when a Drop or Survey session surfaces something applicable. Each entry is a pointer — see OUTCOMES.md for full analysis.

**[2026-04-03] LiteLLM v1.x — Open source LLM proxy with provider routing** — Open source proxy layer supporting 100+ LLM providers with unified API. Direct competitive signal — must assess before any RouteIQ architecture decisions. Is this a competitor or a foundation? Verdict: Pause and adopt for evaluation — research required before next build session. → See OUTCOMES.md

**[2026-04-03] OpenAI usage API — per-request cost tracking** — OpenAI added a usage API that returns per-request token costs. Relevant to RouteIQ's cost tracking layer — one less thing to build if the provider exposes it natively. Verdict: Monitor — file for architecture phase. → See OUTCOMES.md

**[2026-04-05] Anthropic billing API — organization-level spend tracking** — Anthropic released organization-level spend tracking via API. Same signal as OpenAI usage API — provider-native cost visibility is improving. RouteIQ's differentiation must be cross-provider intelligence, not single-provider cost tracking. Verdict: Monitor → See OUTCOMES.md

---

## Progress Journal

### April 3, 2026 — LiteLLM discovered — validation urgency increased

LiteLLM surfaced in a Drop session with 10K+ GitHub stars and active maintenance. Must determine if RouteIQ's thesis survives alongside it. Research task added to next session. No build decisions until this is resolved.

### March 25, 2026 — System initialization

RouteIQ concept documented. Thesis: cross-provider routing + budget enforcement for indie developers. Strategic question not yet answered: build vs. compete vs. build-on-top of existing open source. Validation before building — this is the rule.
