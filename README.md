# Smartwatch Alert & Smart Ambulance Box

![System Architecture](docs/architecture.png)

🔗 [View the interactive diagram live on Mermaid](https://mermaid.ai/view/7751f0bd-ab29-4e04-9001-d90444d2c3d6)

An IoT-based emergency monitoring system connecting patients, ambulances and medical managers through a smartwatch, an embedded ambulance unit and a central platform.

> ⚠️ **Prototype only.** This is not a certified medical emergency system. Real deployment would require additional safety engineering, cybersecurity, privacy controls and regulatory validation.

---

## Overview

The system is made of two edge devices that share the same backend and data model:

- **Smartwatch (Wear OS)**: worn by the patient; sends manual SOS and automatic fall alerts with location and timestamp.
- **Smart Ambulance Box (ESP32)**: installed in the vehicle; sends GPS position, fuel level and temperature data, and buffers data locally when offline.
- **Platform**: MQTT broker, backend API and database, with a patient app and a manager dashboard.

## Features

- Manual SOS button and automatic fall detection
- Location sharing with timestamps
- Ambulance telemetry: GPS, fuel level, cabin and equipment temperature
- Offline buffering with automatic replay after reconnection
- Manager dashboard with map, alerts and live indicators

## Architecture

| Part | Flow |
|---|---|
| Patient side | Wear OS watch → motion sensors + GPS → on-device fall detection → MQTT / backend |
| Ambulance side | GPS, fuel and temperature sensors → ESP32 → local persistent queue → 4G → MQTT broker |
| Platform side | MQTT broker → backend services → database + alert processing → patient and manager apps |

## Tech Stack

| Layer | Technology |
|---|---|
| Watch app | Kotlin (Wear OS) |
| Fall detection | Threshold baseline, then lightweight model (decision tree / 1D CNN) via TensorFlow Lite |
| Ambulance firmware | ESP32 (C/C++) |
| Sensors | GPS module (e.g. NEO-6M), DS18B20 temperature sensors, fuel sensor or potentiometer (simulation) |
| Connectivity | 4G module (primary), LoRa (optional) |
| Offline storage | MicroSD / flash |
| Messaging | MQTT (Mosquitto) |
| Backend | FastAPI or Node.js |
| Database | PostgreSQL or Firebase |
| Apps | Flutter (patient app), Flutter or web (manager dashboard) |

## MQTT Topics

```
patients/{patient_id}/location
patients/{patient_id}/alerts
ambulances/{ambulance_id}/location
ambulances/{ambulance_id}/fuel
ambulances/{ambulance_id}/temperature
```

Example ambulance payload:

```json
{
  "ambulance_id": "AMB_01",
  "latitude": 36.8065,
  "longitude": 10.1815,
  "fuel_level": 75,
  "cabin_temperature": 24,
  "equipment_temperature": 5,
  "timestamp": "2026-12-03T10:00:00Z"
}
```

## Offline Reliability

When the network is lost, the ambulance unit keeps collecting data and stores it persistently. After reconnection it replays the queue, and the backend acknowledges and deduplicates records using unique message IDs.

**Flow:** Collect → Persist → Detect outage → Replay → Acknowledge → Deduplicate → Retire

> MQTT QoS 1 is at-least-once, so duplicates are possible. Local storage, acknowledgments, retries and server-side deduplication are all required.

## Project Targets

| Target | Verification |
|---|---|
| Fall detection above 90% | Evaluated on a separate labeled test set (sensitivity, specificity, false positives) |
| Position every 10 seconds | Location record generated at a 10 s interval |
| No data lost offline | Disconnect, collect, reconnect, and verify each record is stored exactly once |

## Roadmap

1. **Hardware setup**: ESP32, GPS, temperature sensors, simulated fuel input
2. **Ambulance firmware**: acquisition, timestamps, 4G, persistent queue and retry
3. **Watch application**: SOS, motion sensors, location, alert transmission
4. **AI development**: data preparation, training, evaluation, on-device deployment
5. **Backend and apps**: broker, API, database, patient and manager interfaces
6. **Integration and testing**: outages, replay, duplicates, location interval, battery
