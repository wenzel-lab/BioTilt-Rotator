# 5 · Adjustments and measurements

[← Uploading the program](04-uploading-the-program.md) · Next: [Troubleshooting →](06-troubleshooting.md)

## 1. Using the multimeter

| I want to measure… | Dial on | Probes | Notes |
|---|---|---|---|
| **Voltage** of the supply or a pin | **V⎓** (V with straight line), 20 V range | black in **COM**, red in **VΩmA** | If you swap them, the reading comes out negative (no harm done) |
| **Resistance** (e.g. coils) | **Ω**, 200 range | same | **Only on unpowered circuits** |
| **Continuity** (are they joined?) | **·)))** (sound symbol) | same | Beeps if there's a connection. Sometimes it shares a position with diode ▶\|: use the SELECT or FUNC button |

- In **Ω** and **continuity**, probe order **doesn't matter**.
- **Never measure ohms on something powered**, like a supply that's on.

### Multimeter reads nothing?
1. Check that the red probe is in **VΩmA** and not in "10A".
2. Touch both probes together in Ω mode: it should read **~0**. If not, replace the battery or check the fuse.
3. Touch the **metal**, not the insulated part of the wire. Motor wires are thin and it's easy to touch only the plastic.
4. To measure DC voltage, use **V⎓**, not **V~** (AC).

---

## 2. Identify the motor coils

With the motor **disconnected** and the multimeter on **Ω (200)**, touch two wires at a time:

| Result | How many times out of 6 | Means |
|---|---|---|
| **≈ 1–5 Ω** (or beeps) | 2 | same coil ✅ |
| **OL / "1"** | 4 | different coils |

- Both coils should read **almost the same** (e.g. 4.8 Ω and 4.8 Ω).
- If it reads a bit more than the label says (e.g. 4.8 Ω vs. 4.25 Ω), that's normal, because the probes add their own resistance. Touch the probes together, see what they read and subtract it.
- **Typical colors** (not always): black + green = one coil, red + blue = the other.

**Extra check:** with everything connected and the supply off, measure directly on the A4988's **1A–1B** and **2A–2B** pins. If it reads OL, a motor wire has a bad contact in the breadboard.

---

## 3. Set the Vref

The Vref sets the **maximum current** the A4988 gives the motor.

### 3.1 Calculate the target Vref
1. Read the motor's **rated current** on its label (e.g. `1.0A`).
2. Aim for **70 %** so it doesn't overheat: 1.0 A × 0.7 = **0.7 A**.
3. Look at the **sense resistors**: two small black rectangles next to the chip, with a code that starts with **R**.

| Code | Formula | Example for 0.7 A |
|---|---|---|
| R100 / R10 | Vref = I × 0.8 | 0.56 V |
| R068 | Vref = I × 0.544 | 0.38 V |
| R050 | Vref = I × 0.4 | 0.28 V |

> **Can't find the code?** A "104" or "103" is **not** the sense resistor (those are 100 kΩ and 10 kΩ). If you can't find it, use the Pololu formula (the most conservative) or start at **0.45 V** for a 1 A motor, and go by temperature.

### 3.2 Measure and adjust
1. Motor **disconnected**, USB connected and 12 V supply **on**.
2. Multimeter on **V⎓ (20 V)**.
3. **Black** probe on any **GND**.
4. **Red** probe touching the **metal of the little screw** of the trimpot, the A4988's miniature potentiometer.
5. Turn the screw **very slowly** with a small screwdriver until you reach the target value.
6. Turn the supply off and connect the motor.

**Tip:** clip the red probe to the screwdriver with an alligator clip so you can measure while turning.

### 3.3 Check with temperature
After 5 minutes running:
- **Chip and motor warm** → good ✅
- **Too hot to touch** → lower the Vref a little.
- **The motor loses strength or steps** → raise the Vref gradually, without exceeding 100 % of the rated current.

### Values used in the prototype
| Motor | Vref | Result |
|---|---|---|
| NEMA 17, 1 A, 4.25 V, 17 N·cm | 0.45 V | turns well, warm |
| Larger NEMA 17 | 0.74 V | chip not heating, 0.21 A at the supply |

---

## 4. Check the real speed

The display shows the speed **the program calculates**. To find out whether the shaft really turns that fast:

1. Stick a piece of tape on the shaft.
2. Set the knob to **60 RPM**.
3. Count the revolutions for **10 seconds**.

| Revolutions in 10 s | What's happening |
|---|---|
| **10** | correct ✅ |
| **~20** | the driver is in full step: MS1 isn't getting 3.3 V |
| **~2.5** | MS1 and MS2 at 3.3 V (1/8 step) |
| **~1.25** | MS1, MS2 and MS3 at 3.3 V (1/16 step) |
| Irregular, with buzzing | losing steps: see [Troubleshooting](06-troubleshooting.md#the-motor-buzzes-and-vibrates) |

---

## 5. Identify the pins of a switch

1. Multimeter in **continuity (·)))**.
2. With the switch on **O**, test each pair of pins. Repeat with the switch on **I**.

| Result | Means |
|---|---|
| Beeps **only on I** | those two pins are the switch ✅ |
| Beeps **always** | they're joined inside: they're the same point |
| Never beeps | probably the pin for the internal light (if it has one) |

A mains switch (for example, `10(4)A 250V~`) works fine for 12 V and 0.2 A. If it has a neon light, it won't light up at 12 V, but the switch still works.

---

## 6. Measure the battery and the power board

Multimeter on **V⎓ (20 V)**, with the black probe on the **−** of cell 1 (post **B−**):

| Point | Should read |
|---|---|
| Post **B1** | ~3.7 V (max. 4.2 V) |
| Post **B2** | ~7.4 V (max. 8.4 V) |
| Post **B+** | ~11.1 V (max. 12.6 V) |
| Each cell separately (B−→B1, B1→B2, B2→B+) | the same on all three (difference < 0.1 V) |
| Charger output (BAT–GND, no battery, USB-C plugged in) | ~12.6 V |
| **P+ → P−** | pack voltage (0 V = BMS asleep or cut off) |
| **Nano VIN → GND** (switch on I) | pack voltage |

Details in [Portable battery](07-portable-battery.md).
