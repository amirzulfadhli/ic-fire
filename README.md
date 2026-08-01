# 🛸 I.C.FIRE — Autonomous Fire Detection Drone

## 📝 Intro
I.C.FIRE is an automated aerial monitoring and early hazard detection system. Built using a combination of lightweight embedded compute and sensor arrays, the drone patrols designated perimeters to identify thermal anomalies, detect fire signatures, and automatically dispatch real-time alerts before hazards escalate.

## 🛠 Technologies I Used
- **Languages:** Python, C++
- **Hardware/Compute:** Raspberry Pi, ESP32
- **Sensors:** Thermal Infrared Sensors, Flame Sensors, Environmental Sensors
- **Protocols & Communication:** Wi-Fi, MQTT Telemetry

## ✨ Features
- **Automated Aerial Monitoring:** Pre-programmed flight routines optimized for low-altitude perimeter surveillance.
- **Early Hazard Detection:** Dual-sensor integration to recognize rapid ambient temperature spikes and flame spectrums.
- **Real-Time Telemetry & Alerts:** Low-latency MQTT message dispatching to notify emergency interfaces instantly upon threat verification.

## 🔄 The Process
1. **Hardware Integration:** Calibrated flame and thermal sensor arrays to interface cleanly with the ESP32 microcontroller via digital/analog pins.
2. **Telemetry Pipeline Setup:** Configured an MQTT broker network for lightweight communication between the sensor unit, Raspberry Pi processing unit, and alert dispatcher.
3. **Detection Algorithm:** Implemented threshold-based filtering and temporal moving averages in Python to prevent false positives from ambient heat sources.
4. **Testing & Calibration:** Conducted controlled heat test routines to fine-tune reaction times and telemetry responsiveness.

## 💡 What I Learned
- Handled sensor noise and signal jitter using software-level filtering algorithms.
- Understood the importance of network fail-safes in IoT alerting systems when connection drops occur during operation.
- Mastered bridging low-level hardware routines with higher-level Python application logic.

## 🚀 How It Could Be Improved
- **Computer Vision Integration:** Incorporate OpenCV and lightweight YOLO object detection on the Raspberry Pi to visually verify smoke/fire signatures alongside hardware sensors.
- **GPS Pathing:** Integrate GPS modules for dynamic pathing and waypoint navigation.
- **Battery Optimization:** Implement sleep modes for idle telemetry checks to extend operational flight runtime.

## ⚙️ Running the Project

### Prerequisites
- Python 3.9+ installed
- MQTT Broker (e.g., Mosquitto) configured

### Steps
```bash
# Clone the repository
git clone [https://github.com/amirzulfadhli/ic-fire.git](https://github.com/amirzulfadhli/ic-fire.git)
cd ic-fire

# Install dependencies
pip install -r requirements.txt

# Start the telemetry listener
python src/main.py
