# 4 · Uploading the program

[← Step-by-step assembly](03-step-by-step-assembly.md) · Next: [Adjustments and measurements →](05-adjustments-and-measurements.md)

## Install the tools (once)

1. Install **[Visual Studio Code](https://code.visualstudio.com/)**.
2. In VS Code, open the **Extensions** tab (the squares icon), search for **PlatformIO IDE** and install it. The first time takes a few minutes, because it downloads the compilers.
3. Download this repository: green **Code → Download ZIP** button, or `git clone`.
4. In VS Code: **File → Open Folder…** and choose the **`english/firmware`** folder (the one that contains `platformio.ini`).

## The 4 programs

| Environment | File | What it does | When to use it |
|---|---|---|---|
| `step1` | `src/steps/step1_motor.cpp` | One revolution in each direction, repeated | Stage 5: test the motor |
| `step2` | `src/steps/step2_potentiometer.cpp` | The knob controls the speed | Stage 6: test the potentiometer |
| `step3` | `src/steps/step3_display.cpp` | Shows the knob on the display, no motor | Stage 7: test the display |
| `main` | `src/main.cpp` | Everything together, with ramp and commands | Stage 8 and normal use |

## Build and upload

Connect the Nano via USB and open the PlatformIO terminal (ant icon → **Miscellaneous → PlatformIO Core CLI**). The `pio` command is available there:

```sh
pio run -e step1 -t upload       # replace "step1" with the environment you want
```

Or use the PlatformIO toolbar (at the bottom of VS Code): choose the environment and click the **→ (Upload)** arrow.

**What happens when uploading:**
1. **Build:** the C++ code is translated into instructions the microcontroller understands. If there's a typo, it shows up here.
2. **Upload:** the result is sent to the Nano over USB and stored in its memory. The Nano runs it every time it powers up, even if you disconnect it from the computer.

If it ends with `[SUCCESS]`, it's ready.

## See what the Nano says (Serial Monitor)

```sh
pio device monitor
```

It shows the program's messages (for example `New speed requested: 30.0 RPM`). With the main program, you can type a number and Enter to change the speed. To exit: `Ctrl + C`.

## Change settings

In `src/main.cpp`, section **2. SETTINGS** has the values you can change without touching the rest:

| Constant | Default | What it changes |
|---|---|---|
| `MICROSTEPS` | `2` | Must match MS1/MS2/MS3 (see [Microstepping](02-concepts.md#microstepping)) |
| `MIN_RPM`, `MAX_RPM` | `-60`, `60` | Knob range. For a tube rotator, 0 to 30 RPM gives more precision |
| `DEAD_ZONE_RPM` | `1.0` | How wide the "stopped" zone is at the knob's center |
| `ACCELERATION_RPM_PER_SECOND` | `20` | How fast it accelerates and brakes |
| `DISPLAY_COMMON_ANODE` | `false` | Set it to `true` if your display is common anode |

After changing something, upload again with `pio run -e main -t upload`.

## Upload problems

| Symptom | What to try |
|---|---|
| `No device found` / can't find the port | Try another USB cable (some only charge). Close the Serial Monitor if it's open. |
| Stuck on `Connecting...` | Press the Nano's RESET button **twice quickly** to put it in upload mode and try again. |
| Build error | Read the first line with `error:`: it gives the file and line. It's usually a missing `;` or brace `}`. |
