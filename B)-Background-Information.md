## Background Information

---

### Hardware Architecture
The project is deployed on a De1-SOC development board. This board has an **Altera Cyclone V SoC** chip. The De1-SOC is an FPGA. An FPGA (Field-Programmable Gate Array) allows us to create logic elements, registers, and make memory blocks into custom digital circuits. An FPGA running all of its parts simultaneously allows us to run all of the game logic, graphics, and functions at once.

---

#### Board Specifications
* **FPGA Chipset:** Altera Cyclone V SoC (5CSEMA5F31C6) with M10K memory blocks.
* **System Clock:** An on-board **50 MHz** oscillator (`CLOCK_50`) provides the main timing for synchronous digital logic.
* **Video Output:** A VGA port that is capable of outputting **640×480 resolution at 60 Hz**.
* **On Board Buttons:** Four pushbuttons (`KEY[3:0]`) that are **active-low** and ten switches (`SW[9:0]`).

---

#### How This Works In Our Project
* **Player Controls (`KEY[2:0]`):** 
  * **`KEY[2]`** — Move Mario Left
  * **`KEY[0]`** — Move Mario Right
  * **`KEY[1]`** — Jump
* **System Reset (`SW[9]`):** We assigned the global game reset to the tenth switch. Flipping `SW[9]` resets all state machines, timers, and sprite coordinates back to their initial starting values.

---

### What is Super Mario Bros.?
Super Mario Bros. was originally released by Nintendo in **1985** for the Nintendo Entertainment System (NES).
Its first level, **World 1-1**, is one of the most iconic levels in video game history. **World 1-1** features pipes, brick blocks, and enemies like the **Goomba**, which we have included in our project. The goal is to reach the end flag pole without falling into the pits or running into the enemies (jumping on them is allowed).

---

### Software & Development Tools
* **Intel Quartus Prime (v23.1std):** Quartus served as our FPGA development environment. Quartus handled code compilation, RTL synthesis, timing analysis, and programming the compiled bitstream onto the Cyclone V chip via the programmer.
* **Verilog HDL:** The entire game was written in Verilog HDL. Verilog is a Hardware Description Language used to model digital logic circuits. Verilog defines registers and uses combinational and sequential logic along with finite state machines (FSMs) to program all of the games functions.
* **Pin Planner:** Using the Quartus Pin Planner, we mapped our top-level module inputs and outputs to the exact physical FPGA pins connected to the DE1-SoC's clock, pushbuttons, and switches.