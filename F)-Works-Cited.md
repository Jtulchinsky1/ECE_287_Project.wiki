## Works Cited

For this project, we utilized starter code, course documents, and AI tools to help development and hardware implementation.

### Course Starter Code
* **Dr. Jamieson:** Provided the foundational VGA driver modules used to initialize video output. These are the modules we were given:
  * **`VGA_DRIVER_TO_FRAME_BUF.v`:** The original top level module. This we changed significantly and it is still our top level module.
  * **`vga_frame_driver.v`:** Manages the double-buffered frame memory. It also handles read/write synchronization with the VGA display.
  * **`vga_driver.v`:** Generates horizontal/vertical sync pulses (`hsync`, `vsync`), and active pixel coordinates (`xPixel`, `yPixel`).
  * **`vga_frame.v`:** Defines the on chip RAM blocks used to store frame buffer.
  * **`debounce_switches.v`:** Provides a finite state machine to debounce switches which filters mechanical switch noise on board switch inputs.

### AI Assistance
* **Google Gemini:** Used throughout the development process to debug, resolve display timing issues, merge modules, and format project documentation. AI was also used to help with complex logic problems, write helper modules, and generate pixel data arrays for the sprite ROM files (`mario_sprite_rom.v` and `goomba_sprite_rom.v`).

### External Technical Resources
* **UC Berkeley EECS — *Finite State Machines in Verilog*:** This was used to further understand how FSMs work.
  * Source: [UC Berkeley EECS Verilog FSM Guide](https://www-inst.eecs.berkeley.edu/~eecs151/sp20/files/verilog/verilog_fsm.pdf)