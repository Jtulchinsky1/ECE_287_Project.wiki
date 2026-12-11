# D) Results

## Summary
Our final version contains World 1-1 and features full collision detection, the ability to move and jump, and enemies that follow differing movement patterns. It uses push buttons 0-2 and has a reset switch on sw9. Below we have demo videos, breakdown of resource usage, what problems we had in development and ideas for improvement.

## Resource Usage
<img width="527" height="517" alt="image" src="https://github.com/user-attachments/assets/c1b18e2d-37e3-4b25-8f82-707e98b45b9d" />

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
* **Goomba Scaling, Spawns & Collisions:** When adding the Goombas, we had to scale them down to `12×12` while overhauling their movement, spawn patterns, and collision detection. We solved this by replacing their fixed patrol loop with a dynamic system using a `wall_hit` signal to reverse patrol direction upon hitting an obstacle. Spawn locations were also updated to be scene-specific—giving them new spawn coordinates and patrol lengths based on where they appear—and disabled in several scenes. I shrunk the goomba to a 12x12 sprite which needed a redo of its sprite to make it display properly in the final product.

## What We Can Improve
* **Different Enemy Types:** Adding additional enemies such as Koopas and Hammer Bros.
* **Powerups:** Implementing interactive item blocks with Super Mushrooms, Fire Flowers, and Ice Flowers.
* **More Levels:** Expanding beyond World 1-1 to build the rest of World 1.