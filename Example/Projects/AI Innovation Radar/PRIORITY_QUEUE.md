# PRIORITY QUEUE — AI Innovation Radar
> Last Updated: April 7, 2026
> Maintained by the Radar across all five modes. Updated every session.
> Purpose: instant answer to "what's the best thing I can work on right now?"

---

## ⚡ BEST MOVE RIGHT NOW

**Research LiteLLM before touching RouteIQ** — 45 minutes, no build required.
Is it a competitor or a foundation? This single answer unblocks all RouteIQ architecture decisions.

---

## 🔴 ACT NOW — High impact, time-sensitive or blocking

### #1 — Research LiteLLM — competitor or foundation for RouteIQ?
**Project:** RouteIQ — validation phase
**Effort:** 45 minutes
**Why now:** RouteIQ has no architecture and no build started — this is the right time to assess. LiteLLM has 10K+ stars and active production deployments. If it already solves the problem, RouteIQ either builds on top of it or pivots. Cheaper to find out now than after building.
**What to do:** Read LiteLLM docs. Answer: (1) budget enforcement at developer level? (2) static config or dynamic routing intelligence? (3) developer-facing API or self-hosted only? (4) does RouteIQ's thesis survive alongside it?
**Source:** April 3 Drop

### #2 — Diagnose GardenNode MQTT reconnect drops
**Project:** GardenNode — primary technical blocker
**Effort:** 60–90 minutes firmware session
**Why now:** MQTT transmission is the core data pipeline for the entire project. Everything else (dashboard, multi-node, field testing) waits on this. ESP-IDF v5.2 may contain the fix — review changelog first, then patch.
**What to do:** (1) Review ESP-IDF v5.2 WiFi changelog. (2) Add verbose reconnect logging. (3) Reproduce drop consistently. (4) Apply fix — likely keepalive interval or reconnect backoff. (5) Push firmware to GitHub.
**Source:** GardenNode STATUS + April 1 Drop (ESP-IDF v5.2)

---

## 🟠 HIGH VALUE — Do within the next 1–2 weeks

### #3 — Benchmark Whisper v3 Turbo vs. current Whisper on PromptCast
**Project:** PromptCast
**Effort:** 30 minutes
**Why:** Cost improvement at scale, same API surface. Low-friction upgrade if benchmark passes. Test on 10 real episodes — accuracy and transcription time.
**What to do:** Run the same 10 episodes through current Whisper and Whisper v3 Turbo. Compare: accuracy (spot-check chapter timestamps), speed, and cost per episode.
**Source:** April 1 Drop

### #4 — Fix PromptCast chapter marker timestamp drift
**Project:** PromptCast — quality issue
**Effort:** 45 minutes
**Why:** Timestamps occasionally off by 10–15 seconds on longer episodes. Affects perceived quality for power users. Investigate Whisper word-level timestamp granularity.
**What to do:** Pull a long episode with known timestamp drift. Inspect raw Whisper output for word-level timing. Adjust chapter marker extraction logic.
**Source:** PromptCast STATUS

---

## 🟡 QUEUE — Good value, no time pressure

### #5 — Draft WordPress/Substack publish integration spec for PromptCast Phase 2
**Project:** PromptCast — Phase 2
**Effort:** 30 minutes
**Why:** Publish integration is the most-requested Phase 2 feature. Writing the spec costs nothing and keeps the option well-defined when time opens up.
**What to do:** Write a one-page spec: what data gets sent, which APIs are involved, what the UX looks like. Don't build yet.
**Source:** PromptCast PROJECT file — Phase 2 open questions

### #6 — Run Survey scan on RouteIQ (full competitive landscape)
**Project:** RouteIQ — validation
**Effort:** 45 minutes (Radar Survey mode)
**Why:** After the LiteLLM research (#1), a full Survey scan will surface any other players in the space. Per Radar rules: baseline before building.
**What to do:** Trigger Survey mode on RouteIQ. Radar runs the scan autonomously.
**Source:** Radar operating rules — baseline before building

---

## 🔵 MONITOR — Logged, no action yet

| Finding | Project | Trigger to act |
|---------|---------|---------------|
| Castmagic bulk processing | PromptCast | If they lower pricing or add reactive AI features |
| Anthropic billing API | RouteIQ | RouteIQ enters architecture phase |
| OpenAI usage API | RouteIQ | RouteIQ enters architecture phase |
| TinyML on ESP32 (anomaly detection) | GardenNode | GardenNode enters Phase 2 |
| ElevenLabs Turbo v2.5 | PromptCast | If PromptCast adds audio output features |

---

## ✅ COMPLETED / CLOSED

| Item | Date closed | Outcome |
|------|-------------|---------|
| PromptCast: launch to production | April 2, 2026 | Live at promptcast.app |
| PromptCast: pre-launch code complete | March 28, 2026 | Stripe, rate limiting, smoke tests done |
| GardenNode: sensor calibration | March 30, 2026 | All three sensors reading correctly |
| RouteIQ: concept documented | March 25, 2026 | Thesis written, validation phase begun |
