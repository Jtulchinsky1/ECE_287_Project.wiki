summary
our final version contains world 1 level 1 and has collision detection, ability to move and jump, enemies that have set movement patterns 
resource usage
<img width="527" height="517" alt="image" src="https://github.com/user-attachments/assets/c1b18e2d-37e3-4b25-8f82-707e98b45b9d" />

problems we ran into
We had initial issues with the screen displaying in both the correct color and in the correct orientation. we figured out that was an issue with how the coordinate system was designed in. The coordinate system is vx, vy and we tried to make it generate both in x coordinate first and y coordinate first which caused it to both orient the screen as if had been rotated 90 degrees so the ground was generated vertically on the right side and only doing every other line. we had the same issues when merging the files.
we also had issues with implementing gravity in the system because it was conflicting with the jump and it cut it in half making mario unable to jump over and up to anything. this was removed to allow for collision testing. 
when adding collision we had some initial problems with Mario phasing through the blocks from both sides because it had the floor defined as static object which had to be changed to dynamic_floor due to mario staying in the fall state without it. once dynamic_floor was added mario was able to stand on the blocks and couldn't go through the blocks from under. an issue that came from this was that mario would keep flying until his fall naturally even if he hit his head, to fix this head_bonk was added which instantly sets Mario into the fall state if he touches a box. 
when adding the goombas we had to shrink them along with changing their movement, spawn patterns, collision detection. which was solved by changing a fixed patrol pattern to a more dynamic system that used a wall_hit variable to have it flip the patrol when it hit a object. the spawn locations were changed to be scene specific which make them have new spawns and different patrol lengths based on where they spawn. they are also disabled in several scenes.

what we can improve 
different enemy types(koopas, hammer bros, 
powerups(mushrooms, fire flowers, ice flowers)
more levels(the rest of world 1)
demos of every feature 
[reset switch](https://drive.google.com/file/d/1JGkEmpiskAq4aZSJ5Mg-c6FDbvBVYYim/view?usp=sharing),
[collision test](https://drive.google.com/file/d/1JGkEmpiskAq4aZSJ5Mg-c6FDbvBVYYim/view?usp=sharing),
[falling in a pit](https://drive.google.com/file/d/1q7hdea3NobMbNgLyuZgmTCDTU1mPAAWd/view?usp=sharing),
[falling in pit pt2](https://drive.google.com/file/d/1g0Rp6TDQYbc0c9w8reYZ356IsQJTvtTZ/view?usp=sharing),
[flagpole win](https://drive.google.com/file/d/1gtjGLWzPqA9-xxU7Ru0xpsungORvT6lW/view?usp=sharing),
[screen change](https://drive.google.com/file/d/1wQ-SIVEobLD6aZmut4SZWoAhQysY4Q20/view?usp=sharing),
[death to goomba](https://drive.google.com/file/d/1GfEwMwkWPzxxt_uxSOJkklcyQ282A4C2/view?usp=sharing),
[stomping goomba](https://drive.google.com/file/d/1tzwV4-HJ8TplywttRJ5X5ZFBiuUTe64a/view?usp=sharing),
[push button movement](https://drive.google.com/file/d/1bpmr5nplrQIX4JR1wUDxJ3FFW0gApTxs/view?usp=sharing)