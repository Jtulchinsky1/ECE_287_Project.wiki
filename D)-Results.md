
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

* **Memory:** All of the memory goes into the top-level module and the other frame buffer files.
* **Logic (ALMs):** Only 5% are used, which allows for all of the checks we use like `scenes`, `dynamic_floor`, and `head_bonk`, along with the sprite modules.
* **Registers:** 293 flip-flops are used to store the coordinates of both the player and enemy, the current states they are in, the ID of the current scene, the flagpole checks, and the debouncers for the switches.
* **DSP blocks:** None are used.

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
* **Display Orientation & Color Artifacts:** We had initial issues with the screen displaying in both the correct color and the correct orientation. We figured out that this was caused by how the `(vx, vy)` coordinate system was addressed—trying to generate both in X-coordinate-first and Y-coordinate-first order caused the screen to appear rotated 90 degrees (drawing the ground vertically on the right side) while skipping every other line. We encountered the same issue again when merging our files. [display problem](https://github.com/user-attachments/assets/9554a9fc-1bbd-4ff2-b234-279367652c5c)
* **Gravity & Jump Conflict:** We had issues implementing gravity because it conflicted with the upward jump velocity and cut Mario's jump height in half, leaving him unable to jump over or onto obstacles. We temporarily adjusted/removed this conflict to allow for proper collision testing.
* **Block Phasing & `dynamic_floor`:** When adding collision, Mario initially phased through blocks from both sides because the floor was defined as a static object, which kept Mario stuck in the `FALL` state without proper platform support. Changing this to `dynamic_floor` allowed Mario to stand on top of blocks and prevented him from passing through them from underneath.
* **Ceiling Clipping & `head_bonk`:** A side effect of adding `dynamic_floor` was that Mario would continue rising through his natural jump arc even after hitting his head on the bottom of a block. To fix this, we added `head_bonk`, which instantly transitions Mario into the `FALL` state whenever his head touches the underside of a box.
* **Goomba Scaling, Spawns & Collisions:** When adding the Goombas, we had to scale them down to `12×12` while overhauling their movement, spawn patterns, and collision detection. We solved this by replacing their fixed patrol loop with a dynamic system using a `wall_hit` signal to reverse patrol direction upon hitting an obstacle. Spawn locations were also updated to be scene-specific—giving them new spawn coordinates and patrol lengths based on where they appear—and disabled in several scenes.

## What We Can Improve
* **Different Enemy Types:** Adding additional enemies such as Koopas and Hammer Bros.
* **Powerups:** Implementing interactive item blocks with Super Mushrooms, Fire Flowers, and Ice Flowers.
* **More Levels:** Expanding beyond World 1-1 to build the rest of World 1.
* **UI Improvements:** Adding a dedicated start screen, score, and a clock.