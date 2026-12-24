# Small Combat Robot — Group B1

**Course:** Workshop (`PRE103` & `PRE141`), KMUTT Ratchaburi Learning Park  
**Period:** September – November 2025 (Semester 1 / 2568)  
**Team Size:** 8 members  
**Result:** **4th Place** (Class Combat Robot Competition, Nov 27, 2025)  
**Tools & Hardware:** Lathe Machining, Grinding, Electrical Soldering, SolidWorks Drawings, Aluminum 5 mm / Steel 3 mm, 3× 80 mm Omni Wheels, ESP32-WROVER-B, PS5 DualSense Controller (Bluetooth), ZGX38RH Motors, ZK-BM1 Motor Drivers, Servo Motor

---

## My Role

- **Mechanical Fabrication (Lathe Machining & Metal Finishing), Electrical Soldering & Assembly**
- Operated a lathe to machine precision aluminum components from engineering drawings—including dual balloon poles and wheel hub/flange parts
- Performed grinding and surface finishing on fabricated metal parts
- Soldered electrical connections and wiring harnesses for the robot's power and control electronics
- Collaborated on full mechanical/electrical assembly and competed in the final tournament (**4th Place**)

---

## Overview

Group B1 designed, fabricated, and built a compact combat robot from scratch in the KMUTT engineering workshop. The robot uses a **triangular 5 mm aluminum baseplate** (350 mm span) for structural stability and impact force distribution, surrounded by a **3 mm welded steel circular bumper**, equipped with **3× 80 mm omnidirectional wheels**, a **servo-actuated steel combat arm** (max reach ≤ 560 mm), and dual aluminum balloon poles (final heights 310 mm and 205 mm from ground).

Control is handled by an **ESP32-WROVER-B** paired via Bluetooth to a **PS5 controller**, featuring 3-wheel omni kinematics (strafe, forward/reverse, rotation, deadzone filtering, and an `L1` slow-speed mode) along with limit switch and emergency-stop safety hardware.

---

## Fabrication & Engineering Process

### 1. CAD Design & Engineering Drawings
The robot structure was planned in SolidWorks with detailed manufacturing drawings for the triangular base, motor mounting brackets, wheel/motor flanges, forearm, and balloon poles.

| 3D CAD Assembly | Baseplate Drawing | Wheel/Motor Flange Drawing |
|---|---|---|
| ![CAD Assembly](images/cad_assembly.png) | ![Base Drawing](images/drawing_base.png) | ![Flange Drawing](images/drawing_flange_motor.jpeg) |

### 2. Lathe Machining, Metal Finishing & Electrical Soldering (My Contributions)
- **Weeks 1–4 & 6 (Lathe Machining):** Machined aluminum rods to exact drawing tolerances for the dual balloon poles (with threaded mounting bores) and wheel hub/flange components.
- **Week 5 (Electrical Soldering):** Soldered electrical interconnections for the ESP32 controller, ZK-BM1 motor drivers, DC-DC buck converters, and power distribution board.
- **Week 7 (Grinding & Finishing):** Ground welds and deburred fabricated metal components for safe handling and clean mechanical fit.
- **Week 8–9 (Assembly & Competition):** Integrated the mechanical chassis, electronics acrylic mount, omni drive train, and bumper cover for competition day.

| Machined Balloon Poles | Chassis & Omni Drive Assembly | Electronics Wiring Board |
|---|---|---|
| ![Balloon Poles](images/balloon_poles.jpeg) | ![Chassis Assembly](images/chassis_assembly.png) | ![Electronics Board](images/electronics_board.jpeg) |

---

## Result

![Completed Combat Robot](images/final_robot.jpeg)

<!-- Visual Placeholder: Insert competition match video link or combat GIF here -->
<!-- Example: ![Competition Highlight](images/match_highlight.gif) -->

- **Competition Outcome:** Achieved **4th Place** in the PRE103/PRE141 Small Combat Robot Tournament (27 November 2025).
- Successfully integrated machined metal parts, welded bumper protection, and wireless PS5-controlled omnidirectional drive within competition dimensional rules.

---

## Challenges & Lessons Learned

- **Drawing-to-Shop Alignment:** Early parts required rework when drawing tolerances were ambiguous; the team resolved this by reviewing drawings closely with the CAD drafter before cutting or machining.
- **Electronics Mounting:** The first laser-cut acrylic board lacked sufficient footprint for all modules and required a second fabrication pass—highlighting the need to verify real hardware footprints before cutting mounting plates.
- **Hands-On Precision:** Gained practical workshop discipline in lathe machining tolerances, safe metal grinding, reliable electrical soldering, and cross-team coordination under tight weekly deadlines.

---

## Links

- **Source Code (`.ino`):** Original firmware file not archived *(ESP32 + `ps5Controller.h` 3-wheel omni control documented in project report)*
- **Demo Video:** `[Insert Competition Video URL if available]`

---

→ [Back to Projects](../../projects.md) · [Back to Competitions](../../competitions.md) · [Back to Main README](../../README.md)
