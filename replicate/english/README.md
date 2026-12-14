# BioTilt Rotator — Build Guide

> 🇪🇸 [Versión en español](../README.md)

A **laboratory tube rotator** built with an Arduino Nano ESP32, a NEMA 17 stepper motor and an A4988 driver. It turns between −60 and +60 RPM, accelerates and brakes smoothly, and shows the speed on a 4-digit display.

This repository is meant for **people who are just getting started with electronics**. The code is commented line by line, and the guide explains each concept as you need it.

> 💡 **First time?** Before buying or soldering anything, build the circuit in the simulator from the **BioTiltRotator_Simulation** repository (it also has an English version). It walks you through it wire by wire, explains each concept, and there is no risk of burning anything.

---

## What it does

| Function | How |
|---|---|
| Turns tubes at a constant speed | NEMA 17 stepper motor |
| Choose the speed and direction | Knob (potentiometer): left = −60, center = stopped, right = +60 RPM |
| Smooth start and stop | Ramp of 20 RPM per second |
| Show the speed | 7-segment display, 4 digits (e.g. `-12.5`) |
| Control from the computer | Serial Monitor: type `30` + Enter |
| Cut the power | KCD1 switch on the 12 V line |
| Run without a wall outlet or computer | 3S battery of 18650 cells, with BMS and USB-C charger (~12 h runtime) |

## How it works (at a glance)

```mermaid
flowchart LR
    POT["Potentiometer<br/>(knob)"] -- "0–3.3 V on A0" --> NANO["Arduino<br/>Nano ESP32"]
    NANO -- "STEP / DIR / EN<br/>(D2, D3, D4)" --> DRV["A4988<br/>driver"]
    BAT["3S battery + BMS<br/>(USB-C charger)"] -- "12 V via switch<br/>VMOT" --> DRV
    BAT -- "12 V → VIN" --> NANO
    DRV -- "2 coils" --> MOTOR["NEMA 17<br/>motor"]
    NANO -- "12 wires<br/>(D5–D13, A1–A3)" --> DISP["4-digit<br/>display"]
```

1. The **potentiometer** outputs a voltage between 0 and 3.3 V depending on the knob position.
2. The **Nano** reads it, turns it into a speed and generates **pulses**: more pulses per second = faster.
3. The **A4988 driver** turns each pulse into current for the motor coils, using the 12 V supply (a bench power supply while you build, the 3S battery in the finished device).
4. The **motor** advances one small step per pulse.
5. Meanwhile, the Nano shows the speed on the **display**.

## Learning path

| # | Document | What you learn |
|---|---|---|
| 0 | [Introduction](docs/00-introduction.md) | What problem the device solves, antecedents and references |
| 1 | [Materials](docs/01-materials.md) | What to buy and what each part is for |
| 2 | [Key concepts](docs/02-concepts.md) | Voltage, GND, pulses, ADC, microstepping, multiplexing… |
| 3 | [Step-by-step assembly](docs/03-step-by-step-assembly.md) | Every wire, in order, with tests between stages |
| 4 | [Uploading the program](docs/04-uploading-the-program.md) | Install PlatformIO and upload the firmware to the Nano |
| 5 | [Adjustments and measurements](docs/05-adjustments-and-measurements.md) | Use the multimeter, set the Vref, check the speed |
| 6 | [Troubleshooting](docs/06-troubleshooting.md) | What to do if something doesn't work |
| 7 | [Portable battery](docs/07-portable-battery.md) | 3S 18650 pack, BMS, USB-C charger, power board, VIN and how to charge it |

## Connections (summary)

| From | To | Purpose |
|---|---|---|
| Nano **3V3** | **+ rail (3.3 V)** | power the logic |
| Nano **GND** | **− rail** | common reference (0 V) |
| A4988 **VDD** | 3.3 V | driver logic |
| A4988 **GND** (both) | GND | common GND |
| A4988 **RST ↔ SLP** | jumper between them, and to 3.3 V | keep the driver awake |
| A4988 **MS1** | 3.3 V | half step (MS2 and MS3 unconnected) |
| Nano **D2** | A4988 **STEP** | step pulses |
| Nano **D3** | A4988 **DIR** | direction |
| Nano **D4** | A4988 **EN** | enable the driver (LOW = on) |
| Supply **+ 12 V** (via switch) | A4988 **VMOT** | motor power (while building) |
| Supply **−** | GND | common GND |
| **100 µF** capacitor | between VMOT and GND | protect the driver |
| Motor coil A | A4988 **1A / 1B** | |
| Motor coil B | A4988 **2A / 2B** | |
| Potentiometer outer legs | **3.3 V** and **GND** | |
| Potentiometer middle leg | Nano **A0** | read the knob |
| Display segments a–g, dp | Nano **D5–D12** (with 1 kΩ resistor) | |
| Display DIG1–DIG4 | Nano **D13, A1, A2, A3** | multiplexing |

### Portable version (battery)

| From | To | Purpose |
|---|---|---|
| Cell 1 + → Cell 2 −, Cell 2 + → Cell 3 − | | 3S pack (11.1 V, 12.6 V full) |
| Cells (B−, B1, B2, B+) | BMS **B−, B1, B2, B+** (via posts on the perfboard) | the BMS measures each cell |
| Charger **BAT** | post **P+** | charge the battery |
| Charger **GND** | post **P−** | |
| Post **P+** | KCD1 switch → **12 V** rail (J4 +) | replaces the bench supply |
| Post **P−** | **−** rail (J4 −) | common GND |
| Nano **VIN** | **12 V** rail | the Nano runs without USB |

The details of each connection, with pin diagrams, are in [Step-by-step assembly](docs/03-step-by-step-assembly.md) and [Portable battery](docs/07-portable-battery.md).

## ⚠️ Safety rules

1. **Always wire with the 12 V supply off.**
2. **Never connect or disconnect the motor with the supply on**: the voltage spike destroys the A4988.
3. **The Nano ESP32 pins are 3.3 V.** Never feed them 5 V or 12 V.
4. **The driver's VDD goes to 3.3 V; VMOT goes to 12 V.** Mixing them up destroys the driver.
5. **Set the Vref before running the motor for a long time** (see [Adjustments](docs/05-adjustments-and-measurements.md)).
6. **Never short-circuit a lithium cell or the pack**, and use **only one power source at a time** (bench supply *or* battery).
7. **12 V enters the Nano only through VIN**, never through 3V3 or VBUS.
8. **To charge, the USB-C goes into the 3S charger, not the Nano**, with the switch on **O**.

## 3D design (Onshape)

The enclosure, the motor mount, the shaft and the tube discs are designed in Onshape:

**➡️ [Open the 3D design in Onshape](https://cad.onshape.com/documents/a6bc048af111c9ea02c549e0/w/f663a6d0ea38a6a86e12286a/e/4cc1d0cf6e4f11c1fe431934)**

- You can **view** the assembly and rotate it in the browser, without installing anything.
- To **modify** it, create a free account and use **Make a copy**: you get your own copy, and the original stays unchanged.
- To **print** a part: right-click the part → **Export…** → **STL**.

## Repository structure

```
english/
├── README.md                ← you are here
├── docs/                    ← the introduction (00) and the guide, in order (01 to 07)
└── firmware/                ← PlatformIO project
    ├── platformio.ini       ← defines the 4 programs
    └── src/
        ├── main.cpp         ← full program
        └── steps/
            ├── step1_motor.cpp          ← motor only
            ├── step2_potentiometer.cpp  ← motor + knob
            └── step3_display.cpp        ← display only
```

The programs in `steps/` add **one part at a time**. Use them while you build: if something fails, you know exactly where to look.

## Tested with

- Arduino Nano ESP32
- A4988 driver on an HW-434 board (red, generic)
- NEMA 17 motor, 1 A / 4.25 V / 17 N·cm (~4.8 Ω coils), with Vref = 0.45 V
- Higher-torque NEMA 17 motor, with Vref = 0.74 V
- Bench power supply at 12 V (measured draw: ~0.2 A, 2.6 W at 60 RPM)
- 3S battery of 18650 cells (3600 + 3600 + 2400 mAh) with a 3S BMS and a 3S USB-C charger on a perfboard
