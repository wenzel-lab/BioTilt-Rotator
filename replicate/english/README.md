# BioTilt Rotator — Build Guide

> 🇪🇸 [Versión en español](../README.md)

A **laboratory tube rotator** built with an Arduino Nano ESP32, a NEMA 17 stepper motor and an A4988 driver. It turns between −60 and +60 RPM, accelerates and brakes smoothly, and shows the speed on a 4-digit display.

This repository is meant for **people who are just getting started with electronics**. The code is commented line by line, and the guide explains each concept as you need it.

> 💡 **First time?** Before buying or soldering anything, build the circuit in the simulator from the **BioTiltRotator_Simulation** repository (it also has an English version). It walks you through it wire by wire, explains each concept, and there is no risk of burning anything.

---

## Introduction

Open source hardware is defined as a physical object whose design is openly published so that anyone may study, modify, distribute, make and sell it, which requires at minimum documentation, modifiable design files and a suitable license (Wenzel, 2023). Its components typically cost between 1 % and 10 % of the price of an equivalent proprietary commercial instrument (Wenzel, 2023). In resource-limited laboratories, acquiring commercial equipment is slower and more costly because of import charges and lead times, with market prices reaching USD 419.99 for basic tube rotators and between USD 589 and USD 3,352 for benchtop orbital shakers. Maintenance likewise becomes frequently unsustainable because of the price of spare parts, the lack of local technical knowledge and the cost of bringing in the manufacturer's service personnel, leaving instruments out of operation.

In microbiology and cell culture, keeping cultures in suspension through constant, gentle agitation prevents sedimentation, cell aggregation, adhesion to the vessel walls, pH and temperature gradients, and nutrient imbalance. Among its advantages, in suspension-adapted cell lines continuous agitation can halve the doubling time relative to contact-inhibited adherent culture, from 24 to 12 hours, by homogenising the distribution of oxygen in the medium and avoiding dead zones (Baillargeon et al., 2022). Oxygen transfer and cell growth nevertheless depend closely on vessel geometry, filling volume and agitation speed (Muller et al., 2005), which requires avoiding both sedimentation from insufficient agitation and shear damage in sensitive animal cells that lack a cell wall. Consider that in suspension cultures of mammalian cells (HEK-293E and CHO-DG44) in 1 L square bottles filled to 30–40 % on an orbital shaker with a 2.5 cm orbital diameter, optimal growth and viability are reached at 130 rpm; below 100 rpm the cells settle at the bottom, whereas speeds above 130 rpm cause undesired foam formation and a drop in cell viability (Muller et al., 2005). Analogously, in smaller-scale cultures in 50 mL conical centrifuge tubes with 5 mL of cell suspension, continuous agitation sustains oxygenation and the equilibrium of the bicarbonate buffer system through CO₂ exchange with the vessel headspace, reaching densities and viabilities comparable to those of instrumented bioreactors (De Jesus et al., 2004). For bacterial cultures in tubes, standard microbiological protocols — such as the maintenance of *Pseudomonas aeruginosa* in 3 mL of medium in 18 mm tubes at 37 °C for 16 to 24 hours — rely on incubation in a roller drum or under continuous agitation to sustain homogeneity and gas exchange (LaBauve & Wargo, 2012).

These instruments operate inside incubators for periods that vary with the organism cultured and the experimental protocol, spanning biochemical or viability assays of a few hours and standard bacterial cultures of 16 to 24 hours, through suspension cell cultures of 3 to 4 days per passage, to fungal and slow-growing microorganism cultures extending over several weeks, in addition to accumulating continuous 24/7 duty cycles over months or years in shared laboratories. Environmental conditions likewise change with the assay, from refrigerated chambers and dry or ambient-air heated microbiological incubators to multigas or anaerobic chambers with nitrogen displacement of oxygen, and humidified CO₂ incubators. This translates into device-dependent precautions; by way of example, prolonged operation inside cell culture incubators at 37 °C, 8 % CO₂ and 80 % relative humidity subjects open hardware devices to recurrent mechanical and electronic failures (Baillargeon et al., 2022; Hollingham et al., 2024). The literature documents fracture of 3D printed motor couplers along the layer interfaces, loosening of fasteners through vibration, degradation of adhesives, and deterioration of microcontrollers exposed to heat and condensation (Baillargeon et al., 2022; Hollingham et al., 2024). These failures call for increasing structural thickness, orienting the print at 45 degrees to the tensile load (since substituting PETG for PLA does not on its own prevent fracture), using heat-set threaded inserts and insulating the electronics (Baillargeon et al., 2022; Hollingham et al., 2024). Consequently, designing an open source tube rotator fit to operate in these chambers requires, among other things, protecting the electronics against humidity and condensation, avoiding fragile mechanical joints subject to continuous vibration, and dispensing with external power cables that would compromise the thermal or atmospheric seal of the incubator.

Within the ecosystem of open agitation hardware for incubators, the flask format has antecedents such as the modified version of the DIYbio orbital shaker developed by Baillargeon et al. (2022), based on a 12 V NEMA 17 stepper motor, a DRV8825 driver, a 5 V Pro Micro microcontroller, a custom printed circuit board and a potentiometer, with an assembly cost of USD 80.58 and ten units put into operation. A further antecedent is the OpenHW3 system, published under a CC0 1.0 license with OSHWA certification, which incorporates an LCD display for thermal control and dry regulation between 25 °C and 75 °C for USD 169, although its orbital motor runs directly from a 9 V supply with no digital speed readout or control (Hollingham et al., 2024). For the tube format, the open reference is the 3D printed rotator mixer designed by Dhankani and Pearce (2017); this device uses a 12 V DC motor with a 60 rpm gearbox and a measured rotation rate of 1.4 s per revolution (approximately 43 rpm), tool-free angle adjustment by means of O-rings, and 9 V battery power for USD 30.17 (under USD 30 without the battery), with a 92.8 % saving relative to the equivalent commercial instrument. It also includes a programmable variant with a 5 V Adafruit Pro Trinket microcontroller and an L298N driver powered by an external 12 V adapter for USD 49.39 (Dhankani & Pearce, 2017). Relevant technical limitations nevertheless persist in these antecedents. On the one hand, orbital agitation of cultures in conical tubes — as in the TubeSpin system, using standard 50 mL tubes with 5 mL of medium — employs vertical racks at high speeds (200 rpm with a 25 mm orbit) and requires working with closed tubes, slightly unscrewed in humidified atmospheres or fitted with filter caps to contain evaporation (De Jesus et al., 2004); in addition, open orbital designs such as that of Baillargeon et al. (2022) lack a display reporting speed in real time. On the other hand, the tube rotator of Dhankani and Pearce (2017) likewise has no visual indicator of revolutions per minute, operates without controlled acceleration and braking ramps to prevent inertial spillage when rotating uncapped tubes, and depends on wired 12 V power in its programmable variant.

To address this technical gap, this work presents the **BioTilt Rotator**, a portable open source tube rotator designed to provide gentle agitation at low hydrodynamic stress, allowing continuous operation with open (uncapped) tubes inside incubators in order to favour direct gas exchange between the culture medium and the controlled atmosphere of the chamber. Unlike vigorous orbital agitation or fixed-angle rotators with abrupt start-up, its continuous low-speed rotation renews the liquid film on the tube wall without generating abrupt wave motion or foam, while its tiltable axis, set by means of a hinge and locking knob, together with its controlled acceleration and braking ramps of 20 rpm per second, damp the inertial transitions and allow the tilt to be matched to the liquid volume so as to work with both closed and uncapped tubes without causing spillage. It thereby facilitates oxygen transfer, equilibration with CO₂ for pH buffering, or exchange in modified atmospheres using standard conical tubes, without requiring specialised permeable caps. In close keeping with this function, powering it from a rechargeable 3S lithium battery (18650 cells with BMS and 5 V USB-C charging) eliminates the routing of cables through the incubator door, preserving the thermal and atmospheric seal of the chamber and easing its transfer between instruments. Although its 8 to 12 hour runtime restricts continuous cordless operation to short assays or daytime sessions and requires intermediate recharging in 16 to 24 hour cultures or multi-day incubations, it autonomously covers the agitation requirements of short-duration protocols. The control system, based on an Arduino Nano ESP32 microcontroller, an A4988 driver and a NEMA 17 stepper motor, delivers bidirectional rotation adjustable up to 60 rpm and reports speed in real time on a four-digit display with 0.1 rpm resolution, ensuring the repeatability of agitation conditions. Finally, three 3D printed discs provide triple support for 22 conical tubes of 15 mL in a compact and improvable format of 194 by 190 by 74 mm, incorporating an internal insulating coating against humidity and condensation, with a total component cost close to CLP 80,000 (approximately USD 85).

### References

- Baillargeon, P., Fernandez-Vega, V., Ortiz, L., Shumate, J., Marques, N., Deng, L., Spicer, T. P., & Scampavia, L. (2022). Rapid deployment of inexpensive open-source orbital shakers in support of high-throughput screening. *SLAS Technology, 27*(3), 180–186. https://doi.org/10.1016/j.slast.2022.01.003
- De Jesus, M. J., Girard, P., Bourgeois, M., Baumgartner, G., Jacko, B., Amstutz, H., & Wurm, F. M. (2004). TubeSpin satellites: A fast track approach for process development with animal cells using shaking technology. *Biochemical Engineering Journal, 17*(3), 217–223. https://doi.org/10.1016/S1369-703X(03)00180-3
- Dhankani, K. C., & Pearce, J. M. (2017). Open source laboratory sample rotator mixer and shaker. *HardwareX, 1*, 1–12. https://doi.org/10.1016/j.ohx.2016.07.001
- Hollingham, M., Xiang, Y., Reed, T., & Gevaudan, J. P. (2024). OpenHW3 – An open-source, low-cost temperature-controlled orbital shaker. *HardwareX, 19*, e00570. https://doi.org/10.1016/j.ohx.2024.e00570
- LaBauve, A. E., & Wargo, M. J. (2012). Growth and laboratory maintenance of *Pseudomonas aeruginosa*. *Current Protocols in Microbiology, 25*(1), 6E.1.1–6E.1.8. https://doi.org/10.1002/9780471729259.mc06e01s25
- Muller, N., Girard, P., Hacker, D. L., Jordan, M., & Wurm, F. M. (2005). Orbital shaker technology for the cultivation of mammalian cells in suspension. *Biotechnology and Bioengineering, 89*(4), 400–406. https://doi.org/10.1002/bit.20358
- Wenzel, T. (2023). Open hardware: From DIY trend to global transformation in access to laboratory equipment. *PLOS Biology, 21*(1), e3001931. https://doi.org/10.1371/journal.pbio.3001931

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
├── docs/                    ← the guide, in order (01 to 07)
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
