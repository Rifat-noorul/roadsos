# 🚨 RoadSOS – Smart Roadside Accident Detection System

**Detect Faster. Respond Smarter. Save Lives.**

RoadSOS is an IoT-based roadside accident detection and monitoring system designed to identify potential accident events on isolated roads and accident-prone zones. It combines vibration and sound sensing with wireless communication and a real-time web dashboard to improve incident awareness.

## 🎯 Problem Statement

Accidents on isolated roads and accident-prone stretches may go unnoticed, delaying emergency awareness and assistance. RoadSOS aims to bridge this gap through automated roadside event detection and real-time incident reporting.

## 💡 Our Solution

RoadSOS uses a dual-sensor detection mechanism to identify suspicious road events.

When vibration and sound sensors are triggered within a predefined time window:

1. Arduino processes the sensor signals.
2. ESP32 receives the detection trigger.
3. ESP32 sends incident information to Supabase.
4. The web dashboard receives the incident through Supabase Realtime.
5. The incident is displayed with its roadside node location.

## ⚙️ System Architecture

**Sensors → Arduino Uno → ESP32 Gateway → Supabase → Live Web Dashboard**

## 🔧 Hardware Components

| Component | Purpose |
|---|---|
| Arduino Uno | Sensor processing |
| ESP32 | Wireless gateway |
| SW-420 Vibration Sensor | Detects vibration |
| LM393 Sound Sensor | Detects sound threshold |
| SIM800L GSM Module | Planned SMS alert integration |

## 💻 Software & Technologies

- Arduino IDE – Microcontroller programming
- Embedded C/C++ – Sensor and gateway logic
- HTML, CSS, JavaScript – Web dashboard
- Leaflet.js – Interactive incident map
- Supabase – Database and real-time updates

## 🌐 Key Features

- Dual-sensor event detection
- Real-time incident reporting
- ESP32-based wireless communication
- Cloud-based incident storage
- Live web dashboard
- Location-based incident visualization

## 📍 Current Prototype Status

The current prototype successfully demonstrates:

- Vibration and sound sensor triggering.
- Arduino-to-ESP32 communication.
- ESP32-to-Supabase incident upload.
- Real-time incident display on the web dashboard.

**Note:** The prototype uses preconfigured node coordinates rather than live GPS positioning. The SIM800L SMS alert integration is planned and is not yet operational. Sensor coincidence indicates a potential incident, not a confirmed accident.

## 🚀 Future Enhancements

- SIM800L-based SMS notifications.
- GPS-based dynamic location tracking.
- ESP-NOW communication between multiple roadside nodes.
- Multi-node deployment across accident-prone zones.
- Improved event classification to reduce false alerts.
- Emergency response coordination.

## 🌍 Impact

RoadSOS aims to improve road safety by reducing the time between potential incident detection and awareness, especially in isolated and accident-prone areas.

---

**RoadSOS – Detect Faster. Respond Smarter. Save Lives.**
