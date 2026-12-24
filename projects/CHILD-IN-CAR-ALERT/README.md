# Child Left in Car Warning System

**Event:** 13th Lower Northeastern SMTE Academic Conference & Project Presentation (Physics / Invention)  
**Year:** 2023 *(Developed Sep – Dec 2022, Presented 2023)*  
**Award:** **Gold Medal**  
**Team Size:** 3 members  
**Tech Stack:** Arduino C/C++ (Arduino IDE), NodeMCU ESP8266 V.2, Arduino Nano, PIR Motion Sensor, Force Sensor (FSR), DHT22 Temperature Sensor, GY-NEO6MV2 GPS Module (`TinyGPSPlus`), 1-Channel Relay, Emergency Warning Light, LINE Notify API, Google Maps

---

## My Role

- **System Designer, Embedded Developer, Hardware Assembler & Tester**
- Designed the dual-module hardware architecture (automatic engine-off backup power switch + multi-sensor detection and alert unit)
- Programmed the ESP8266 embedded firmware in Arduino C/C++ integrating PIR/Force sensing, DHT22 temperature danger classification, GPS coordinate parsing, relay control, and LINE Notify alerts
- Assembled the physical hardware enclosure and vehicle test setup
- Executed real-vehicle performance testing across temperature profiles, danger-level escalation, GPS accuracy, and alert reliability

---

## Overview

Children accidentally left inside parked vehicles face rapid hyperthermia—in Thailand's climate, cabin temperatures can become life-threatening within 10 minutes. This invention automatically activates when a vehicle's engine is turned off, detects a child inside via dual sensors (**PIR motion** + **car-seat Force Sensor**), classifies cabin danger into **3 temperature levels**, and triggers **3 escalating alert modes**—culminating in an emergency beacon and a Google Maps GPS location broadcast to rescue agencies.

---

## System Architecture & Logic

![System Architecture Diagram](images/system_architecture.jpeg)

```text
Car Ignition OFF (No Power from Car Charger)
  └── Arduino Nano + Relay switches to Backup Power Bank
        └── NodeMCU ESP8266 V.2
              ├── Detection: PIR Motion Sensor (Digital) OR Force Sensor (Analog)
              ├── Risk Classification: DHT22 Cabin Temperature
              │     ├── Level 1 (<= 43.8 °C): Mode 1 → (+5 min) Mode 2 → (+5 min) Mode 3
              │     ├── Level 2 (43.9–45.9 °C): Mode 2 → (+5 min) Mode 3
              │     └── Level 3 (>= 46.0 °C): Immediate Mode 3
              └── Escalating Outputs:
                    ├── Mode 1: LINE Notify alert to vehicle owner
                    ├── Mode 2: Follow-up LINE alert + Relay triggers external emergency beacon
                    └── Mode 3: Emergency LINE alert to agencies + GY-NEO6MV2 Google Maps GPS link + beacon
```

### Hardware Prototype & Vehicle Installation

| Annotated Hardware Prototype | Assembled Enclosure | Roof Emergency Beacon |
|---|---|---|
| ![Prototype Annotated](images/prototype_annotated.jpeg) | ![Enclosure Box](images/enclosure_box.jpeg) | ![Emergency Light](images/car_emergency_light.jpeg) |

---

## Experimental Results (Verified in Vehicle Tests)

1. **Notification Reliability & Speed (20 real-vehicle trials):**
   - Achieved **100% alert success rate (20/20 trials)** with an average end-to-end notification latency of **5.64 seconds** (range: 4.26 s – 7.00 s).
2. **GPS Positioning Accuracy (5 trials per environment):**
   - **Urban / City:** **0.45 m** average error
   - **Suburban:** **0.57 m** average error
   - **Indoor:** **3.64 m** average error (signal reflection/attenuation from building structures)
3. **Temperature-Based Escalation Validation (3 trials per level):**
   - Accurately triggered Level 1 (avg 5.67 s → 5.07 min → 10.13 min), Level 2 (avg 6.19 s → 5.09 min), and Level 3 (avg 5.84 s) according to cabin heat thresholds.

| Alert Response Time (20 Trials) | Level 1 LINE Alert | Level 3 LINE Alert + GPS Pin |
|---|---|---|
| ![Response Time Chart](images/alert_response_chart.jpeg) | ![LINE Alert Level 1](images/line_alert_level1.jpeg) | ![LINE Alert Level 3](images/line_alert_level3_gps.jpeg) |

<!-- Visual Placeholder: Insert live vehicle test demo GIF or award certificate photo here -->

---

## Key Takeaways

- Combining two complementary sensors (PIR motion + seat Force Sensor) reduces false negatives compared to relying on motion alone when a child is asleep.
- Real-world testing in a parked vehicle uncovered practical constraints such as indoor GPS multipath error and in-car internet connectivity requirements.

---

## Links

- **Award:** Gold Medal — 13th Lower Northeastern SMTE Academic Conference (2023)
- **Code Archive:** Raw report omitted from public repository to protect legacy Wi-Fi/API credentials.
<!-- Optional: Add sanitized source code or demo video URL here later -->

---

→ [Back to Projects](../../projects.md) · [Back to Competitions](../../competitions.md) · [Back to Main README](../../README.md)
