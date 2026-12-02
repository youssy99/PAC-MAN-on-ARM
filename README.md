# PAC-MAN on ARM (LPC1768)

An embedded implementation of the classic arcade game Pac-Man written in C for the NXP LPC1768 (ARM Cortex-M3) microcontroller on the LandTiger development board. The game renders on the onboard GLCD screen, uses the hardware joystick and push buttons for input, drives a DAC speaker for sound effects and music, and implements A* pathfinding for ghost AI.

## Features

* **Grid-Based Maze Rendering**: Displays a 32x24 tile maze on the 240x320 GLCD (10x10 pixels per tile) with walls, standard pellets, power pills, a ghost house, and horizontal wrap-around teleportation tunnels.
* **Smart Ghost AI**:
  * **Chase Mode**: Uses A* pathfinding with Manhattan distance heuristics (`calcolaPercorso`) to compute the shortest path to Pac-Man.
  * **Frightened Mode**: Triggered for 10 seconds when Pac-Man eats a power pill. The ghost turns cyan, slows down, and flees by selecting adjacent tiles that maximize distance from Pac-Man (`frightenedMode`).
* **Dynamic Power Pills**: At a randomized timestamp during the match, 6 standard pellets on the map are converted into power pills.
* **Lives, Scoring, and Countdown**:
  * Standard pellets award 10 points, power pills award 50 points, and eating a frightened ghost awards 100 points (with a 3-second ghost respawn delay).
  * Players start with 1 life and earn extra lives at 1,000 and 2,000 points (up to 3 lives, shown as heart icons).
  * A 60-second countdown timer challenges the player to clear the board before time runs out.
* **DAC Audio Synthesis**: Generates sine-wave melodies and sound effects via `LPC_DAC` on `P0.26` using `TIMER2` (pitch) and `TIMER3` (duration), including background/victory music, pellet siren tones, and a Game Over jingle.
* **Pause and Resume**: Pressing the `INT0` button pauses the game, freezes the countdown timer, and restores the maze graphics when resumed.

## Controls

* **Joystick Up / Down / Left / Right**: Move Pac-Man (supports buffered next-turn input)
* **`INT0` Button**: Pause or resume the game

## Hardware and Peripherals Used

* **MCU**: NXP LPC1768 (ARM Cortex-M3)
* **Display**: LandTiger onboard GLCD
* **Timers**:
  * `RIT` (Repetitive Interrupt Timer): Polls joystick directions and handles button debouncing.
  * `TIMER0`: Drives Pac-Man movement, ghost updates, and win/loss state transitions.
  * `TIMER1`: Manages the 60-second countdown, frightened mode duration, and ghost respawn delay.
  * `TIMER2` & `TIMER3`: Synthesize audio waveforms and control note durations via the DAC.
* **Audio**: Onboard speaker connected to the DAC output (`P0.26`).

## Project Structure

* `Source/sample.c`: Main entry point, maze matrix definition, entity rendering (`drawPacMan`, `drawGhost`, `drawHeart`, `backgroundSetup`), and collision logic (`eaten`).
* `ghost.c`, `ghost.h`: Ghost AI implementation including A* pathfinding (`calcolaPercorso`) and flee behavior (`frightenedMode`).
* `Source/RIT/IRQ_RIT.c`, `Source/RIT/RIT.h`: Joystick polling, pause/resume state handling, and Game Over/Victory screen transitions.
* `Source/timer/IRQ_timer.c`: Game loop tick (`TIMER0`), countdown and power-up timers (`TIMER1`), and DAC audio playback (`TIMER2`, `TIMER3`).
* `Source/music/music.c`, `Source/music/music.h`: Note definitions, durations, and playback helpers.
* `Source/button_EXINT/`: External interrupt configuration and handlers for `INT0`.
* `Source/GLCD/`: GLCD driver and font rendering utilities.
* `Source/joystick/`: Joystick initialization and pin configuration.
* `sample.uvprojx`: Keil uVision 5 project file.

## Building and Running

1. Open `sample.uvprojx` in **Keil uVision 5** (configured for ARM Compiler 6 / `ARMCLANG` and `Keil.LPC1700_DFP`).
2. Select the target configuration (e.g., `LandTiger_LPC1768 (release)` or `SW_DEBUG`).
3. Build the project (`F7`).
4. Flash the binary to a LandTiger LPC1768 board or run it in the Keil uVision simulator.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
