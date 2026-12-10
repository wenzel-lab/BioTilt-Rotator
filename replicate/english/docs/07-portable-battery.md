# 7 · Portable battery (3S + BMS + charger)

[← Troubleshooting](06-troubleshooting.md) · [Back to start](../README.md)

Up to [stage 8](03-step-by-step-assembly.md#stage-8--all-together), the motor uses a bench power supply and the Nano is powered by the computer's USB. In this part you replace both with a **battery of 3 18650 cells**, with its **BMS** (protection) and a **3S USB-C charger**, mounted on a **perfboard** (the "power board"). That way the rotator runs on its own, with no cables to the wall outlet or the computer.

> 💡 This part is also in the **BioTiltRotator_Simulation** simulator (phases 9, 10 and 11). Practice it there before soldering.

---

## Concepts

### 18650 cell
A rechargeable lithium cell, 18 mm × 65 mm. Its voltage depends on its charge: **4.2 V** full, **3.7 V** half charged and **3.0 V** empty. It must not drop below ~2.5 V or go above 4.2 V. A BMS prevents this.

### Why 3 in series (3S)
In series, voltages add up: 3 × 3.7 V = **11.1 V** (12.6 V full, ~9 V empty). The A4988 needs **at least 8 V** on VMOT. 2 cells (7.4 V) aren't enough, 3 are. For the same reason, the charger must be **3S**: it delivers 12.6 V, the pack's maximum.

### Matched cells
Use cells of the same model and with similar charge: measure each one and check that they differ by no more than **0.1 V**. The prototype mixed one 2400 mAh cell with two 3600 mAh cells. It works, but the smaller cell drains first and limits the runtime.

### BMS (Battery Management System)
The board that **protects** the battery. It cuts the output if a cell drops below ~2.5 V (overdischarge), rises above ~4.25 V (overcharge) or if there's a short circuit. To do that it measures **each cell separately** with the **B−, B1, B2 and B+** wires. Many BMS boards also **balance**: they drain the fullest cell a little so all three finish charging at the same voltage.

- The **B** pads go to the **battery**.
- The **P** pads go to whatever uses or charges the battery (the *Pack* output): the rotator and the charger connect to **P+ / P−**, never directly to the cells.
- On the prototype's BMS, B+ and P+ are the same trace. Protection acts on the negative side: **P−** goes through the BMS's transistors (MOSFETs). That's why the circuit's GND is taken from P−, not B−.

### CC/CV charging
First, the charger delivers **constant current** (CC, for example 1 A) while the voltage rises. When it reaches **12.6 V**, it holds that **constant voltage** (CV) and the current drops by itself. The battery is full when almost no current flows in: the LED turns from red to green.

### Runtime
With 3 cells of 3000 mAh, the pack stores ~33 Wh (3000 mAh × 11.1 V). The rotator draws **~2.6 W at 60 RPM** (measured on the prototype). With those values, the battery lasts about **12 hours**.

### The Nano's VIN
The Nano ESP32 has an internal regulator: its **VIN** pin accepts **6 to 21 V** and turns it into the 3.3 V it uses. So the same battery that drives the motor powers the Nano. 12 V may only enter through **VIN**. If it reaches 3V3, VBUS or a D/A pin, the ESP32 burns out.

---

## Additional materials

| Qty | Component | Notes |
|---|---|---|
| 3 | **18650 lithium cells** | Same model and similar charge. **Flat top** if you'll be soldering nickel strips |
| 1 | **3 × 18650 battery holder** or **nickel strips** | To join the cells in series |
| 1 | **3S BMS** (with pads B−, B1, B2, B+, P+, P−) | Rated for at least 3 A |
| 1 | **3S USB-C charger module** (12.6 V output) | With **BAT** and **GND** output pads. The VIN/GND input pads aren't used |
| 1 | **Perfboard** | Each hole is isolated: connections are made with solder |
| ~8 | **Male pins** (header strip) | Soldered as **posts**: B−, B1, B2, B+, P+, P− |
| 1 | **KCD1 switch** (rocker, I/O) | The same switch from stage 4, now on the battery's P+ |
| — | Wire in several colors, soldering iron, solder and heat-shrink | |
| 1 | **USB-C wall charger, 5 V and at least 2 A** | A phone charger works |

---

## ⚠️ Lithium safety

1. A short-circuited cell delivers **tens of amperes**: it heats up, swells and can catch fire. Never join the two terminals of a cell or the pack.
2. Build everything with the cells **out of the holder**, or without the last nickel strip, and connect them **last**.
3. **Never** join the bench supply's output with the battery's. If their voltages differ, one pushes current into the other. Use **only one source at a time**.
4. **Don't charge the battery unattended**, and don't charge cells that are dented, swollen or hot.

---

## Stage 9 · 3S pack

| # | From | To | Purpose |
|---|---|---|---|
| 35 | Cell 1 **+** | Cell 2 **−** | series |
| 36 | Cell 2 **+** | Cell 3 **−** | series |

In series, the **+** of one cell goes to the **−** of the next. If you joined + to + (in parallel), the voltage would still be 3.7 V.

**✅ Test:** between the **−** of cell 1 and the **+** of cell 3 there are **~11 V** (between 9 and 12.6 V, depending on the charge).

Then **turn off the bench supply and remove its two wires** (+ and −) from the breadboard. From now on, the 12 V comes from the battery.

---

## Stage 10 · Power board (BMS and charger)

Solder **6 posts** (male pins) onto the perfboard and label them: **B−, B1, B2, B+, P+, P−**. On each post, the BMS wire and the cell (or charger) wire are soldered at the **base of the same pin**. That way they're joined, and you can measure each point at the pin's tip without touching the BMS.

### 10.1 BMS sense wires (in this order)

| # | Wire | From (BMS) | From (cells) | Post |
|---|---|---|---|---|
| 37–38 | ⚫ | **B−** | Cell 1 **−** | **B−** |
| 39–40 | 🟡 | **B1** | Cell 1 **+** / Cell 2 **−** | **B1** |
| 41–42 | 🟡 | **B2** | Cell 2 **+** / Cell 3 **−** | **B2** |
| 43–44 | 🟠 | **B+** | Cell 3 **+** | **B+** |

> **Measure before soldering:** with the multimeter's black probe on the **−** of cell 1, measure the loose tip of each cell wire. You should read **~0 V** (B−), **~3.7 V** (B1), **~7.4 V** (B2) and **~11.1 V** (B+). If a value doesn't match, that wire goes to a different cell.

> ⚠️ **Order matters:** connect B−, B1, B2 and B+, in that order. If a wire goes to the wrong cell, the BMS gets a voltage it doesn't expect and can be damaged.

Some BMS boards label **B1 as "4.2V"** and **B2 as "8.4V"**: that's the maximum voltage at that point with the battery full.

### 10.2 BMS output

| # | Wire | From | Post |
|---|---|---|---|
| 45 | 🔴 | BMS **P+** | **P+** |
| 46 | ⚫ | BMS **P−** | **P−** |

**✅ Test:** between posts **P+ and P−** you should read the pack voltage (**~11–12.6 V**). If you read **0 V**, the BMS may be "asleep": some start with the output cut off and wake up when the charger is connected for a few seconds (see 10.3).

### 10.3 3S USB-C charger

| # | Wire | From (charger) | Post |
|---|---|---|---|
| 47 | 🔴 | **BAT** (+) | **P+** |
| 48 | ⚫ | **GND** (−) | **P−** |

> **Lesson from the real prototype:** the charger's red wire ended up soldered to the **GND** pad instead of **BAT**. It had to be desoldered and moved. Before soldering, **read the silkscreen of each pad**. The **VIN and GND** pads next to the USB-C connector are the 5 V **input** and **are not used**.

**✅ Charger test (before joining it to P+/P−):** with the USB-C plugged in and the output loose, measure between BAT and GND. It should read **~12.6 V**. If it reads 4.2 V or 8.4 V, the charger is 1S or 2S and won't work.

**✅ Charging test:** plug in the charger's USB-C. The LED turns **red** while charging and **green** when done. With empty cells, a full charge takes several hours.

---

## Stage 11 · Switch, 12 V and VIN

**Switch on O** during this entire stage.

| # | Wire | From | To |
|---|---|---|---|
| 49 | 🟠 | post **P+** | KCD1 switch **pin 1** |
| 50 | 🟠 | switch **pin 2** | **12 V** rail (where VMOT is). On the final board: **J4 +** terminal |
| 51 | ⚫ | post **P−** | **−** rail (GND). On the final board: **J4 −** terminal |
| 52 | 🟠 | Nano **VIN** | **12 V** rail |

```
Cells ─► BMS ─► P+ ──┬── Charger BAT
                     └── KCD1 switch ──► 12 V (J4 +) ──┬── VMOT (A4988)
                                                       └── VIN (Nano)
             ─► P− ──┬── Charger GND
                     └── GND (J4 −) ── Nano and driver GND
```

- Three wires end up on the **P+** post: the BMS's P+, the charger's BAT and the switch wire.
- The **BMS and the charger sit before the switch**. That's why the battery can be charged with the rotator off.
- **Common GND:** just like with the supply, P− is joined to the Nano's and the driver's GND. Without that, the driver doesn't understand the Nano's pulses.

> ⚠️ The 12 V goes to **VIN**, never to **3V3**, **VBUS** or a D/A pin.

**✅ Tests before closing the enclosure:**

| Measure between | Switch | Should read |
|---|---|---|
| P+ and P− | either | ~11–12.6 V |
| J4 + (12 V rail) and J4 − | **I** | ~11–12.6 V |
| J4 + and J4 − | **O** | 0 V |
| Nano VIN and GND | **I** | ~11–12.6 V |

Also check that no bare wire touches another.

### Power on and disconnect the computer

1. With the full program already uploaded (`pio run -e main -t upload`), set the switch to **I**. The motor turns on battery power.
2. **Unplug the computer's USB.** It was only used to upload the program, use the Serial Monitor and power the Nano while you were building. The program stays stored in the ESP32's memory, and the rotator should **keep turning** on the battery.
3. **Switch on O:** both the motor **and** the Nano turn off (display off).

Want to reprogram it? Plug the USB back in. It can stay connected together with the battery, because the Nano picks its power source by itself.

---

## Charging after use

1. Set the switch to **O**. That way the motor doesn't use energy while charging.
2. Plug the USB-C **into the 3S charger, not the Nano**, with a wall charger of **5 V and at least 2 A**. A computer's USB port delivers less current: charging is slower or may cut out.
3. Wait for the LED to turn from **red** to **green** (12.6 V).

| USB-C | What for | When |
|---|---|---|
| **The Nano's** | Upload the program and open the Serial Monitor | Only when programming |
| **The 3S charger's** | Take 5 V and boost it to 12.6 V to charge the battery via P+ / P− | In daily use |

If you mix up the cables nothing serious happens: the Nano doesn't charge the battery and the charger doesn't program the Nano.

---

## Battery troubleshooting

### 0 V between P+ and P−
- The BMS is "asleep": plug in the charger for a few seconds.
- The BMS cut off due to overdischarge: some cell dropped below ~2.5 V. Measure each cell between the posts (B−→B1, B1→B2, B2→B+). Charge the pack.
- There's a cold solder joint on the P− or B− post.

### The charger doesn't charge or the LED doesn't light up
- The red wire is on **GND** instead of **BAT**: that was the real prototype's error.
- The USB-C is on the **input** pads VIN/GND, or the wall charger delivers less than 2 A.
- The charger isn't 3S: measure it without the battery (it should give ~12.6 V).

### The BMS or a cell gets hot
Disconnect everything **immediately**. Check that the sense wires are in order (B−, B1, B2, B+) by measuring each post: ~0 / 3.7 / 7.4 / 11.1 V.

### On battery, the motor runs but the display is off
The **VIN → 12 V rail** wire is missing, or it's on another pin. While the USB was connected, the Nano was powered through it and the fault went unnoticed.

### Unplugging the USB turns everything off
Same as above: the Nano isn't getting 12 V through **VIN**, or the switch is on **O**.

### The runtime is much shorter than ~12 h
- The cells aren't matched: the one with the lowest capacity limits the whole pack.
- The charge was incomplete: wait for the green LED.
- The Vref is too high and the motor draws more than it needs (see [Adjustments](05-adjustments-and-measurements.md#3-set-the-vref)).
