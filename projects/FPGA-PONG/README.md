# FPGA Pong Game

**Course:** CPE222 — Digital Systems Design (KMUTT)  
**Year:** 2026  
**Team Size:** 4 members  
**Platform & Tools:** Basys 3 Artix-7 FPGA, Verilog HDL, Xilinx Vivado  
**Demo Video:** [YouTube — CPE222 Pong Game Presentation](https://www.youtube.com/watch?v=Is-U1CZ4i60)

---

## My Role

- **System Testing & Technical Documentation**
- Tested the FPGA Pong system on physical Basys 3 hardware to identify functional defects and edge-case bugs across VGA display rendering, button controls, ball/paddle collisions, and score updates
- Documented hardware test procedures, experimental results, and future usability recommendations in the final technical project report
- *(Note: Verilog RTL design and the Vivado synthesis/bitstream pipeline were implemented by teammates)*

---

## Overview

A real-time hardware Pong game running entirely on a **Basys 3 Artix-7 FPGA** using pure digital logic in **Verilog**—without a CPU or operating system. The hardware outputs **640×480 @ 60 Hz VGA** video directly to an external monitor while managing game state transitions, graphics/text generation, paddle controls, and real-time scoring.

---

## System Architecture & FSM (Team Implementation)

```text
Basys 3 On-Board Clock (100 MHz)
  └── VGA Controller (640×480 @ 60 Hz HSYNC/VSYNC + x/y pixel coordinates)
        ├── Text Generator + ASCII ROM (Start / Score / Game Over HUD)
        ├── Graphics Generator (Ball, Paddles, Playfield)
        ├── 4-State FSM (START → GAME RUNNING → NEW GAME / GAME OVER) + 2 s Timer
        └── Score Counter → Multiplexer → RGB Output (VGA Connector) & 7-Segment Display
```

| Pong Hardware Circuit Block Diagram | 4-State Game FSM | User Flow Diagram |
|---|---|---|
| ![Pong Circuit Architecture](images/pong_circuit_architecture.jpeg) | ![FSM States](images/fsm_states.png) | ![User Flow](images/user_flow_diagram.jpeg) |

---

## Hardware Testing & Visual Verification (My Work)

### Test Cases Verified on Basys 3 + VGA Monitor
1. **VGA Signal & Screen States:** Verified clean rendering of the Start Screen, active Gameplay HUD (`SCORE` / `BALL`), and Game Over transition on an external Dell VGA monitor.
2. **Control Inputs:** Tested center start button and directional on-board push buttons for paddle movement responsiveness and boundary behavior.
3. **Scoring & Reset Logic:** Verified score increment, goal detection, ball count decrement, 7-segment display synchronization, and automatic reset after Game Over.

| Start Screen (VGA) | Active Gameplay (VGA) | Game Over Screen (VGA) |
|---|---|---|
| ![Start Screen](images/screen_start.jpeg) | ![Gameplay Screen](images/screen_gameplay.jpeg) | ![Game Over Screen](images/screen_gameover.jpeg) |

![Hardware Bench Test Setup](images/hardware_test_setup.jpeg)

<!-- Visual Placeholder: Add gameplay GIF if recorded later -->

---

## Key Takeaways & Recommendations Documented

- Testing pure hardware logic on an FPGA requires validating real-time display sync, switch debouncing, and FSM transitions directly on the physical board.
- **Usability improvements identified during testing:** Adding external keyboard input (PS/2 / USB HID) for ergonomic control instead of small on-board buttons, displaying control key guides on the Start Screen, and expanding gameplay variations.

---

## Links

- **Demo Video:** [YouTube — CPE222 Pong Game](https://www.youtube.com/watch?v=Is-U1CZ4i60)
- **Source Code:** `[Insert Source Code URL if available]`

---

→ [Back to Projects](../../projects.md) · [Back to Main README](../../README.md)
