# 2 · Key concepts

[← Materials](01-materials.md) · Next: [Step-by-step assembly →](03-step-by-step-assembly.md)

Everything you need to understand this project, in the order it comes up. No need to memorize it: come back here whenever the guide or the code mentions a concept.

---

## Basic electricity

### Voltage
The "pressure" that pushes the current. It's measured in **volts (V)**, and always **between two points**. When we say a pin is "at 3.3 V", we mean "3.3 V above GND".

### Current
How much electricity flows through a wire each second. It's measured in **amperes (A)** or milliamperes (mA; 1 A = 1000 mA). The component needs it, and the supply delivers whatever the component draws.

### Resistance
How much something opposes the flow of current. It's measured in **ohms (Ω)**. A motor coil has very little (~2–5 Ω), a 1 kΩ (1000 Ω) resistor much more.

### Ohm's law
It relates all three: **V = I × R**. Examples from this project:

- **Why the motor needs a driver:** a 4 Ω coil with 12 V applied directly would let I = 12 / 4 = **3 A** through. That heats up and damages the motor quickly. The driver limits that current.
- **Resistor for a display segment:** the pin gives 3.3 V and a red LED "uses" ~1.8 V. With 1 kΩ: I = (3.3 − 1.8) / 1000 = **1.5 mA** per segment, which is safe for the pin.

### GND (ground)
The **0 V** point: the reference all voltages are measured from, and the return path for the current.

### Common GND
All parts that send signals to each other must **share the same GND**. In this project, the − of the 12 V supply, the driver's GND and the Nano's GND are joined. Without that, a "HIGH" from the Nano means nothing to the driver (like two people measuring heights from different floors), and the motor doesn't move or moves badly.

### Closed circuit
Current needs a **round-trip** path: it leaves the supply's +, passes through the component and returns to the −. If it's broken at any point, nothing flows.

### Short circuit
Joining + directly to − with nothing in between. The current shoots up and something burns (a wire, the supply or a component). On a breadboard it happens easily if a wire lands on the wrong rail.

---

## The breadboard

A board for building circuits **without soldering**. Inside, metal strips join groups of holes:

```
  + + + + + + + + + + + +    ← + rail (the whole length is joined)
  − − − − − − − − − − − −    ← − rail
  a ● ● ● ● ● ● ● ● ● ● ●
  b ● ● ● ● ● ● ● ● ● ● ●    each COLUMN of 5 (a–e) is joined
  c ● ● ● ● ● ● ● ● ● ● ●
  d ● ● ● ● ● ● ● ● ● ● ●
  e ● ● ● ● ● ● ● ● ● ● ●
    ─────── channel ─────    the channel separates the top half from the bottom
  f ● ● ● ● ● ● ● ● ● ● ●
  ...                        each column of 5 (f–j) is joined
```

- The **top and bottom rails are not joined**: you have to connect them with a wire.
- On some long breadboards, the rails are **split in the middle** (you can tell because the red or blue line is interrupted).

---

## Arduino Nano ESP32

### Microcontroller
A tiny computer on a chip that runs **a single program**, over and over, from the moment it gets power.

### 3.3 V logic
The Nano ESP32 pins work with **3.3 V = HIGH** and **0 V = LOW**. **They don't tolerate 5 V**: a pin that gets more than 3.3 V can be permanently damaged.

### Digital pin (GPIO)
A pin that the program can:
- **set** HIGH or LOW (output, `pinMode(pin, OUTPUT)` + `digitalWrite(pin, HIGH)`), or
- **read** whether there's HIGH or LOW outside (input, `digitalRead(pin)`).

### Floating pin
An input pin that isn't connected to anything. It picks up noise like an antenna and its reading changes randomly. That's why, if the potentiometer wire is missing, the motor changes speed on its own.

### setup() and loop()
- `setup()` runs **once** at power-up or when you press RESET. Pins are configured there.
- `loop()` repeats **forever**, thousands of times per second.

### Non-blocking program
`delay(1000)` freezes the whole program for 1 second: meanwhile it doesn't read the knob or refresh the display. Instead, `micros()` and `millis()` tell how much time has passed since the board was powered. Comparing "now − last time" lets you ask *"is it time yet?"* without stopping:

```cpp
if (micros() - lastChange >= halfPeriod) {
  lastChange = micros();
  // ... do the task
}
```

That's how `main.cpp` moves the motor, reads the knob and refreshes the display "at the same time".

---

## Stepper motor

### Steps
A stepper motor doesn't spin freely: it advances in precise **little jumps**. A typical NEMA 17 does **200 steps per revolution** (1.8° each).

### Coils
Inside it has **2 coils** (wound copper wire), and each coil has 2 wires, so the motor has 4 wires in total. Energizing the coils in sequence moves the shaft one step. With the multimeter on Ω, two wires from the **same coil** read a few ohms, and two from different coils read **OL** (open).

### Holding torque
With the coils energized, the motor **holds its position** even when stopped, and resists if you try to turn it by hand. That's why it warms up a bit even when not turning, which is normal.

### Losing steps
If the motor receives pulses faster than it can follow, or has too little current, **it skips steps**: it buzzes, vibrates and moves jerkily. The acceleration ramp and a properly set Vref prevent this.

---

## A4988 driver

### What it's for
The Nano delivers very little current per pin (about 20 mA) and the motor needs about 1 A. The driver acts as the middleman: it receives **pulses** from the Nano and delivers the supply's current to the coils.

### Two power inputs
- **VDD**: the driver's "brain", at **3.3 V** (from the Nano).
- **VMOT**: motor power, between **8 and 35 V** (12 V here).

### STEP, DIR and EN
| Pin | Signal type | What it does |
|---|---|---|
| **STEP** | pulses | Each LOW → HIGH rise advances the motor one (micro)step |
| **DIR** | fixed level | HIGH = one direction, LOW = the other |
| **EN** | fixed level, *active low* | LOW = coils on, HIGH = motor free |

### Active low
Some pins do their job when they're **LOW** instead of HIGH. That's the case for the A4988's **EN**, **RESET** and **SLEEP**. That's why RESET and SLEEP are kept HIGH, so the driver stays awake, and EN LOW, so it's on.

### Microstepping
The A4988 can split each step into smaller parts for smoother rotation. It's selected with the MS1, MS2 and MS3 pins:

| MS1 | MS2 | MS3 | Mode | Pulses per revolution |
|---|---|---|---|---|
| — | — | — | full step | 200 |
| **3.3 V** | — | — | **1/2 step (this project)** | **400** |
| 3.3 V | 3.3 V | — | 1/8 step | 1600 |
| 3.3 V | 3.3 V | 3.3 V | 1/16 step | 3200 |

(— = unconnected.) The firmware **must know** which mode you wired: `const int MICROSTEPS = 2;`. If they don't match, the real speed isn't the one the display shows.

### Chopper driver and current limit
The A4988 doesn't pass the 12 V straight to the motor: it **switches** the current on and off thousands of times per second so it never exceeds a limit. That's why a motor labeled "4.25 V" works fine with a 12 V supply. And that's why the supply shows less current (~0.2 A) than what flows through the coils: the driver works like a converter.

### Vref and trimpot
The current limit is set by turning the **trimpot**, the little screw on the A4988's miniature potentiometer. The voltage measured between that screw and GND is called **Vref**:

| Board | Sense resistors | Maximum current |
|---|---|---|
| Generic (red) | R100 (0.1 Ω) | I ≈ Vref / 0.8 |
| Pololu | R068 (0.068 Ω) | I ≈ Vref / 0.544 |

The sense resistors are two small black rectangles next to the chip, with a code that **starts with R** (R100, R068, R050). A code like "104" is a different resistor (100 kΩ), not the sense one. The full procedure is in [Adjustments](05-adjustments-and-measurements.md#3-set-the-vref).

### VMOT capacitor
The motor generates voltage spikes when the current in its coils changes. A **100 µF** capacitor between VMOT and GND, next to the driver, absorbs them. It's electrolytic, so it's polarized: the leg marked **−** goes to GND.

---

## Potentiometer and ADC

### Potentiometer and voltage divider
A resistor with a middle leg (the **wiper**) that slides as you turn the knob. With 3.3 V on one end and GND on the other, the wiper outputs an intermediate voltage: 0 V at one end, 1.65 V at the center and 3.3 V at the other.

### ADC (analog-to-digital converter)
`analogRead(A0)` measures a voltage and turns it into a number. With **12-bit** resolution, the number goes from **0** (0 V) to **4095** (3.3 V), because 2¹² − 1 = 4095.

### Rule of three (mapping)
To go from reading to RPM:

```cpp
float fraction = reading / 4095.0;                   // 0.0 to 1.0
float rpm = -60.0 + fraction * (60.0 - (-60.0));     // -60 to +60
```

### Noise, hysteresis and dead zone
- **Noise:** even if nobody touches the knob, the reading "dances" a few units.
- **Hysteresis:** the firmware ignores changes smaller than 40 units, so it doesn't react to noise.
- **Dead zone:** near the center, any speed below 1 RPM is treated as 0. That makes it easy to stop the motor.

---

## 7-segment display

### Segments
Each digit is 7 bar-shaped LEDs (**a** to **g**) plus a dot (**dp**):

```
   aaa
  f   b
   ggg
  e   c
   ddd  dp
```

### LED
A diode that emits light. It lets current through **in one direction only** and burns out if too much flows: it always goes with a series resistor.

### Common cathode
In each digit, the 8 LEDs share their negative leg: the **common**. A segment lights up if its pin is **HIGH** and its digit's common is **LOW**.

### Multiplexing
The 4 digits share the same 8 segment wires. The trick is to light **one digit at a time**, 2 ms each: the eye can't see the switching (**persistence of vision**) and all 4 seem lit together. This uses 12 pins instead of 32.

---

## Serial communication

The Nano and the computer send each other text over the USB cable, character by character. Both must use the same speed: **115200 baud**. With the Serial Monitor you can read what the program prints (`Serial.println(...)`) and send it commands: type `30` + Enter to go to 30 RPM.

---

## Acceleration ramp

A stepper motor can't jump from 0 to 60 RPM at once, because it loses steps. Also, the tubes would be shaken abruptly. The firmware changes the speed **gradually**: 20 RPM per second, so going from 0 to 60 takes 3 seconds. To reverse direction, the speed drops to 0 and only then rises in the other direction.
