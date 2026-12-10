# 6 · Troubleshooting

[← Adjustments and measurements](05-adjustments-and-measurements.md) · [Back to start](../README.md) · Next: [Portable battery →](07-portable-battery.md)

All of these problems came up while building the real prototype.

---

### The motor buzzes and vibrates
It's **losing steps**.

1. **Bad contact on a motor wire** (the most common cause). With the supply off, measure Ω directly on the A4988 pins: **1A–1B** and **2A–2B** should read the coil's ohms (≈ 4–5 Ω). If either reads OL, reseat that wire in the breadboard.
2. **Crossed coils:** the two wires of a coil must go to the same pair (1A/1B or 2A/2B). If they're split between pairs, the motor only vibrates.
3. **Too little current:** raise the Vref gradually (e.g. from 0.45 V to 0.50 V).
4. **Too fast:** try 20 RPM. If it turns well there, lower `MAX_RPM` or raise the Vref.

### The motor doesn't move or make any noise
- Is the supply on and the switch on **I**? Measure 12 V between VMOT and GND.
- Are **RST and SLP** jumpered together and at 3.3 V?
- **VDD** at 3.3 V and **common GND** between the Nano, the driver and the supply?
- Is **EN** connected to D4? If it's at 3.3 V, the driver stays off.
- Is the right program uploaded? Open the Serial Monitor and read the messages.

### The display says 60 but the motor goes much slower (or faster)
The **MS1/MS2/MS3** pins don't match `MICROSTEPS` in the code. Count the revolutions in 10 s and compare with the table in [Adjustments: real speed](05-adjustments-and-measurements.md#4-check-the-real-speed). Check that **only MS1** goes to 3.3 V.

### The motor slows down and speeds up on its own, regularly
If it slows down and speeds up **always at the same points of the revolution**, it's a program feature, not a fault (for example, the "slow points" version of the original prototype). This firmware turns continuously.

If instead it **slows down irregularly**, see "The motor buzzes and vibrates".

### The motor changes speed on its own
Pin **A0 is floating**: the potentiometer's wiper wire is missing or has a bad contact.

### The knob works backwards
Swap the wires on the potentiometer's **outer** legs (3.3 V ↔ GND).

### The display doesn't show the minus sign (only 3 dashes instead of 4)
**Digit 1** doesn't light up. Check the wire of the **DIG1** common (display pin 12) → **D13**. That was exactly the real prototype's error.

### A whole digit doesn't light up
Check its common: DIG1 → D13, DIG2 → A1, DIG3 → A2, DIG4 → A3. The **step 3** program lights an `8.` on each digit at startup, which helps find the faulty one.

### A segment doesn't light up on any digit (or the numbers look strange)
Check that segment and its resistor. If the numbers look "swapped" (a 2 that looks like a 5), two segments are swapped. Compare with the pin table in [Assembly: stage 7](03-step-by-step-assembly.md#stage-7--display).

### The display is very dim
Use **470 Ω** resistors instead of 1 kΩ. Don't go below 330 Ω if the commons go directly to the Nano's pins.

### The driver or the motor gets very hot
Lower the Vref. A warm or fairly warm motor (up to ~50–60 °C, bearable to the touch) is normal. Put a heatsink on the A4988 chip if it doesn't have one.

### The multimeter reads nothing
See [Adjustments: using the multimeter](05-adjustments-and-measurements.md#multimeter-reads-nothing).

### Problems with the battery, the BMS or the charger
See [Portable battery: troubleshooting](07-portable-battery.md#battery-troubleshooting).

### The motor turns one revolution one way and then the other, nonstop
The **step 1** program is uploaded, which does exactly that. Upload the full program: `pio run -e main -t upload`.

### I can't upload the program
See [Uploading the program: upload problems](04-uploading-the-program.md#upload-problems).
