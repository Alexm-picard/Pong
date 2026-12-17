# Pong on an FPGA

Two-player Pong on an Altera Cyclone III FPGA with VGA output, written in Verilog and SystemVerilog in Quartus II. Final project for ECE 275 Sequential Logic Systems.

## Hardware and tools

- DE0 board with an Altera Cyclone III FPGA
- Quartus II 13.0 SP1
- A VGA monitor (640 x 480 at 60 Hz)

## Controls

| Control | Action |
| --- | --- |
| SW8 and SW7 | Left paddle up and down |
| SW1 and SW0 | Right paddle up and down |
| Push button (pin H2) | Reset the scores, the ball and the paddles to the starting state |

A paddle stays still when both of its switches are up or both are down. The switch a player is holding when the ball hits their paddle sends the ball up or down.

## Lives

Each paddle's color shows how many lives that player has left. Paddles start green, and each point the other player scores turns the paddle yellow, then orange, then red. Red means one life left.

## Hard mode

Set SW9, SW6 and SW4 up and SW5 and SW3 down. The ball is then drawn in the background color while it crosses the middle of the screen (between x = 150 and x = 500 pixels), so it only shows up near the paddles.

## Files

| File | What it is |
| --- | --- |
| `Video code.pdf` | The game's top-level module (`finalproj1`): paddles, ball movement, scoring, the lives colors and hard mode. It is a printout, not a source file. |
| `DE0_VGA.v` | VGA driver. Author: Parker Dillmann. Modified by Pascal Francis-Mezger to support 640x480 resolution. |
| `make_box.sv` | Tells the drawing logic whether the current pixel is inside a box; used for both paddles and the ball |
| `slowclock (3).sv` | Divides the 50 MHz clock to pace the game |
| `Pin assignments.pdf` | Quartus pin assignments for the DE0: switches, push button, VGA and the 50 MHz clock |

## Build

The top-level module is only in `Video code.pdf`, so building the game means typing it into a `.sv` file first. Then create a Quartus II project for the DE0's Cyclone III, add that file with `DE0_VGA.v`, `make_box.sv` and `slowclock (3).sv`, generate the PLL named `PLL_PIXEL_CLK` that `DE0_VGA.v` uses for the pixel clock, apply the pin assignments from `Pin assignments.pdf`, compile and program the board.
