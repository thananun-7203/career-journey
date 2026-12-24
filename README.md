# Thananan Krungtui

**Computer Engineering Undergraduate | King Mongkut's University of Technology Thonburi (KMUTT)**  
**Interests:** Software Engineering, Full-Stack & Database Systems, Networking, Embedded Systems & IoT  
**Available for Internship:** June – July 2027 (2 Months)

<!-- Optional Header Banner or Profile Photo: place image inside assets/ and uncomment below -->
<!-- ![Portfolio Banner](assets/banner.png) -->

---

## About Me

I am a Computer Engineering undergraduate at KMUTT with hands-on experience spanning full-stack web and database engineering (TypeScript, React, Express, PostgreSQL, Docker, CI/CD) as well as embedded/hardware prototyping (ESP8266, Arduino, SolidWorks, and workshop fabrication). I focus on building reliable, well-tested systems—from concurrency-safe PostgreSQL transactions, schema migrations, and reporting queries to award-winning IoT safety prototypes. I am seeking an internship in Software Engineering, Full-Stack Development, Database Systems, Networking, or Embedded Systems & IoT where I can contribute to production engineering workflows and continue growing as a multidisciplinary engineer.

---

## Education

- **King Mongkut's University of Technology Thonburi (KMUTT)**
  - **Degree:** Bachelor of Engineering (B.Eng.) in Computer Engineering, Faculty of Engineering
  - **Expected Graduation:** 2028
  - **GPAX:** 3.20

---

## Technical Skills & Tools

| Category | Skills & Tools |
|---|---|
| **Programming Languages** | TypeScript, Python, C / C++ (Arduino), SQL (PostgreSQL, MySQL) |
| **Web & Backend** | React 19, Vite, Node.js, Express 5, REST API Design |
| **Databases** | PostgreSQL (Cloud SQL, Relational Modeling & 3NF, SQL Migrations, ACID Transactions, `FOR UPDATE` Row Locks, Advisory Locks, Partial Unique Indexes, Aggregation & Reporting Queries, Data-Integrity Testing), MySQL, pgAdmin |
| **Testing, QA, DevOps & Systems** | Vitest, Supertest, React Testing Library, Playwright (E2E), TDD, Peer Code Review, Docker / Docker Compose, Git / GitHub, GitHub Actions CI/CD, Google Cloud Run, Ubuntu, Kali Linux |
| **Embedded Systems & IoT** | NodeMCU ESP8266, Arduino Nano, Arduino IDE, Sensors (Ultrasonic HC-SR04, PIR, Force Sensor/FSR, DHT22), GPS (`GY-NEO6MV2` / `TinyGPSPlus`), I2C LCD, Relay Control, LINE Notify API |
| **Mechanical, CAD & Fabrication** | SolidWorks (3D Component & Structural Modeling, Enclosure Layout), Lathe Machining, Metal Grinding, Electrical Soldering, Prototype Assembly |
| **AI Developer Tools** | Claude Code, Codex, Gemini |
| **Languages** | Thai (Native), English (Intermediate / Working Proficiency) |

---

## Engineering Experience & Awards

### 4th Place — Small Combat Robot Tournament (`PRE103` & `PRE141`, 2025)
- **Role:** Mechanical Fabrication (Lathe Machining & Grinding), Electrical Soldering & Assembly (8-member team)
- **Summary:** Machined aluminum balloon poles and wheel hub/flange components on a lathe to engineering drawings, finished metal parts, soldered power/control electronics harnesses, and assembled an ESP32 + PS5 Bluetooth 3-wheel omnidirectional combat robot.
- **Tech Stack:** Lathe Machining, Grinding, Soldering, SolidWorks Drawings, ESP32-WROVER-B, PS5 Bluetooth, 3× Omni Wheels
- **Details:** [Read Full Case Study](projects/COMBAT-ROBOT/README.md)

<!-- Image / GIF Placeholder: Replace with action photo or match GIF in assets/ or projects/COMBAT-ROBOT/images/ -->
<img src="projects/COMBAT-ROBOT/images/final_robot.jpeg" width="420" alt="Completed Small Combat Robot">

---

### Gold Medal — 13th Lower Northeastern SMTE Academic Conference (2023)
*Project: Child Left in Car Warning System (Physics / Invention)*
- **Role:** System Designer, Embedded Developer, Hardware Assembler & Tester (3-member team)
- **Summary:** Designed, programmed, assembled, and vehicle-tested an automatic engine-off child safety system combining PIR motion and seat force sensing with 3-tier DHT22 heat escalation, emergency beacon activation, and Google Maps GPS alerts via LINE Notify. Achieved **100% alert accuracy (20/20 trials)** in **5.64 s average** with **0.45 m** urban GPS accuracy.
- **Tech Stack:** Arduino C/C++, NodeMCU ESP8266 V.2, Arduino Nano, PIR, Force Sensor, DHT22, GY-NEO6MV2 GPS, Relay, LINE Notify API
- **Details:** [Read Full Case Study](projects/CHILD-IN-CAR-ALERT/README.md)

<!-- Image / GIF Placeholder: Add vehicle test GIF or certificate photo here if desired -->
<img src="projects/CHILD-IN-CAR-ALERT/images/prototype_annotated.jpeg" width="480" alt="Child Left in Car Warning System Prototype">

---

### Gold Medal — 70th National Student Arts & Crafts Competition, Regional Level (2023)
*Project: IoT Flood Warning System (Computer Software Project)*
- **Role:** System Designer & Embedded Software Developer (3-member team)
- **Summary:** Architected and programmed an ESP8266-based ultrasonic water-level monitor with local 16×2 I2C LCD output and 3-level LINE Notify flood alerts, achieving **100% pass** across ruler calibration, float tracking, and alert dispatch tests.
- **Tech Stack:** Arduino C/C++, NodeMCU ESP8266, HC-SR04 Ultrasonic Sensor, I2C LCD 16×2, LINE Notify API
- **Details:** [Read Full Case Study](projects/FLOOD-WARNING-SYSTEM/README.md)

<!-- Image / GIF Placeholder: Add live LINE alert demo GIF here if desired -->
<img src="projects/FLOOD-WARNING-SYSTEM/images/prototype_assembled.jpeg" width="380" alt="IoT Flood Warning System Prototype">

→ View complete competition & activity log in [competitions.md](competitions.md)

---

## Selected Projects & Activities

### 1. TTworkshop — University Workshop Registration & Attendance System (2026)
- **Problem Solved:** Eliminated manual workshop sign-ups, seat overbooking under concurrent registrations, and overlapping participant schedules across university events.
- **Responsibilities:** Served as **Full-Stack Developer & Release / Peer Reviewer** (124+ commits in a 2-person team). Built features `F-02`–`F-09` including PostgreSQL schema migration (`005`), `FOR UPDATE` row-locked atomic seat/capacity updates, advisory-lock schedule conflict enforcement (`BR-05b`), bounded query filtering, and PostgreSQL attendance aggregation reports on Cloud SQL using Spec-Driven Development and TDD (**246/246 Vitest** + **41/41 Python** tests), reviewed PRs, and managed releases to `main`.
- **Tech Stack:** TypeScript, React 19, Vite, Node.js, Express 5, PostgreSQL, Vitest, Playwright, Docker, GitHub Actions, Google Cloud Run
- **Links:** [Source Code](https://github.com/cottonlnwza/TTworkshop) · [Project Deep-Dive](projects/TTWORKSHOP/README.md) · [Demo Video (YouTube)](https://www.youtube.com/watch?v=zLtdcPE5MYk)

<!-- Image / GIF Placeholder: Replace with short demo GIF in projects/TTWORKSHOP/images/ if desired -->
<img src="projects/TTWORKSHOP/images/participant_discovery.png" width="320" alt="TTworkshop Participant Discovery UI"> <img src="projects/TTWORKSHOP/images/attendance_summary.png" width="320" alt="TTworkshop Organizer Attendance Summary UI">

---

### 2. Online Movie Store — Database System Project (2026)
- **Problem Solved:** Enabled digital movie purchasing, automated bank slip verification (with graceful `Pending` fallback during API outages), library/playlist management, and business analytics backed by a 3NF relational database.
- **Responsibilities:** Executed end-to-end **Database QA, System Testing & Bug Reporting** across User and Admin portals—validating uniqueness constraints, duplicate payment-slip prevention, checkout/review workflows, and dashboard report accuracy to report functional and data-integrity defects.
- **Tech Stack:** PostgreSQL (3NF, 17 tables, B-Tree Unique Indexes, `COUNT ... FILTER`), `bcrypt`, EasySlip API
- **Links:** [Project Deep-Dive](projects/ONLINE-MOVIE-STORE/README.md) · Source Code: Private / Not Publicly Hosted

<!-- Image / GIF Placeholder: Replace or add additional UI/test screenshots in projects/ONLINE-MOVIE-STORE/images/ -->
<img src="projects/ONLINE-MOVIE-STORE/images/er_diagram.png" width="520" alt="Online Movie Store ER Diagram">

---

### 3. FPGA Pong Game (2026)
- **Problem Solved:** Implemented a real-time interactive Pong game purely in digital hardware logic on an FPGA without a CPU or operating system.
- **Responsibilities:** Performed **System Testing & Technical Documentation** on physical Basys 3 hardware—verifying VGA display output (640×480 @ 60 Hz), switch/button paddle controls, collision/scoring behavior, identifying defects, and compiling the final technical report.
- **Tech Stack:** Basys 3 Artix-7 FPGA, Verilog HDL, Xilinx Vivado, VGA, 7-Segment Display
- **Links:** [Project Deep-Dive](projects/FPGA-PONG/README.md) · [Demo Video (YouTube)](https://www.youtube.com/watch?v=Is-U1CZ4i60)

<!-- Image / GIF Placeholder: Replace with gameplay GIF in projects/FPGA-PONG/images/ if recorded later -->
<img src="projects/FPGA-PONG/images/screen_gameplay.jpeg" width="480" alt="FPGA Pong Game VGA Output">

---

### 4. Automatic Mushroom Inspection Prototype (2025)
- **Problem Solved:** Supported automated mushroom maturity inspection and environmental monitoring by housing a Raspberry Pi vision and sensor array in a repeatable mechanical structure.
- **Responsibilities:** Collaborated on **SolidWorks 3D component and structural modeling**, **component layout & enclosure planning** (camera, ultrasonic sensor, Raspberry Pi, OLED, DHT11, and cable routing), **hardware integration planning**, and **physical prototype assembly**.
- **Tech Stack:** SolidWorks (3D CAD), Raspberry Pi, USB Camera, Ultrasonic (`A02YYUW`), DHT11, SSD1306 OLED, YOLOv8 + DeepSort (Team)
- **Links:** [Project Deep-Dive](projects/MUSHROOM-DETECTION/README.md)

<!-- Image / GIF Placeholder: Add live prototype GIF in projects/MUSHROOM-DETECTION/images/ if available -->
<img src="projects/MUSHROOM-DETECTION/images/solidworks_assembly.png" width="480" alt="Mushroom Detection SolidWorks Assembly">

---

### Activities & Leadership
- **Joint Program on Physical World — SUTD × KMUTT (2025, 2026):** Collaborated in academic and cultural exchange activities with SUTD students from Singapore.
- **Engineering Student Union (SMO RC) & Computer Engineering Student Organization — KMUTT:** Served as Residential College Program Representative in the Computer Engineering Student Organization and organized student and faculty events with SMO RC, strengthening leadership, coordination, and teamwork.
- **University Woodball Athlete — 51st Thailand University Games (Inthanin Games 2026):** Represented KMUTT as a varsity Woodball athlete at the national university competition.

→ Browse all 7 projects with full documentation in [projects.md](projects.md)

---

## Contact

- **Email:** [thananan.krungtuy282548@gmail.com](mailto:thananan.krungtuy282548@gmail.com)
- **Location:** Sisaket, Thailand
- **GitHub:** [github.com/thananun-7203](https://github.com/thananun-7203)
<!-- Optional: Add LinkedIn profile URL once created, e.g.: - **LinkedIn:** [linkedin.com/in/your-handle](https://www.linkedin.com/in/your-handle) -->
