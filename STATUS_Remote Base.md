# STATUS: Remote Base
> Last Updated: April 14, 2026
> Priority: 🟠 SECONDARY

---

## Current State

Hardware in hand. Freematics ONE+ Model H received and USB drivers installed on laptop. Firmware is code-complete at Phase 0.5 — J1939 PGN decoder (9 PGNs), SPN lookup table (53 Cummins ISB/ISL entries), JSON payload builders (4 event types), and DM1 fault debounce logic all written and desktop compile-verified (4.5% flash, 8.2% RAM). Committed to local git, not yet pushed to GitHub.

One critical unknown unresolved: **BAM reassembly** — whether the Freematics co-processor handles multi-frame DM1 messages transparently or a BAM handler needs to be built. Serial monitor on a live bus will answer this.

Phase 1 (cellular HTTP POST via SIM7600/Hologram) and Phase 2 (store-and-forward to microSD) are stubbed with TODOs in main.cpp, waiting on the hardware test.

## Next Session Focus

Flash firmware and verify on a live bus.

1. Install VS Code + PlatformIO
2. Flash Phase 0.5 firmware to Freematics ONE+ Model H
3. Plug into running bus — verify J1939 frames arrive on serial monitor
4. Observe BAM reassembly behavior — does co-processor handle multi-frame DM1 transparently?
5. Push firmware to GitHub

**The BAM question is the new primary unknown.** If the co-processor handles it transparently → proceed to Phase 1 (cellular). If not → build BAM handler before moving on.

## Relevant Innovations

**[2026-03-31] Open-SAE-J1939** — Confirmed as the starting point for J1939 PGN parsing on the Remote Base prototype hardware. Verdict: Integrate when convenient — use as prototype foundation. → See OUTCOMES.md (March 31 Remote Base firmware batch).

**[2026-04-14] Embedder — AI Firmware Code Gen from Datasheets ($29/month)** — Generates verified ESP32 driver code from datasheets with register citations. Closed-source SaaS. Solves the wrong layer for the current J1939 blocker (CAN bus parsing, not peripheral driver gen). Relevant when project enters peripheral integration phase. Verdict: Keep building / Monitor — trigger: J1939 hardware read complete, peripheral integration phase begins. → See OUTCOMES.md.

**[2026-04-14] ESP-IDF v6.0 — Major Framework Update (March 2026)** — Build system/security improvements, expanded hardware support. Breaking changes from v5.x including legacy driver removals; migration guide available. Remote Base is confirmed on Freematics firmware_v5 which targets an earlier ESP-IDF version — do not adopt until Freematics publishes v6.0 compatibility. Verdict: Keep building / Monitor — trigger: Freematics firmware_v5 v6.0 compatibility announced, OR new build phase requires framework upgrade. → See OUTCOMES.md.

---

## Progress Journal

### April 14, 2026 — Hardware Received + Phase 0.5 Firmware Complete
Freematics ONE+ Model H in hand, USB drivers installed. Firmware written and desktop compile-verified: J1939 PGN decoder (9 PGNs), SPN lookup table (53 Cummins ISB/ISL entries), JSON payload builders (4 event types), DM1 fault debounce logic. 4.5% flash / 8.2% RAM. Committed to local git. Phase 1 and Phase 2 stubbed with TODOs. Next session is the live bus flash-and-verify. BAM reassembly behavior is the one remaining unknown.

### March 31, 2026 — Firmware Stack Decided
Open-SAE-J1939 identified as J1939 parsing foundation. Freematics firmware_v5 identified as base firmware. PlatformIO Core upgrade to 6.1.19 flagged as prerequisite. First hardware PGN read session not yet completed — this is the current blocker.
