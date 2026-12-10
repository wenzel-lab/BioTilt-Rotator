# 3 · Step-by-step assembly

[← Key concepts](02-concepts.md) · Next: [Uploading the program →](04-uploading-the-program.md)

The assembly is divided into **stages**, and each one ends with a **test**. Don't move on to the next stage until the test works: that way, if something fails, you know the problem is in the last thing you connected.

> **Golden rule:** always connect and disconnect wires with the **12 V supply off**. The USB can stay connected while you wire the 3.3 V side, but unplug it if you're not sure.

**Suggested colors:** 🔴 red = 3.3 V · ⚫ black = GND · 🟠 orange = 12 V · 🟡 yellow = STEP · 🔵 blue = DIR · 🟢 green = EN and segments · 🟣 purple = A0 and display commons.

---

## Stage 0 · Preparation

1. Insert the **Nano ESP32** into the breadboard **straddling the center channel**: one row of pins on each side. That way each pin gets its own column.
2. Insert the **A4988** also **straddling the channel**, in another area of the breadboard.
3. Find the pins you'll use on the silkscreen (the printed letters):

| Nano ESP32 | | A4988 (row 1) | | A4988 (row 2) |
|---|---|---|---|---|
| 3V3, GND | | EN, MS1, MS2, MS3 | | VMOT, GND |
| D2 – D13 | | RST, SLP | | 2B, 2A, 1A, 1B |
| A0 – A3 | | STEP, DIR | | VDD, GND |

> **A4988 orientation:** some modules have the trimpot on a different side. Always go by the letters printed on the board, not by position.

---

## Stage 1 · 3.3 V power

| # | Wire | From | To |
|---|---|---|---|
| 1 | 🔴 | Nano **3V3** | top **+** rail |
| 2 | ⚫ | Nano **GND** | top **−** rail |
| 3 | ⚫ | top **−** rail | bottom **−** rail |

From now on, the top + rail is the **3.3 V rail** and the − rails are **GND**.

**✅ Test:** plug in the USB. With the multimeter on **V⎓ (20 V)**, black probe on the − rail and red probe on the top + rail, you should read **~3.3 V**.

---

## Stage 2 · A4988 driver: logic side

| # | Wire | From | To | Why |
|---|---|---|---|---|
| 4 | 🔴 | A4988 **VDD** | **3.3 V** rail | powers the driver's logic |
| 5 | ⚫ | A4988 **GND** (the one next to VDD) | **−** rail | common GND |
| 6 | 🔴 | A4988 **RST** | A4988 **SLP** | jumper: both are "active low" |
| 7 | 🔴 | A4988 **SLP** | **3.3 V** rail | keep the driver awake |
| 8 | 🔴 | A4988 **MS1** | **3.3 V** rail | half step |

**MS2 and MS3 stay unconnected.** See [Microstepping](02-concepts.md#microstepping).

> ⚠️ **VDD goes to 3.3 V, never to 12 V.**

---

## Stage 3 · Control signals

| # | Wire | From (Nano) | To (A4988) | What it carries |
|---|---|---|---|---|
| 9 | 🟡 | **D2** | **STEP** | pulses: 1 pulse = 1 microstep |
| 10 | 🔵 | **D3** | **DIR** | direction: HIGH = clockwise |
| 11 | 🟢 | **D4** | **EN** | LOW = driver on |

---

## Stage 4 · Power (12 V)

**Supply off** during this entire stage.

| # | Wire | From | To |
|---|---|---|---|
| — | 100 µF capacitor | **+** leg to the **VMOT** column | **−** leg (white stripe) to the column of the **GND** next to VMOT |
| 12 | ⚫ | supply **−** | bottom **−** rail |
| 13 | 🟠 | A4988 **VMOT** | bottom **+** rail (from now on, the **12 V rail**) |
| 14 | ⚫ | A4988 **GND** (next to VMOT) | bottom **−** rail |
| 15 | 🔴 | supply **+** | **switch** → **12 V** rail |

### How the switch goes in
The switch goes **in series** on the supply's + wire:

```
Supply +  ──►  [free column]  ◄──  switch pin 1
                                        │
                                    [switch]
                                        │
12 V rail  ◄──────────────────────  switch pin 2

Supply −  ──►  − rail  (no switch)
```

To find which pins to use, measure with the multimeter in continuity mode (·))) ): the pair that **beeps only on "I"** is the switch. If two pins always beep, they're joined inside and are the same point. See [Adjustments: switch](05-adjustments-and-measurements.md#5-identify-the-pins-of-a-switch).

> ⚠️ **Never** connect anything from the 3.3 V side (Nano, VDD, potentiometer, display) to the 12 V rail.

**✅ Test:** turn the supply on at **12 V**, with the switch on **I**. Measure between VMOT and GND: **~12 V**. With the switch on **O**: **0 V**. Turn the supply off.

---

## Stage 5 · Motor

### 5.1 Identify the coils
With the motor **disconnected** and the multimeter on **Ω (200)**, measure between pairs of wires:

- **≈ 2–5 Ω** → the two wires belong to the **same coil**.
- **OL / "1"** → they belong to different coils.

Of the 6 possible combinations, only **2** read low ohms, and between them they use all 4 wires. Both coils should read almost the same. Details in [Adjustments](05-adjustments-and-measurements.md#2-identify-the-motor-coils).

### 5.2 Set the Vref (with the motor disconnected)
Before connecting the motor, set the driver's current limit. See [Set the Vref](05-adjustments-and-measurements.md#3-set-the-vref). If in doubt, **0.45 V** is a safe starting point for a 1 A motor with any board.

### 5.3 Connect the motor (supply off)

| # | From | To |
|---|---|---|
| 16–17 | coil A (both wires) | A4988 **1A** and **1B** |
| 18–19 | coil B (both wires) | A4988 **2A** and **2B** |

> ⚠️ **Never connect or disconnect the motor with the supply on.**

**✅ Test:** upload the **step 1** program (`pio run -e step1 -t upload`, see [Uploading the program](04-uploading-the-program.md)) and turn the supply on. The motor should make **1 revolution per second** in one direction, wait 1 s, make another revolution in the other direction and repeat.

- **Turns the opposite way from what you expected** → no problem. If you want, swap the two wires of **one** coil (with the supply off).
- **Buzzes or vibrates without turning** → see [Troubleshooting](06-troubleshooting.md#the-motor-buzzes-and-vibrates).

---

## Stage 6 · Potentiometer

| # | Wire | From (potentiometer) | To |
|---|---|---|---|
| 20 | ⚫ | **left** leg | **−** rail |
| 21 | 🔴 | **right** leg | **3.3 V** rail (not 12 V!) |
| 22 | 🟣 | **middle** leg (wiper) | Nano **A0** |

If turning the knob increases the speed toward the opposite side from what you expected, swap the wires of the left and right legs.

**✅ Test:** upload **step 2** (`pio run -e step2 -t upload`) and open the Serial Monitor (`pio device monitor`). The A0 reading should go from **~0** to **~4095** across the knob's range, and the motor should go from −60 to +60 RPM, stopping at the center.

---

## Stage 7 · Display

### 7.1 Locate the display pins
For 12-pin displays (5641AS, 3461AS): look at it **from the front, with the decimal points at the bottom**.

```
   12  11  10   9   8   7      ← top pins
  ┌──────────────────────┐
  │  8.   8.   8.   8.   │
  │ DIG1 DIG2 DIG3 DIG4  │
  └──────────────────────┘
    1   2   3   4   5   6      ← bottom pins
```

| Display pin | Signal | Goes to Nano pin | | Display pin | Signal | Goes to Nano pin |
|---|---|---|---|---|---|---|
| 11 | a | **D5** (with resistor) | | **12** | **DIG1** | **D13** |
| 7 | b | **D6** (with resistor) | | 9 | DIG2 | **A1** |
| 4 | c | **D7** (with resistor) | | 8 | DIG3 | **A2** |
| 2 | d | **D8** (with resistor) | | 6 | DIG4 | **A3** |
| 1 | e | **D9** (with resistor) | | | | |
| 10 | f | **D10** (with resistor) | | | | |
| 5 | g | **D11** (with resistor) | | | | |
| 3 | dp | **D12** (with resistor) | | | | |

### 7.2 Connect
- **Segments (wires 23 to 30):** each one goes through a **1 kΩ resistor** (or 470 Ω for more brightness). A convenient way: the resistor joins the Nano pin's column to a free column, and the wire to the display leaves from there.
- **Commons (wires 31 to 34):** go directly, without a resistor.

> **Lesson from the real prototype:** the **DIG1** wire (pin 12 → D13) was misplaced. The display showed only 3 dashes (`---` instead of `----`) and never the minus sign. Positive numbers looked fine, so the error went unnoticed until negative speeds were tested.

**✅ Test:** upload **step 3** (`pio run -e step3 -t upload`). At startup, each digit shows `8.` for half a second, from left to right. If a digit doesn't light up, check its common. If a segment is missing on every digit, check that segment. Afterwards, the display shows the speed set by the knob.

---

## Stage 8 · All together

Upload the full program: `pio run -e main -t upload`.

**✅ Final tests:**

1. **Knob at center** → the motor stops and the display shows `----`.
2. **Knob to the right** → accelerates for ~3 s up to `60.0`.
3. **Knob to the left** → brakes, stops and accelerates the other way. The display shows `-60.0`, with the minus sign.
4. **Real speed:** at 60 RPM, stick a piece of tape on the shaft and count **10 revolutions in 10 seconds**. If you count about 20, MS1 isn't at 3.3 V. If you count fewer than 10, check MS2 and MS3, or the motor is losing steps.
5. **Temperature:** after 5 minutes, the A4988 chip and the motor should be **warm**. If they're too hot to touch, lower the Vref.
6. **Switch:** on **O**, the motor goes slack. The display stays on because the Nano is powered by the USB.

🎉 **Done!** If something didn't work, check [Troubleshooting](06-troubleshooting.md).

---

## Stages 9 to 11 · Portable version

To make the rotator run without the bench supply or the computer, continue with [Portable battery](07-portable-battery.md): 3S 18650 pack, BMS and USB-C charger on a perfboard, switch on P+, the Nano's VIN to 12 V and, at the end, unplugging the computer's USB.
