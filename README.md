# MedTrack — Wireless Multi-Room RFID Medical Asset Tracking System

**MedTrack** is a low-cost, wireless IoT asset-tracking system designed to monitor the real-time location and movement of critical medical equipment across multiple hospital rooms (`ROOM_1`–`ROOM_5`). In clinical environments, misplaced or unlogged equipment—such as infusion pumps, monitors, wheelchairs, and portable diagnostic units—leads to operational delays and manual inventory overhead. MedTrack replaces error-prone manual registers with distributed, battery-powered RFID reader nodes that transmit equipment check-ins wirelessly to a centralized live dashboard.

---

## System Architecture & Data Flow

MedTrack uses a decoupled four-tier IoT pipeline running over a local 2.4 GHz Wi-Fi network:

```text
[5× ESP32 + MFRC522 Nodes] ──(Wi-Fi / MQTT :1883)──▶ [Mosquitto Broker] ──▶ [Python MQTT-to-HTTP Bridge] ──▶ [Node.js Backend & MedTrack Web Dashboard]
```

```mermaid
flowchart LR
  subgraph Hardware["5× Hospital Rooms (ESP32 + MFRC522)"]
    N1["ROOM_1: ICU Ward"]
    N2["ROOM_2: Emergency (ER)"]
    N3["ROOM_3: Operating Theater"]
    N4["ROOM_4: General Ward"]
    N5["ROOM_5: Biomedical Storage"]
  end

  subgraph Broker["Mosquitto MQTT Broker (Port 1883)"]
    M["medtrack/scan & medtrack/heartbeat"]
  end

  subgraph Bridge["Python MQTT-to-HTTP Bridge (mqtt_server/)"]
    PY["mqtt_server.py (paho-mqtt v2)"]
  end

  subgraph Backend["Node.js + Express Server (Port 5000)"]
    API["REST API (/api/scan, /api/heartbeat, CRUD)"]
    DB[("data/db.json")]
    SSE["SSE Stream (/api/events)"]
  end

  subgraph Frontend["MedTrack Web Dashboard (public/)"]
    UI["Live Rooms • Locator • Nodes • Logs • Settings"]
  end

  N1 & N2 & N3 & N4 & N5 -->|"Wi-Fi / MQTT :1883"| M
  M -->|"MQTT Subscribe"| PY
  PY -->|"HTTP POST /api/scan & /api/heartbeat"| API
  API <-->|"Safe JSON Read/Write"| DB
  API -->|"Real-Time SSE Push"| SSE
  SSE --> UI
```

---

## Core Components & Technical Implementation

| Layer | Implementation Details |
| --- | --- |
| **Edge Sensing & Control** | Five wireless room nodes (`ROOM_1`–`ROOM_5`), each pairing an ESP32 DevKit with a 13.56 MHz MFRC522 (RC522) RFID reader over SPI (`SDA/SS` → `GPIO 5`, `SCK` → `GPIO 18`, `MOSI` → `GPIO 23`, `MISO` → `GPIO 19`, `RST` → `GPIO 22`, powered strictly at **3.3V**). |
| **Power & Deployment** | Supports USB-C / 5V DevKit power or untethered single-cell 3.7V Li-ion battery operation via external TP4056 charging/protection modules. Firmware operates in `WIFI_STA` mode with automatic Wi-Fi and MQTT reconnection. |
| **Wireless Telemetry** | Lightweight MQTT messaging over 2.4 GHz Wi-Fi to a locally hosted Mosquitto broker (TCP port `1883`). Nodes publish scanned RFID tag UIDs to `medtrack/scan` (with debounce logic) and transmit 30-second health pings to `medtrack/heartbeat`. |
| **Middleware & Web Application** | A Python MQTT-to-HTTP bridge (`mqtt_server.py`) subscribes to broker topics and forwards events via HTTP to a Node.js / Express backend and live web dashboard. The UI updates room-level asset cards in under two seconds, monitors online/offline node status, and prompts instant registration for unknown tags. |

---

## Key Capabilities Achieved

- **Real-Time Multi-Room Visibility:** Tracks tagged equipment across five independent room zones (`ROOM_1` – ICU Ward, `ROOM_2` – Emergency (ER), `ROOM_3` – Operating Theater, `ROOM_4` – General Ward, `ROOM_5` – Biomedical Storage) simultaneously with sub-2-second dashboard latency.
- **Automated Node Health Monitoring:** 30-second heartbeats allow operators to detect offline, disconnected, or depleted reader nodes immediately (auto-flagged offline after > 2 minutes of silence).
- **Dynamic Tag Onboarding:** Unregistered RFID tags scanned at any node trigger an on-screen registration prompt without restarting the server or reflashing firmware, including a **Scan from ESP32** listener mode in the registration modal.
- **Flexible Powering:** Nodes can run over USB power or battery packs (e.g., 18650 + TP4056) without wall-outlet constraints during room placement while keeping hardware costs low.
- **Audit Logs, Search & Demo Mode:** Includes global quick-locate search, asset movement timelines, filterable audit logs with CSV export, and a hardware-free **Simulate RFID Tap** mode.

---

## ESP32-to-MFRC522 Wiring Table (VSPI)

| RC522 Pin | ESP32 GPIO | Notes |
| --- | --- | --- |
| `SDA (SS)` | `GPIO 5` | SPI Chip Select |
| `SCK` | `GPIO 18` | VSPI Clock |
| `MOSI` | `GPIO 23` | VSPI MOSI |
| `MISO` | `GPIO 19` | VSPI MISO |
| `RST` | `GPIO 22` | Reset |
| `3.3V` | `3V3` | **Strictly 3.3V — do NOT use 5V** |
| `GND` | `GND` | Ground |

---

## Setup & Run Guide (Mosquitto Laptop)

### Step 1: Ensure Mosquitto is Running on Port 1883

Start Eclipse Mosquitto on your laptop. For local LAN testing with ESP32 nodes, ensure your `mosquitto.conf` includes:

```conf
listener 1883
allow_anonymous true
```

### Step 2: Start the MedTrack Web Backend

```bash
cp .env.example .env
npm install
npm start
```

The web dashboard will be available at `http://localhost:5000`. On first run, `data/db.json` is automatically seeded with 5 rooms, 5 nodes, 24 medical assets, and sample scan logs.

### Step 3: Start the Python MQTT Bridge

```bash
pip install -r mqtt_server/requirements.txt
python mqtt_server/mqtt_server.py
```

### Step 4: Flash the 5 ESP32 + RC522 Boards

1. In Arduino IDE Library Manager, install **MFRC522** (by GithubCommunity) and **PubSubClient** (by Nick O'Leary).
2. Open `firmware/esp32_rfid_mqtt/esp32_rfid_mqtt.ino`.
3. Copy `firmware/esp32_rfid_mqtt/config.example.h` to `firmware/esp32_rfid_mqtt/config.h`.
4. Edit `config.h` with your 2.4 GHz Wi-Fi credentials, your laptop's LAN IPv4 address (`MQTT_BROKER_IP`), and set `ROOM_ID` (`"ROOM_1"` through `"ROOM_5"`) for each board before flashing.

> **Alternative Firmware Variants in `firmware/`:**
> - `firmware/esp32_rfid_node/` — Direct HTTP `POST` sketch (publishes directly to `/api/scan` and `/api/heartbeat` without Mosquitto or Python).
> - `firmware/ESP32_Prototype/` — Early single-node MQTT prototype sketch.

---

## Unified Data & API Contract

| Channel / Endpoint | Direction | Payload Schema |
| --- | --- | --- |
| `MQTT medtrack/scan` | ESP32 → Mosquitto → Python | `{"room_id": "ROOM_1", "tag_uid": "A3:4F:12:9B"}` |
| `MQTT medtrack/heartbeat` | ESP32 → Mosquitto → Python | `{"room_id": "ROOM_1", "ip": "192.168.1.101", "rssi": -58}` |
| `POST /api/scan` | Python → Web Backend | `{"room_id": "ROOM_1", "tag_uid": "A3:4F:12:9B", "source": "mqtt"}` |
| `POST /api/heartbeat` | Python → Web Backend | `{"room_id": "ROOM_1", "ip": "192.168.1.101", "rssi": -58}` |
| `GET /api/events` (SSE) | Web Backend → Browser UI | Pushes `scan`, `unregistered_tag`, `heartbeat`, `equipment_updated`, `room_updated` |

---

## Future Works & System Upscaling Roadmap

### 1. Hands-Free & Hybrid Identification
- **UHF RFID Doorway Portals (860–960 MHz):** Upgrade from short-range 13.56 MHz manual taps (3–5 cm) to directional UHF doorway antennas (2–5 m read range with multi-tag anti-collision) so moving crash carts and equipment are logged automatically without staff intervention.
- **BLE Beacon Localization:** Attach coin-cell BLE beacons to mobile assets and use the ESP32 nodes as passive RSSI scanners to maintain continuous room-level presence.
- **Custody Accountability & Motion Triggers:** Retain NFC/RFID for two-step staff-badge + asset-tag checkouts, and integrate low-power accelerometers on high-value assets to detect movement, drops, or unauthorized tampering.

### 2. Industrial-Grade Hardware & Power Redesign
- **High-Efficiency Power Regulation:** Replace standard DevKit linear regulators and interim converters with a dedicated single-cell 3.3V buck-boost IC (e.g., TPS63020 / TPS631000) or a protected 2S 7.4V Li-ion pack with a high-efficiency buck stage to extract full battery capacity without voltage sag.
- **Power-Path Charging & Battery Telemetry:** Integrate a power-path charging IC (enabling continuous operation while plugged in) alongside a fuel-gauge IC (e.g., MAX17048) to report live battery percentages and low-battery alerts per node on the dashboard.
- **Custom PCB, Enclosure & PoE:** Transition from jumper-wired breadboard modules to a custom 2-layer PCB around a bare ESP32 module inside a 3D-printed wall-mount enclosure with local RGB LED and piezo buzzer feedback. Add a Power over Ethernet (PoE) variant for permanent doorway installations.

### 3. Production Firmware, Security & Infrastructure
- **Unified Containerized Backend:** Subscribe to MQTT directly inside the Node.js backend (removing the standalone Python bridge), store full movement histories in PostgreSQL / TimescaleDB, and deploy the broker, API, and database via Docker on a dedicated Raspberry Pi or cloud server.
- **Encrypted Communications & Access Control:** Disable anonymous MQTT access and enforce MQTT over TLS (port `8883`) with per-node credentials or X.509 certificates to prevent spoofed scans.
- **Edge Resilience & Fleet Management:** Buffer timestamped scans in ESP32 LittleFS / NVS flash during Wi-Fi outages for automatic sync upon reconnection, add a Wi-Fi captive portal for zero-code room provisioning, and enable Over-The-Air (OTA) firmware updates across all deployed nodes.

### 4. Clinical Analytics & Smart Workflows
- **Interactive Hospital Floor Plan:** Evolve static room cards into a live SVG floor map displaying real-time asset pins, node health/battery status, and historical movement paths.
- **Geofencing & Automated Alerts:** Define restricted zones (such as ICU boundaries or building exits) to trigger instant local buzzer alarms and WebSocket, SMS, or Telegram notifications on unauthorized asset removal.
- **PAR-Level Monitoring & Lifecycle Tracking:** Configure minimum equipment thresholds per department to flag shortages, compute asset utilization and dwell-time analytics, add a downlink "Find Me" paging trigger to beep/blink misplaced devices, and track operational states (`Available`, `In Use`, `Needs Sterilization`, `Maintenance Due`).

---

## License

This project is licensed under the [MIT License](LICENSE).
