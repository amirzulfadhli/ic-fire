# 🛸 I.C.FIRE — Autonomous Fire Detection Drone

[![Python](https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![IoT](https://img.shields.io/badge/Domain-IoT%20%26%20Robotics-FF6F00?style=for-the-badge)](https://github.com/amirzulfadhli/ic-fire)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> An automated Python-based drone system integrated with IoT sensors for early fire detection, hazard monitoring, and real-time alert dispatching.

---

## ⚡ Key Features

* 🚁 **Automated Aerial Monitoring:** Programmed flight routines for perimeter surveillance.
* 🔥 **Early Hazard Detection:** Sensor integration to identify rapid temperature shifts and fire signatures.
* 🚨 **Real-Time Telemetry & Alerts:** Instant notification dispatch upon detecting hazard conditions.

---

## 🛠️ Tech Stack & Components

| Category | Technology / Hardware |
| :--- | :--- |
| **Language** | Python / C++ |
| **Microcontroller / Compute** | Raspberry Pi / ESP32 |
| **Sensors** | Thermal / Flame Sensors, Environmental Sensors |
| **Communication** | Wi-Fi / MQTT Telemetry Protocols |

----
## 🛠 System Architecture

```mermaid
graph TD;
    Sensors[Thermal & Flame Sensors] -->|Telemetry Data| RaspberryPi[Raspberry Pi / ESP32];
    RaspberryPi -->|Flight Decisions| FlightController[Drone Flight Controller];
    RaspberryPi -->|MQTT Alerts| Cloud[Alert & Notification Server];
