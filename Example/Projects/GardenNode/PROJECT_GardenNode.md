# PROJECT: GardenNode
> Last Updated: April 2026
> Status: Firmware development

---

## What It Is

GardenNode is an ESP32-based wireless sensor node for home gardens and small-scale growing operations. Each node reads soil moisture, ambient temperature, humidity, and light levels, then transmits readings to a lightweight dashboard via WiFi. Designed for non-technical gardeners — plug in the probe, connect to WiFi, done.

---

## Why I'm Building It

Commercial garden sensors are either too simple (single moisture reading, no history) or too expensive ($80–200 per node, proprietary apps). ESP32 hardware costs under $8. There's a clear gap for an open, affordable, well-designed sensor with a good dashboard. Also a personal itch — I killed a lot of plants before I started measuring.

---

## Current Stack

| Layer | Technology |
|-------|-----------|
| Firmware | ESP32 / Arduino framework via PlatformIO |
| Sensors | Capacitive soil moisture + DHT22 (temp/humidity) + BH1750 (light) |
| Connectivity | WiFi → MQTT broker |
| Backend | Lightweight Node.js MQTT subscriber + time-series DB |
| Frontend | Simple React dashboard (planned — Phase 2) |
| Power | USB or 18650 LiPo with solar charge option |

---

## GitHub Repo

```
https://github.com/jellis-builds/gardennode.git
```

---

## Key Decisions Made

- MQTT over HTTP for sensor transmission — lower overhead, better for battery life
- Capacitive over resistive moisture sensors — resistive corrodes in weeks
- PlatformIO over Arduino IDE — better dependency management and CI
- OTA firmware update support from day one — avoid physical reflashing in the garden

---

## Open Questions

- LoRa vs. WiFi for outdoor range? WiFi works for most home gardens but LoRa opens up larger plots
- Best time-series DB for this scale? InfluxDB vs. SQLite with timestamps vs. Postgres
- TinyML feasibility for local anomaly detection on the ESP32?

---

## Moat / Differentiation

Open source hardware + software. Modular probe design. Dashboard focused on actionable alerts ("water tomatoes today") not just raw readings. Total BOM cost under $15/node.

---

## Phase Plan

### Phase 1 — Firmware + single node (CURRENT)
Reliable sensor readings, WiFi transmission via MQTT, OTA update support. One node working end-to-end.

### Phase 2 — Multi-node + dashboard
React dashboard, multi-node support, plant profiles with watering recommendations.

### Phase 3 — Kit + community
Sell assembled kits, open-source everything, build community around it.
