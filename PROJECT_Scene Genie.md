# PROJECT: Scene Genie
> Last Updated: April 13, 2026
> Priority: 🔴 PRIMARY

---

## Current State
Live in production at scene-genie-rust.vercel.app. All core features shipped across Day 1 and Day 2 sprints. Post-deploy polish pass not yet confirmed closed — browser tab title still shows "client" and end-to-end flow test has not been run. No Phase 2 work started. Primary blocker is closing the post-deploy checklist before shifting attention.

---

## Full Notes

### What It Does
AI scene partner for actors. Upload a PDF script, select your character, record your lines, and receive an AI performance of the other character's response with realistic voice and timing. Designed for solo practice sessions.

### Tech Stack
- Frontend: React / Vite, deployed on Vercel
- Backend: Node.js server
- AI: Anthropic Claude (Haiku — cost-optimized) for dialogue generation
- TTS: Google Neural2 voices
- Deployment: Vercel (frontend), separate server deployment

### Architecture Decisions
- Haiku chosen over Sonnet/Opus for cost — Scene Genie is a real-time consumer app, latency and cost per session matter
- Google Neural2 for TTS — baseline choice, Phase 2 will evaluate faster/more expressive alternatives
- PDF parsing handled server-side for security and consistency

### Post-Deploy Checklist (open items)
- [ ] End-to-end flow test: upload PDF → character select → record → AI response → playback
- [ ] Fix browser tab title (currently "client" — update `client/index.html`)
- [ ] Consider custom domain (`scenegenie.app`)

### Phase 2 Roadmap (not started)
- Emotional TTS upgrade: Hume EVI 3 (53+ emotions, instruction-following) — highest signal Phase 2 item
- Latency upgrade: ElevenLabs Flash v2.5 (75ms / ~4x faster than Neural2)
- Visual UI iteration: onlook-dev/onlook when active UI work resumes

### Compliance / Deprecation Watch
- ⚠️ April 30, 2026: Confirm zero use of Message Batches API (beta 1M-token tier deprecating). Initial grep clean — 15-min confirmation pass required before deadline.

---

## Progress Journal

### March 30–31, 2026 — Day 1 Sprint
Model migration, parser hardening, UI polish complete.

### April 1, 2026 — Day 2 Complete
All tasks shipped. Deployed to Vercel.

### April 2, 2026 — Live in Production
scene-genie-rust.vercel.app live. Post-deploy checklist not yet confirmed closed.
