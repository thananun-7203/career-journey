# IoT Flood Warning System

**Event:** 70th National Student Arts & Crafts Competition — Computer Software Project (Regional Level)  
**Year:** 2023 *(Developed Dec 2021 – Feb 2022, Competed Jan 2023)*  
**Award:** **Gold Medal** (Regional Level)  
**Team Size:** 3 members  
**Tech Stack:** Arduino C/C++ (Arduino IDE), NodeMCU ESP8266, Ultrasonic Sensor (`HC-SR04`), I2C 16×2 LCD Display (`LiquidCrystal_I2C`), LINE Notify API (`TridentTD_LineNotify`)

---

## My Role

- **System Designer & Embedded Software Developer**
- Designed the 2-subsystem IoT architecture (ultrasonic water-level sensing + Wi-Fi LINE Notify alerting) and 3-tier warning threshold logic
- Wrote the Arduino C/C++ firmware for the **NodeMCU ESP8266** to measure distance, compute water level, update the local 16×2 I2C LCD display, and dispatch real-time LINE Notify alerts

---

## Overview

An early-warning IoT prototype designed to monitor rising water levels and notify local communities in real time so residents have lead time to evacuate and protect property before flash floods occur. The prototype uses a welded steel test frame with a transparent acrylic water column, control valve, and a ping-pong ball float measured by an overhead **HC-SR04 ultrasonic sensor**.

---

## System Design & Implementation

### 1. Program Flowchart & Warning Thresholds

| Alert Level | Distance from Sensor | Status Message |
|---|---|---|
| Normal | > 30 cm | Normal water level (`ระดับน้ำปกติ`) |
| **Level 1** | 20 – 30 cm | Watch / Standby (`เตือนภัย ระดับที่ 1 = เฝ้าระวัง`) |
| **Level 2** | 10 – 19 cm | Prepare to Evacuate (`เตือนภัย ระดับที่ 2 = เตรียมอพยพ`) |
| **Level 3** | < 10 cm | Evacuate (`เตือนภัย ระดับที่ 3 = อพยพ`) |

| 3D Frame Model | Assembled Hardware Prototype | Program Flowchart |
|---|---|---|
| ![3D Model](images/model_3d.jpeg) | ![Assembled Prototype](images/prototype_assembled.jpeg) | ![Program Flowchart](images/program_flowchart.png) |

---

## Experimental Verification

Validated across 3 structured test suites (3 repeated trials per level):
1. **Ruler Calibration Test (10 cm, 20 cm, 30 cm):** Sensor readings displayed on the I2C LCD matched standard ruler measurements across all 3 trials per distance (**100% pass**).
2. **Float Water-Level Tracking (30 cm, 20 cm, 10 cm, Out of Range):** Accurately tracked the rising ping-pong ball float inside the acrylic column across all trials (**100% pass**).
3. **End-to-End LINE Notify Dispatch (Normal + Levels 1–3):** Reliably transmitted the corresponding warning messages over Wi-Fi for every threshold across all 3 trials (**100% pass**).

| Ultrasonic Ruler Calibration (10 cm) | Water Column Float Test |
|---|---|
| ![Calibration 10 cm](images/ultrasonic_calibration_10cm.jpeg) | ![Water Level Test](images/water_level_test.jpeg) |

<!-- Visual Placeholder: Insert live LINE alert demo GIF or competition certificate photo here -->

---

## Key Takeaways

- Calibrating ultrasonic sensor measurements against a physical reference scale before integrating Wi-Fi notifications isolated hardware reading accuracy from network logic.
- Using a physical float inside an enclosed column stabilized ultrasonic reflections on water surfaces during bench testing.

---

## Links

- **Award:** Gold Medal — 70th National Student Arts & Crafts Competition, Regional Level (Jan 2023)
- **Code Archive:** Raw report omitted from public repository to protect legacy Wi-Fi/API credentials.
<!-- Optional: Add sanitized source code or demo video URL here later -->

---

→ [Back to Projects](../../projects.md) · [Back to Competitions](../../competitions.md) · [Back to Main README](../../README.md)
