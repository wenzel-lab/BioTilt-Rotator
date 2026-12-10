# 1 · Materials

[← Back to start](../README.md) · Next: [Key concepts →](02-concepts.md)

## Components

| Qty | Component | What it's for | Notes |
|---|---|---|---|
| 1 | **Arduino Nano ESP32** | The "brain": runs the program | Works at **3.3 V**. Connects via USB-C |
| 1 | **A4988 driver** | Turns the Nano's pulses into current for the motor | Generic red board (HW-434) or Pololu (green/purple). Better with a heatsink |
| 1 | **NEMA 17 stepper motor**, bipolar (4 wires) | Turns the tubes | Check the label: rated current (e.g. 1 A or 1.5 A) |
| 1 | **12 V DC power supply**, 1 A or more | Motor power while building | Bench supply or wall adapter with DC output. In the finished device the battery replaces it |
| 1 | **100 µF electrolytic capacitor**, 25 V or more | Protects the driver from voltage spikes | It's polarized: the shorter leg (marked −) goes to GND |
| 1 | **10 kΩ linear potentiometer** | Knob to choose the speed | Any value between 5 kΩ and 100 kΩ works |
| 1 | **7-segment display, 4 digits, common cathode** | Show the speed | Models 5641AS or 3461AS (12 pins) |
| 8 | **1 kΩ resistors** (or 470 Ω) | Limit the current of each display segment | See [Concepts: Ohm's law](02-concepts.md#ohms-law) |
| 1 | **Rocker switch** (I/O) | Cut the 12 V | Any 2- or 3-pin switch rated above 1 A |
| 1 | **830-point breadboard** | Build without soldering | |
| ~40 | **Male-male jumper wires** | Connections | Ideally in several colors |
| 1 | **USB-C data cable** | Program and power the Nano | Some cables only charge and don't carry data |

### For the portable version

| Qty | Component | What it's for | Notes |
|---|---|---|---|
| 3 | **18650 lithium cells** | 3S battery (11.1 V) | Same model and similar charge (difference < 0.1 V) |
| 1 | **3 × 18650 battery holder** or **nickel strips** | Join the cells in series | |
| 1 | **3S BMS** | Protect the cells (overcharge, overdischarge, short circuit) | Pads B−, B1, B2, B+, P+, P−; at least 3 A |
| 1 | **3S USB-C charger module** | Charge the pack to 12.6 V | Output on BAT and GND pads |
| 1 | **Perfboard** + strip of **male pin headers** | Power board with posts B−, B1, B2, B+, P+, P− | |
| 1 | **USB-C wall charger**, 5 V and at least 2 A | Power the 3S charger | A phone charger works |

Details in [Portable battery](07-portable-battery.md).

## Tools

| Tool | What for |
|---|---|
| **Multimeter** | Identify the motor coils, measure the Vref, check connections, measure the cells |
| **Soldering iron**, solder and heat-shrink | Power board (BMS, charger, posts) |
| **Small screwdriver** (precision) | Adjust the A4988 trimpot |
| **Computer** with VS Code + PlatformIO | Upload the program (see [Uploading the program](04-uploading-the-program.md)) |
| Tape | Mark the motor shaft to count revolutions, insulate loose wires |

## About the motor

The important figure for a NEMA 17 is the **current per coil** (on the label: *Rated current*, for example `1.0A`). It's used to set the driver's Vref (see [Adjustments](05-adjustments-and-measurements.md#3-set-the-vref)).

A low voltage on the label (e.g. `4.25V`) **is not a problem** even though the supply is 12 V: the A4988 limits current, not voltage. See [Concepts: chopper](02-concepts.md#chopper-driver-and-current-limit).

## About the display

It must be **common cathode**. If yours is **common anode**, it also works: set `DISPLAY_COMMON_ANODE` to `true` in `firmware/src/main.cpp`.

How do you know which one you have? The model is usually printed on the side: in the 5641/3461 series, the suffix **AS** means common cathode and **BS** common anode.
