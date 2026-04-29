# Wiring (Raspberry Pi Pico W)

## Assumptions
- Mapping is derived from the provided Wokwi `diagram.json` and source pin arrays.
- LED cathodes are tied to GND; GPIO drives LED anodes through 220Ω resistors.
- Keypad rows are also pulled up to 3V3 through 1kΩ resistors (as drawn).

## GPIO Mapping

### Keypad
| Keypad Line | Pico W GPIO | Notes |
|---|---:|---|
| C1 | GP19 | Column input in firmware |
| C2 | GP18 | Column input in firmware |
| C3 | GP17 | Column input in firmware |
| C4 | GP16 | Column input in firmware |
| R1 | GP26 | Row line |
| R2 | GP22 | Row line |
| R3 | GP21 | Row line |
| R4 | GP20 | Row line |

### LEDs
| LED Label | Pico W GPIO | Resistor |
|---|---:|---:|
| 1 | GP11 | 220Ω |
| 2 | GP10 | 220Ω |
| 3 | GP9 | 220Ω |
| 4 | GP8 | 220Ω |
| 5 | GP7 | 220Ω |
| 6 | GP6 | 220Ω |
| 7 | GP5 | 220Ω |
| 8 | GP4 | 220Ω |
| A | GP3 | 220Ω |
| B | GP2 | 220Ω |
| C | GP28 | 220Ω |
| D | GP27 | 220Ω |

## Power and Ground
- Keypad row pull-ups: R1/R2/R3/R4 lines each tied to **3V3** through **1kΩ**.
- LED cathodes: all tied to **GND**.
- Pico UART wires in Wokwi:
  - GP0 -> Serial RX
  - GP1 -> Serial TX

## Functional Mapping
- `1..8` -> turns ON corresponding numeric LED
- `9` -> turns ON LEDs `1..8`
- `0` -> turns OFF LEDs `1..8`
- `A..D` -> turns ON corresponding alpha LED
- `*` -> turns ON LEDs `A..D`
- `#` -> turns OFF LEDs `A..D`
