# Firmware Architecture

## High-Level Design
The firmware is a single-module event loop architecture:

1. **Initialization (`setup`)**
   - Configures all LED GPIOs as outputs.
   - Initializes all LEDs to OFF.

2. **Main loop (`loop`)**
   - Polls keypad state using `keypad.getKey()`.
   - If a key is pressed, dispatches behavior through a `switch` statement.
   - Applies GPIO writes for individual/group LED control.
   - Waits 10 ms before next poll.

## Source Modules
- `src/main.cpp`
  - Pin maps for LEDs, keypad rows, keypad columns
  - `Keypad` object instantiation
  - `setup()` and `loop()` implementation

## Dependency Notes
- `Keypad.h` provides keypad matrix handling.
- Firmware logic is Arduino-style (`setup/loop`, `pinMode`, `digitalWrite`, `delay`).

## Behavior Preservation
No core logic changes were introduced:
- Key-to-action mapping is unchanged.
- GPIO assignment arrays are unchanged.
- Timing behavior (`delay(10)`) is unchanged.
