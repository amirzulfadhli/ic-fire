# I.C. FIRE

**Intelligent Cluster Fire Detection System**

I.C. FIRE is an experimental IoT system for exploring distributed early detection of forest fires using multiple low-cost sensor nodes communicating with a central base station.

Instead of relying on a single detector, the concept places multiple sensing nodes across an area. When a node detects a possible fire condition, it transmits an alert to a base station, which provides local warning and can forward event information to a remote monitoring service.

## Motivation

Forest fires can spread rapidly, particularly when detection is delayed in remote areas.

I.C. FIRE explores whether a distributed network of inexpensive embedded devices could provide an additional early-warning layer by placing multiple sensing points throughout an environment.

The project was developed as a prototype and proof-of-concept rather than a production wildfire-detection system.

## Prototype Architecture

The experimental system used ESP32 devices in two primary roles:

```text
Sensor Node
ESP32 + Fire Sensor
        │
        │ ESP-NOW
        ▼
Base Station
ESP32
 ├── LED alert
 └── Buzzer
        │
        │ Internet / HTTP experiment
        ▼
Cloud / Monitoring Interface
```

The prototype separated local communication from internet connectivity so a sensor node could communicate directly with the base station.

## Implemented Prototype

The development experiments included:

* ESP32 sensor node
* ESP32 base station
* Flame sensor testing
* Touch sensor used during communication testing
* ESP-NOW communication between ESP32 devices
* LED warning output
* Buzzer warning output
* HTTP requests for cloud telemetry experiments
* GPS experiments for attaching location information to detection events
* Serial debugging and device-status output

## Hardware

### Sensor Node

The experimental sensor node used an ESP32 with a fire-detection input.

During proof-of-concept testing, a touch sensor was also used as a convenient way to simulate a detection event.

A commonly used prototype input pin was:

```text
Sensor → GPIO 23
```

### Base Station

The receiving ESP32 provided immediate local feedback.

Prototype assignments included:

```text
LED    → GPIO 4
Buzzer → GPIO 21
```

### GPS Experiment

A NEO-6M GPS module was later tested for attaching location information to events.

The ESP32 experiment used:

```text
GPS TX → ESP32 RX GPIO 16
GPS RX → ESP32 TX GPIO 17

Baud rate: 9600
```

## Communication

### ESP-NOW

ESP-NOW was explored as the local communication mechanism between sensor nodes and the base station.

This allowed ESP32 devices to exchange small alert messages directly without requiring every sensing node to communicate through a conventional Wi-Fi network.

### Cloud Communication

HTTP communication was also tested for sending event information from the connected system to a remote service.

ThingSpeak was used during early cloud experiments.

One important engineering issue encountered during development was coordinating ESP-NOW communication with HTTP requests without one communication path interfering with the other.

The prototype later experimented with polling intervals and less-blocking program structure to improve this behavior.

## Detection Concept

The basic experimental workflow was:

```text
Environmental condition
        ↓
Sensor reading
        ↓
ESP32 sensor node
        ↓
Detection threshold
        ↓
ESP-NOW alert
        ↓
Base station
        ↓
LED + buzzer
        ↓
Optional cloud update
```

The prototype demonstrated the communication and alerting architecture.

It did **not** establish scientifically validated wildfire-detection accuracy.

## Monitoring Concept

A later monitoring-interface concept included:

* Device locations on a map
* Device connectivity status
* Last-seen information
* Detection/event logs
* Cluster filtering
* Event severity
* User authentication

These features represent the direction of the monitoring platform and should not be interpreted as evidence that every feature reached production implementation.

## Security Considerations

Security considerations explored during the project included:

* Unique identification for individual devices
* Validation of expected message formats
* Authenticated access to the monitoring website
* HTTPS for web communication
* Keeping sensing devices from being directly exposed to the public internet
* Restricting unauthorized firmware modification

These were prototype-level design considerations rather than a formally audited security architecture.

## Current Limitations

I.C. FIRE remains an experimental prototype.

The project has not demonstrated:

* Field-validated wildfire detection
* Large-scale forest deployment
* Long-term outdoor reliability
* Scientifically measured false-positive rates
* Certified emergency-alert capability
* Production-grade environmental enclosures
* Autonomous drone surveillance
* Clinical or safety-critical certification

Environmental fire detection is significantly more difficult than detecting a flame under controlled prototype conditions.

A real deployment would require extensive testing against smoke, temperature, humidity, sunlight, dust, weather, vegetation, and other environmental variables.

## Future Research

A future version could investigate:

* Multiple environmental sensors instead of a single flame detector
* Temperature and humidity sensing
* Smoke and gas measurements
* Sensor fusion
* LoRa or LoRaWAN for longer communication range
* Solar-powered nodes
* Low-power sleep modes
* Weather-resistant enclosures
* GPS-tagged events
* False-positive analysis
* Redundant base stations
* Offline event buffering
* Controlled outdoor experiments

Machine learning could eventually assist with sensor fusion, but only after sufficient real-world sensor data has been collected and validated.

## Repository Structure

```text
ic-fire/
├── README.md
├── firmware/
├── hardware/
└── docs/
```

The original experimental source code has not yet been fully reconstructed in this repository.

Future firmware added here should clearly distinguish recovered original code from newly reconstructed implementations.

## Project Status

**Experimental IoT prototype / documentation recovery in progress.**

The current goal is to accurately preserve the original ESP32 fire-detection experiments before considering a redesigned second-generation system.

## Long-Term Vision

The long-term concept behind I.C. FIRE is a distributed network of low-cost environmental sensing nodes capable of providing early indications of possible fires in remote areas.

A future system would complement — not replace — established wildfire-monitoring and emergency-response infrastructure.
