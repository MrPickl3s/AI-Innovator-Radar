# STATUS: GardenNode
> Last Updated: April 7, 2026

---

## Current State

Firmware development phase. ESP32 is reading soil moisture and temperature reliably on the bench. WiFi connection and MQTT transmission are working. OTA update scaffolding is in place but not yet tested end-to-end. Primary blocker: MQTT transmission drops intermittently when the broker is on a different subnet — suspect a timing issue in the reconnect logic.

## Active Blockers

- MQTT reconnect instability on subnet transitions — needs diagnosis before field testing
- DHT22 library has a known timing conflict with the MQTT keepalive loop — workaround needed
- Solar charging circuit not yet designed (non-blocking for Phase 1)

## Next Session Focus

- Diagnose MQTT reconnect drops (add logging, reproduce consistently, patch)
- Test DHT22 + MQTT concurrency fix (move DHT22 reads to a FreeRTOS task)
- Push current firmware to GitHub with a clean README

---

## Relevant Innovations

> This section is updated by the AI Innovation Radar when a Drop or Survey session surfaces something applicable. Each entry is a pointer — see OUTCOMES.md for full analysis.

**[2026-04-02] ESP-IDF v5.2 stable release** — Memory management improvements and better WiFi stack stability. Relevant to GardenNode's intermittent reconnect issue. Verdict: Integrate when convenient — review WiFi stack changelog before next debug session. → See OUTCOMES.md

**[2026-04-04] TinyML on ESP32 — anomaly detection pattern** — Community pattern for running lightweight anomaly detection on ESP32 using TensorFlow Lite Micro. Relevant to Phase 2+ (local "something is wrong with your plant" detection without cloud roundtrip). Verdict: Monitor — not current phase. → See OUTCOMES.md

---

## Progress Journal

### April 4, 2026 — MQTT transmission working, reconnect issue found

Got end-to-end transmission working: ESP32 reads sensors → publishes to MQTT broker → Node.js subscriber logs the message. Stable on same network. Discovered the reconnect drop issue when testing from a different subnet — logging shows the client sends CONNECT but never receives CONNACK before timeout. Likely a keepalive interval mismatch. Investigating.

### March 30, 2026 — Sensors calibrated

All three sensors (moisture, temp/humidity, light) reading correctly after calibration. Moisture sensor required a dry/wet calibration pass — raw ADC values mapped to 0–100% range. DHT22 timing issue first noticed here when running with WiFi active — intermittent -1 reads. Suspect interrupt conflict.

### March 25, 2026 — System initialization

GardenNode project initialized. Hardware selected, PlatformIO environment set up, first blink test passed. GitHub repo created.
