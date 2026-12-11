# D) Results

## Summary
Our final version contains World 1-1 and features full collision detection, the ability to move and jump, and enemies that follow dynamic movement patterns.

## Resource Usage
These are the compile results for our final version in Quartus Prime Lite 23.1std.1, on the Cyclone V `5CSEMA5F31C6`:

<img width="527" height="517" alt="image" src="https://github.com/user-attachments/assets/c1b18e2d-37e3-4b25-8f82-707e98b45b9d" />

| Resource | Used | Percent of the chip |
| :--- | :--- | :--- |
| Logic (ALMs) | 1,574 / 32,070 | 5% |
| Registers | 293 | – |
| Block memory bits | 2,359,296 / 4,065,280 | 58% |
| DSP blocks | 0 / 87 | 0% |

* **Memory:** All of the block memory goes to the starter code's frame buffers (`the_vga_draw_frame`, `vga_memory0`, and `vga_memory1` in `vga_frame_driver.v`): three memories of 32,768 × 24 bits ($3 \times 32,768 \times 24 = 2,359,296$ bits, an exact match). The game itself doesn't use any block RAM—all eight World 1-1 scenes (`scenes.v`) and both 16×16 sprite lookup tables (`mario_sprite_rom.v` and `goomba_sprite_rom.v`) are built purely from combinational logic.
* **Logic (ALMs):** Only 5% of the chip's ALMs are used. Most of this combinational logic goes toward the `(vx, vy)` coordinate range checks across `scene1` through `scene8` in `scenes.v`, the `is_solid`, `dynamic_floor`, and `head_bonk` collision checks in `vga_driver_to_frame_buf.v`, and the sprite ROM color multiplexers.
* **Registers:** Only 293 flip-flops are needed to hold the entire game state across frames—storing Mario's and the Goomba's `(x, y)` coordinates, velocity, and FSM states (`movement_fsm.v` and `enemy_movement_fsm.v`), the current `scene_idx`, the flagpole win state, the 160×120 `(vx, vy)` write counters, and the switch debouncers (`debounce.v`).
* **DSP blocks:** Zero DSP blocks are required because the frame buffer address multiplications (`vx * 120 + vy`) use constant multiplication (`× 120 = (vx << 7) - (vx << 3)`), which Quartus synthesizes cleanly using shifts and adders in regular ALMs rather than dedicated DSP multipliers[cite: 1].

## Demos of Every Feature
* [Reset Switch](https://drive.google.com/file/d/1JGkEmpiskAq4aZSJ5Mg-c6FDbvBVYYim/view?usp=sharing)
* [Collision Test](https://drive.google.com/file/d/1JGkEmpiskAq4aZSJ5Mg-c6FDbvBVYYim/view?usp=sharing)
* [Falling in a Pit](https://drive.google.com/file/d/1q7hdea3NobMbNgLyuZgmTCDTU1mPAAWd/view?usp=sharing)
* [Falling in a Pit Pt. 2](https://drive.google.com/file/d/1g0Rp6TDQYbc0c9w8reYZ356IsQJTvtTZ/view?usp=sharing)
* [Flagpole Win](https://drive.google.com/file/d/1gtjGLWzPqA9-xxU7Ru0xpsungORvT6lW/view?usp=sharing)
* [Screen Change](https://drive.google.com/file/d/1wQ-SIVEobLD6aZmut4SZWoAhQysY4Q20/view?usp=sharing)
* [Death to Goomba](https://drive.google.com/file/d/1GfEwMwkWPzxxt_uxSOJkklcyQ282A4C2/view?usp=sharing)
* [Stomping Goomba](https://drive.google.com/file/d/1tzwV4-HJ8TplywttRJ5X5ZFBiuUTe64a/view?usp=sharing)
* [Push Button Movement](https://drive.google.com/file/d/1bpmr5nplrQIX4JR1wUDxJ3FFW0gApTxs/view?usp=sharing)

## Problems We Ran Into
* **Display Orientation & Color Artifacts:** We had initial issues with the screen displaying in both the correct color and the correct orientation. We figured out that this was caused by how the `(vx, vy)` coordinate system was addressed—trying to generate both in X-coordinate-first and Y-coordinate-first order caused the screen to appear rotated 90 degrees (drawing the ground vertically on the right side) while skipping every other line. We encountered the same issue again when merging our files.
* **Gravity & Jump Conflict:** We had issues implementing gravity because it conflicted with the upward jump velocity and cut Mario's jump height in half, leaving him unable to jump over or onto obstacles. We temporarily adjusted/removed this conflict to allow for proper collision testing.
* **Block Phasing & `dynamic_floor`:** When adding collision, Mario initially phased through blocks from both sides because the floor was defined as a static object, which kept Mario stuck in the `FALL` state without proper platform support. Changing this to `dynamic_floor` allowed Mario to stand on top of blocks and prevented him from passing through them from underneath.
* **Ceiling Clipping & `head_bonk`:** A side effect of adding `dynamic_floor` was that Mario would continue rising through his natural jump arc even after hitting his head on the bottom of a block. To fix this, we added `head_bonk`, which instantly transitions Mario into the `FALL` state whenever his head touches the underside of a box.
* **Goomba Scaling, Spawns & Collisions:** When adding the Goombas, we had to scale them down to `12×12` while overhauling their movement, spawn patterns, and collision detection. We solved this by replacing their fixed patrol loop with a dynamic system using a `wall_hit` signal to reverse patrol direction upon hitting an obstacle. Spawn locations were also updated to be scene-specific—giving them new spawn coordinates and patrol lengths based on where they appear—and disabled in several scenes.

## What We Can Improve
* **Different Enemy Types:** Adding additional enemies such as Koopas and Hammer Bros.
* **Powerups:** Implementing interactive item blocks with Super Mushrooms, Fire Flowers, and Ice Flowers.
* **More Levels:** Expanding beyond World 1-1 to build the rest of World 1.