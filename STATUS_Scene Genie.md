# STATUS: Scene Genie
> Last Updated: April 13, 2026
> Priority: 🔴 PRIMARY

---

## Current State

Live in production at `scene-genie-rust.vercel.app`. Day 1 and Day 2 sprints complete. All core features shipped: PDF script upload, character select, record, AI response, playback. Post-deploy polish pass not yet confirmed closed.

## Open Items / Next Session Focus

- End-to-end practice session test: full flow (upload PDF → character select → record → AI response → playback)
- Fix browser tab title (currently shows "client" — update `client/index.html`)
- Consider custom domain (`scenegenie.app`)
- Authorize Apps Script Gmail OAuth + end-to-end pilot test (see Vehicle Inspection Agent for parallel context)

## Relevant Innovations

**[2026-03-27] ElevenLabs Flash v2.5** — 75ms model / 135ms end-to-end TTFA (~4x faster than current Google Neural2 baseline). Better latency story for premium tier. Verdict: Queue — benchmark against Neural2 at Phase 2 build. → See OUTCOMES.md.

**[2026-03-30] Hume EVI 3** — Emotional speech-to-speech model (53+ emotions, instruction-following). No acting app has integrated it. Potential moat-deepening upgrade for Phase 2 — scene partner goes from "expressive" to "genuinely reactive." Verdict: Queue — evaluate when Phase 2 build begins. → See OUTCOMES.md.

**[2026-04-06] Claude Code 2.1.92 — Per-Model Cost Breakdowns (`/cost`)** — Cache-hit visibility and per-model cost breakdown in `/cost`. Useful for auditing Scene Genie API spend once real-user traffic begins. Verdict: Integrate when convenient — run `/cost` when traffic starts. → See OUTCOMES.md.

**[2026-04-07] ⚠️ Message Batches API Deprecation — HARD DEADLINE April 30, 2026** — Anthropic retires 1M-token beta for Message Batches API on older Sonnet 4.5/4 models April 30. Initial grep returned zero matches for Scene Genie server code. 15-minute confirmation pass required before deadline. Verdict: Keep building — run the check. → See OUTCOMES.md.

**[2026-04-10] Gemini 3.1 Flash Live audio pipeline** — Monitor for Phase 2 benchmark vs. current stack. Trigger: Phase 2 build. → See OUTCOMES.md.

**[2026-04-13] Claude Mythos Preview** — Restricted enterprise model, not publicly accessible. When/if public API availability is announced, evaluate for Scene Genie model tier upgrade. Verdict: Monitor. → See OUTCOMES.md.

**[2026-04-14] ContextCompass** — Git history context bundling via MCP; claims 35–80% token reduction and 86–92% recall. Scene Genie is already in GitHub — zero restructuring needed. Verdict: Integrate when convenient — check GitHub stars (100+ threshold) and recent commits before adopting. → See OUTCOMES.md.

---

## Progress Journal

### March 30–31, 2026 — Day 1 Sprint
Model migration, parser hardening, UI polish.

### April 1, 2026 — Day 2 Complete
All tasks shipped, deployed to Vercel.

### April 2, 2026 — Live in Production
Deployed at scene-genie-rust.vercel.app. Post-deploy checklist items not yet confirmed closed.
