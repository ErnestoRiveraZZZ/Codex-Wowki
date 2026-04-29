# Pico W Keypad-to-LED Controller

## Overview
This project runs on a **Raspberry Pi Pico W (RP2040)** and maps a **4x4 membrane keypad** to **12 LEDs**.
Each key press controls one or more LEDs exactly as implemented in the original firmware logic.

> Core behavior was preserved; only repository organization and documentation were added.

## Repository Structure

```text
.
├── CMakeLists.txt
├── include/
├── lib/
├── src/
│   └── main.cpp
└── docs/
    ├── architecture.md
    └── wiring.md
```

## Features
- 4x4 keypad scanning using `Keypad.h`
- Individual LED control for keys `1..8` and `A..D`
- Group control:
  - `9` turns ON LEDs 1..8
  - `0` turns OFF LEDs 1..8
  - `*` turns ON LEDs A..D
  - `#` turns OFF LEDs A..D
- 10 ms loop delay for stable polling

## Pin Usage Summary
- **Keypad columns**: GP19, GP18, GP17, GP16
- **Keypad rows**: GP26, GP22, GP21, GP20
- **LED outputs**:
  - Numeric group: GP11, GP10, GP9, GP8, GP7, GP6, GP5, GP4
  - Alpha group: GP3, GP2, GP28, GP27

See full mapping in [docs/wiring.md](docs/wiring.md).

## Build / Flash Options

### Option A — Wokwi (recommended for quick validation)
1. Create/open a Raspberry Pi Pico project in Wokwi.
2. Paste `src/main.cpp` logic into your sketch source.
3. Recreate wiring from `docs/wiring.md` (or import your existing `diagram.json`).
4. Start simulation and test keypad behavior.

### Option B — Real hardware (Pico W)
Because the code uses **Arduino APIs** (`setup`, `loop`, `pinMode`, `digitalWrite`, `delay`) and `Keypad.h`, use an **Arduino-compatible RP2040 environment**:

- Arduino IDE + Raspberry Pi RP2040 core, or
- PlatformIO with an RP2040 Arduino board definition.

Then:
1. Connect Pico W via USB.
2. Select Pico/Pico W board target.
3. Install `Keypad` library.
4. Build and upload.

### About `CMakeLists.txt`
A CMake file is included for repository completeness, but the current source is Arduino-style. For pure Pico SDK builds, an adaptation layer is required (not included to avoid changing program behavior).

## Wi-Fi Notes
This firmware does **not** use Wi-Fi features. No credentials are needed.

## Components
- 1x Raspberry Pi Pico / Pico W
- 1x 4x4 membrane keypad
- 12x LEDs (8 blue + 4 red in the diagram)
- 12x 220Ω LED resistors
- 4x 1kΩ pull-up resistors for keypad rows
- Jumper wires / breadboard

