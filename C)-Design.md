Add design details/pics

Description of every module and what it does
Our top level module is vga_driver_to_frame_buf.v which takes all submodules while also doing collision physics, scene progression, drawing sprites and the background layers and writes to the frame memory. 
debounce.v Filters out mechanical bounce from the boards buttons using a fsm.
movement_fsm.v 10 state fsm controlling Mario's horizontal movement, jumping, gravity, and reactions to collisions
enemy_movement_fsm.v a 3 state fsm that tells the goomba how to patrol 
scenes.v a file that has 8 sections each defines a certain scene from a set of (vx, vy) to generate what the scene id matches
two files each contain one sprite each mario_sprite_rom.v and goomba_sprite_rom.v which both store lookup tables which contain the 16x16 bit 4 color maps for mario and the goomba respectively.
vga_frame_driver.v, vga_driver.v, vga_frame.v collectively generate a 640x480 screen at 60Hz on a VGA cable and manages buffering 

how the graphics work with the VGA
to display the game the way we want to we had to downscale to a 160x120 display which means every pixel is actually a 4x4 block. vga_driver divides the 50 MHz system clock to a 25 MHz clock while maintaining timing. vga_frame_driver.v uses two buffers vga_memory0 and vga_memory1 which swap roles every time frame_done transitions. While the VGA reads one buffer the other loads the updated data into the unused buffer which eliminates screen tearing. vga_driver_to_frame_buf.v has 3 states WR_SETUP, WR_PULSE, WR_HOLD which reads every pixel and tells it to write_pixel only when active_pixels == 0, which ensures that the memory writing never interferes with active reading. when the system is reset using switch 9 pushing it up, background.v resets the screen to the spawn point as if you just loaded it up. 

The FSM's and the physics
all gameplay runs on frame_tick which is updated on the posedge of frame_done which means it runs seperately from the clock. 
Mario's movement is defined in movement_fsm.v whioch has 10 states (START, IDLE, RIGHT, LEFT, JUMP, JUMP_L, JUMP_R, FALL, FALL_L, FALL_R) using push buttons KEY[2](left), KEY[0](right), KEY[1](jump). 
Jump gives mario a velocity of  8 upwards and subtracts velocity from his y position every frame using a gravity flag which is active every frame so his velocity goes down every two frames making for a smooth jump.releasing Key[1] or colliding with an object automatically stops upward momentum and send him into a fall state.
enemy_movement_fsm.v originally sets all goomba's to patrol between two set x values at the ground level and reverses at the boundary and has walk_flip to animate its strides.
the flagpole has a condition that if mario touches it he loses all player input and slides up to the top of the pole if not there already then slides him down and activates the win condition which prints you win! to the screen then resets him to the beginning at his spawn point in scene 1.

Level generation and collision system
scenes.v has the sections I mentioned earlier which each render a part of the Mario 64's 1-1 world. which each have an id that tells it to generate warp pipes, blocks, hills, pits and all other obstacles and objects in the level. crossing vx >= 159 warps mario to vx = 0 and increments the scene_idx 1 to the next scene. 
using Mario's boundaries in his 16x16 box a function called is_solid which prevenjts him from clipping into objects by checking any edge is inside of any objects and prevents them from overlapping. the floor is check using found_surface_vy and dynamic_floor. it checks found_surface_vy directly below Mario's feet which updates dynamic_floor as he jumps and checks for him colliding with any object. it also checks if his head is colliding with anything using head_bonk when jumping to check for the bottom of blocks.

Sprite rendering and priority
the goomba is scaled won to 12x12 using a function that compares it to a 16x16 scale and is stored as a 4 bit color. the flipping is done by inverting all the columns of mario or the goomba whenever mario_dir or walk_flip is active. each color is stored in one of four colors and its priority is mario, goomba, background.  