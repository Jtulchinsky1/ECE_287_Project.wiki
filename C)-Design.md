## System Design & Architecture Details

### Module Overview
The project is structured into modular Verilog files separating display timing, memory buffering, physics FSMs, level geometry, and sprite data:

| Module / File | Responsibility |
| :--- | :--- |
| **`vga_driver_to_frame_buf.v`** | **Top-level module.** Instantiates all submodules, computes collision physics, manages scene progression, layers sprites over the background, and writes pixel data into frame memory. |
| **`vga_frame_driver.v`** | Manages double-buffered frame memory (`vga_memory0` and `vga_memory1`) and synchronizes buffer swaps with VGA frame boundaries[cite: 4]. |
| **`vga_driver.v`** | Divides the `50 MHz` board clock down to `25 MHz` and generates standard `640×480 @ 60 Hz` VGA sync pulses (`hsync`, `vsync`) and pixel coordinates[cite: 2]. |
| **`vga_frame.v`** | Quartus IP megafunction (`altsyncram`) defining the on-chip 24-bit color RAM blocks for the frame buffers[cite: 3]. |
| **`movement_fsm.v`** | A 10-state finite state machine controlling Mario's horizontal movement, jumping, gravity, and collision responses. |
| **`enemy_movement_fsm.v`** | A 3-state finite state machine governing Goomba patrol boundaries, direction reversals, and stride animation. |
| **`scenes.v`** | Defines 8 distinct level segments mapped by virtual coordinates `(vx, vy)` and `scene_idx` to render World 1-1 terrain and obstacles. |
| **`mario_sprite_rom.v` & `goomba_sprite_rom.v`** | Combinational lookup tables (ROMs) storing 16×16 sprite pixel maps encoded with 4-bit color indices. |
| **`debounce.v`** | Uses an FSM to filter out mechanical switch bounce from physical hardware inputs[cite: 1]. |

---

### VGA Graphics & Double-Buffering Pipeline
Because the Cyclone V's on-chip M10K memory cannot store a full `640×480` 24-bit frame buffer, the rendering pipeline operates at a **4× downscaled virtual resolution of `160×120`**—meaning each virtual game pixel maps to a **4×4 block** of physical screen pixels[cite: 4].

* **Clock Division & Timing:** `vga_driver.v` divides the DE1-SoC's `50 MHz` system clock into a `25 MHz` pixel clock to drive the `640×480` display at `60 Hz`[cite: 2].
* **Tearing-Free Double Buffering:** `vga_frame_driver.v` alternates between two independent RAM blocks (`vga_memory0` and `vga_memory1`)[cite: 4]. Every time `frame_done` asserts at the end of a frame, the buffers swap roles: while the VGA controller reads from the active display buffer, the game logic writes the next frame into the off-screen buffer, eliminating screen tearing[cite: 4].
* **Blanking-Interval Memory Writes:** The top-level module (`vga_driver_to_frame_buf.v`) uses a 3-state write controller (`WR_SETUP`, `WR_PULSE`, `WR_HOLD`) that asserts `write_pixel` exclusively during the vertical blanking interval (`active_pixels == 0`). This prevents memory write collisions while pixels are being actively scanned out to the monitor.
* **Hardware Reset (`SW[9]`):** Flipping `SW[9]` high resets the game state and `background.v` coordinates back to the initial World 1-1 spawn point.

> **[Insert System Block Diagram / VGA Pipeline Diagram Here]**
> *(Recommended visual: A high-level block diagram showing `CLOCK_50`, `KEY[2:0]`, and `SW[9]` feeding into `vga_driver_to_frame_buf.v`, branching to the FSMs, `scenes.v`, and Sprite ROMs, and outputting through the double-buffered `vga_frame_driver` to the VGA port.)*

---

### Finite State Machines & Game Physics
All gameplay logic and physics updates are synchronized to `frame_tick`—a single-cycle pulse triggered on the rising edge of `frame_done`. Decoupling physics from the `50 MHz` system clock ensures consistent, predictable movement tied strictly to the `60 Hz` frame rate.

#### Mario Movement & Gravity (`movement_fsm.v`)
Mario's movement is governed by a **10-state FSM** driven by the active-low pushbuttons (`KEY[2]` for Left, `KEY[0]` for Right, and `KEY[1]` for Jump):
* **States:** `START`, `IDLE`, `RIGHT`, `LEFT`, `JUMP`, `JUMP_L`, `JUMP_R`, `FALL`, `FALL_L`, and `FALL_R`.
* **Jump & Gravity Mechanics:** Pressing `KEY[1]` initializes an upward velocity of `8` virtual pixels per frame, subtracting velocity from Mario's `y` coordinate each tick. A gravity toggle flag decrements upward velocity every two frames, producing a smooth, arc-like jump curve. Releasing `KEY[1]` early or striking an overhead block (`head_bonk`) immediately cancels upward momentum and transitions Mario into a `FALL` state.

#### Enemy AI (`enemy_movement_fsm.v`)
* Goombas operate on a **3-state patrol FSM**, walking horizontally at ground level between two predefined `x` boundaries and reversing direction upon reaching either edge.
* A `walk_flip` signal toggles periodically during movement to animate the Goomba's walking stride.

#### Flagpole & Win Sequence
* Touching the end-of-level flagpole locks out player input, aligns Mario to the pole (sliding him up to the top if needed before sliding down), displays a **"YOU WIN!"** banner on screen, and resets the game back to Scene 1.

> **[Insert Movement FSM State Diagram Here]**
> *(Recommended visual: A state transition diagram illustrating the 10 states in `movement_fsm.v` and the inputs/flags—`KEY[2:0]`, `head_bonk`, and ground contact—that trigger transitions.)*

---

### Level Generation & Collision System
* **Multi-Scene World Progression (`scenes.v`):** World 1-1 is divided into **8 sequential scenes** indexed by `scene_idx` (note: corrected from "Mario 64's 1-1" to *Super Mario Bros.* World 1-1). Based on the current virtual coordinates `(vx, vy)` and `scene_idx`, `scenes.v` procedurally draws the sky, hills, ground, brick blocks, warp pipes, and bottomless pits. Whenever Mario crosses the right screen edge (`vx >= 159`), his horizontal coordinate wraps to `vx = 0` and `scene_idx` increments to load the next segment.
* **Bounding-Box & Surface Detection:**
  * **`is_solid`:** Evaluates Mario's `16×16` bounding box against surrounding level geometry to prevent horizontal clipping into pipes and blocks.
  * **Dynamic Floor Tracking:** `found_surface_vy` scans directly beneath Mario's feet to update `dynamic_floor` in real time, allowing him to land cleanly on elevated pipes and platforms or fall into pits when no floor is detected.
  * **Overhead Detection (`head_bonk`):** Checks the top edge of Mario's hitbox during jumps to detect collisions against the underside of blocks.

---

### Sprite Rendering & Layer Priority
* **Sprite Scaling & Storage:** Both `mario_sprite_rom.v` and `goomba_sprite_rom.v` store `16×16` pixel bitmaps using 4-bit color encodings. During rendering, the Goomba sprite is dynamically downscaled to **`12×12`** via coordinate scaling logic to match its proportional in-game size.
* **Horizontal Sprite Mirroring:** Rather than storing separate left- and right-facing sprite sheets in ROM, horizontal flipping is handled combinationally by inverting the column index (`4'd15 - col`) whenever `mario_dir` or `walk_flip` is active.
* **Compositing Priority:** Pixel colors are resolved in strict front-to-back layer order so foreground entities always render cleanly over terrain:
  1. **Mario** (Highest Priority)
  2. **Goomba**
  3. **Level Background & Terrain** (Lowest Priority)

> **[Insert Gameplay Screenshot / Hardware Setup Photo Here]**
> *(Recommended visual: A photo of the DE1-SoC board connected to the VGA monitor displaying Mario, a Goomba, and warp pipes in World 1-1.)*