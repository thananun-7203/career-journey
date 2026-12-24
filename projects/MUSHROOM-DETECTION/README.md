# Mushroom Detection — Automatic Inspection Prototype

**Course:** CPE101 — Introduction to Computer Engineering (KMUTT)  
**Year:** 2025  
**Tools & Hardware:** SolidWorks (3D CAD Modeling), Raspberry Pi, USB Camera, Ultrasonic Distance Sensor (`A02YYUW`), DHT11, SSD1306 OLED (I2C), YOLOv8, DeepSort, MongoDB Atlas, Flask LINE Bot

---

## My Role

- **Mechanical 3D Modeling, Hardware Integration & Assembly Contributor**
- Collaborated on 3D modeling of components and structural parts in **SolidWorks**
- Contributed to **Component Layout & Enclosure Planning**—positioning the camera, ultrasonic sensor, Raspberry Pi, OLED display, and DHT11 sensor along with enclosure and cable routing paths
- Contributed to **Hardware Integration Planning** and physically assembled the prototype structure with electronics
- *(Note: Initial conceptual design and the Raspberry Pi software stack—YOLOv8, DeepSort, MongoDB logging, and LINE Bot webhook—were handled by teammates)*

---

## Overview

A Year 1 group project designed to build an automatic mushroom inspection prototype that detects mushrooms via a USB camera, estimates real-world cap size using an ultrasonic distance sensor to classify maturity (`mature` 1.5–2.0 cm vs. `immature`), monitors ambient temperature and humidity, displays readings on an on-device OLED screen, and sends status alerts to farmers via a LINE Bot.

---

## Mechanical Modeling & Hardware Integration (My Work)

### 1. SolidWorks 3D Component & Assembly Modeling
Modeled real hardware footprints and assembled the structural enclosure in SolidWorks to maintain clear camera line-of-sight, repeatable sensor mounting distances, and clean internal cable routing.

| Component Models (SolidWorks) | Full Structural Assembly (SolidWorks) |
|---|---|
| ![SolidWorks Components](images/solidworks_components.png) | ![SolidWorks Assembly](images/solidworks_assembly.png) |

### 2. Hardware Integration & Physical Assembly
- Mounted the Raspberry Pi, USB camera, `A02YYUW` ultrasonic sensor, `DHT11` environmental sensor, and `SSD1306` 128×32 OLED display onto the fabricated prototype frame.
- Routed sensor and power wiring cleanly to prevent obstruction of the camera field of view and simplify hardware debugging.

| Detection Module Setup | Running Prototype |
|---|---|
| ![Detection Module](images/detection_module.png) | ![Running Prototype](images/prototype_running.png) |

<!-- Visual Placeholder: Insert live detection demo GIF or additional assembly photos here -->

---

## System Pipeline (Team Architecture)

```text
USB Camera + A02YYUW Ultrasonic Sensor + DHT11
  └── Raspberry Pi
        ├── YOLOv8 Object Detection + DeepSort Tracking
        ├── Pixel-to-mm Size Estimation → Maturity Classification
        ├── SSD1306 I2C OLED (Local Temp/Humidity Display)
        └── MongoDB Atlas Logging → Flask LINE Bot Alerts
```

---

## Key Takeaways

- Modeling exact hardware component dimensions from datasheets in SolidWorks directly impacts how cleanly sensors mount and how easily cables can be wired and debugged during physical assembly.
- Close coordination between mechanical assembly and embedded software teams ensures camera angle and ultrasonic sensing alignment match the vision pipeline's assumptions.

---

## Links

- **CAD Files / Demo Video:** `[Insert CAD Archive or Demo Video URL if available]`

---

→ [Back to Projects](../../projects.md) · [Back to Main README](../../README.md)
