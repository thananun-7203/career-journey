# FPGA Pong Game

**Course:** CPE222 — Digital Systems Design (KMUTT)  
**Year:** 2026  
**Team Size:** 4 members  
**Platform & Tools:** Basys 3 Artix-7 FPGA, Verilog HDL, Xilinx Vivado  
**Demo Video:** [YouTube — CPE222 Pong Game Presentation](https://www.youtube.com/watch?v=Is-U1CZ4i60)

---

## My Role

- **System Testing & Technical Documentation**
- Tested the FPGA Pong system on hardware to identify functional defects and edge-case bugs across gameplay, paddle controls, collision behavior, and scoring
- Compiled and structured the project's technical summary report and documentation
- *(Note: Verilog RTL design and the Vivado synthesis/bitstream pipeline were implemented by teammates)*

---

## Overview

A real-time hardware Pong game running entirely on a **Basys 3 Artix-7 FPGA** using pure digital logic in **Verilog**—without a CPU or operating system. The system drives a **640×480 @ 60 Hz VGA** monitor directly while handling player paddle inputs, ball physics, collision detection, and 7-segment score display in hardware.

<!-- Visual Placeholder: Insert FPGA board + VGA monitor photo or gameplay GIF here -->
<!-- Example: ![FPGA Pong Gameplay](images/fpga_pong_demo.gif) -->

---

## System Architecture (Team Implementation)

```text
Basys 3 On-Board Clock (100 MHz)
  └── Clock Divider (25 MHz Pixel Clock)
        ├── VGA Sync Controller (640×480 @ 60 Hz HSYNC/VSYNC + RGB)
        ├── Debounced Switches / Buttons → Paddle Position Control
        └── Game Logic FSM (Ball Motion, Wall/Paddle Collisions, Scoring)
              └── 7-Segment Display Driver (Real-Time Score Output)
```

### Hardware & Modules Verified
- **VGA Video Output:** Verified stable 640×480 @ 60 Hz frame rendering, paddle visibility, and ball redraw behavior on an external monitor.
- **Game Logic FSM:** Tested wall bounce, paddle collision angles/boundaries, and score-trigger conditions.
- **Physical Controls & Display:** Validated switch/button responsiveness and accurate score updates on the Basys 3 7-segment display and on-board status LEDs.

---

## Key Takeaways

- Testing pure hardware logic on an FPGA requires verifying real-time timing behavior (sync signals, input debouncing, and state transitions) directly on the physical board.
- Translating hardware test observations into clear bug reports and technical documentation helped the team converge on a reliable demo.

---

## Links

- **Demo Video:** [YouTube — CPE222 Pong Game](https://www.youtube.com/watch?v=Is-U1CZ4i60)
- **Source Code:** `[Insert Source Code URL if available]`

---

→ [Back to Projects](../../projects.md) · [Back to Main README](../../README.md)
