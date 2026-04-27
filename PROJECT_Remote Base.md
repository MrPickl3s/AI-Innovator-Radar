# PROJECT: Remote Base
> Last Updated: April 13, 2026
> Priority: 🟠 SECONDARY

---

## Current State
Firmware development phase. The primary technical blocker for the entire project is completing the first J1939 PGN read on actual hardware. Nothing downstream (server-side, cellular, dashboard) can progress until this is proven. Stack is decided. Next action is a 2–3 hour firmware session.

---

## Full Notes

### What It Does
Remote telematics and monitoring system for vehicles. Reads J1939 data from commercial vehicle CAN bus, transmits over cellular, and surfaces a dashboard for remote monitoring. Target use case: fleet operators or owner-operators who need real-time vehicle data without being physically present.

### Hardware Stack
- Microcontroller: [to be confirmed in first firmware session]
- CAN interface: J1939 protocol
- Cellular: [to be confirmed]
- Firmware platform: PlatformIO

### Firmware Stack (decided)
- **PlatformIO Core 6.1.19** — upgrade required before starting
- **Freematics firmware_v5** — base firmware
- **Open-SAE-J1939** — J1939 PGN parsing library (confirmed starting point)
- GitHub: push initial firmware after first successful PGN read

### First Firmware Session Checklist
1. Upgrade PlatformIO Core to 6.1.19
2. Pull Freematics firmware_v5 as base
3. Integrate Open-SAE-J1939 for PGN parsing
4. Attempt first J1939 PGN read on hardware
5. Push initial firmware to GitHub

Estimated effort: 2–3 hours

### Downstream Work (blocked until first PGN read)
- Server-side data ingestion
- Cellular transmission layer
- Dashboard / monitoring interface

---

## Progress Journal

### March 31, 2026 — Firmware Stack Decided
Open-SAE-J1939 confirmed as J1939 parsing foundation. Freematics firmware_v5 confirmed as base. PlatformIO Core 6.1.19 upgrade flagged as prerequisite. First hardware session not yet scheduled.
