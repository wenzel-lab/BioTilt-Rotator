# BioTilt-Rotator
Compact, incubator-compatible tube rotator for microbiology. Inclined rotation keeps cultures mixed without inverting open tubes. Gentle, continuous motion supports growth and aeration with minimal disturbance. Open-source design for easy fabrication and customization.

## Try the wiring simulator online

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/wenzel-lab/BioTilt-Rotator?quickstart=1)

1. Click the button above, then **Create codespace** (sign in to GitHub if asked).
2. **Wait 3–5 minutes the first time** (about 1 minute on later visits). An online VS Code opens and installs the compiler; you can follow the progress in the **TERMINAL** panel at the bottom.
3. Open the **PORTS** tab, next to TERMINAL at the bottom of the window.
4. Hover over the port you want and click the **globe icon 🌐** (*Open in Browser*):
   - **8765** → simulator in **Spanish**
   - **8766** → simulator in **English**

   If the ports are not listed yet, wait a little longer: they appear when the simulator has started.
5. When you are done, stop the codespace at [github.com/codespaces](https://github.com/codespaces) → **⋯** → **Stop codespace**. It also stops by itself after 30 minutes of inactivity. To come back later, open the same page and resume your codespace instead of creating a new one.

**If nothing appears in PORTS after ~5 minutes**, start it by hand in the TERMINAL:
```sh
cd /workspaces/BioTilt-Rotator/simulation && python3 simulador/server.py
```
and then click the globe next to 8765 in PORTS.

Codespaces uses the free monthly hours of the GitHub account that opens it.

More about the simulator in [`simulation/`](simulation/README.md).

## Repository layout

| Folder | Contents |
|---|---|
| [`hardware/`](hardware/README.md) | Bill of materials, wiring, assembly manual, diagrams |
| [`software/`](software/README.md) | ESP32 firmware (PlatformIO) |
| [`documents/`](documents/README.md) | Datasheets, validation experiments, user guide |
| [`references/`](references/README.md) | Commercial devices and literature on rotation speed and its effect on cultures |
| [`replicate/`](replicate/README.md) | Step-by-step build guide: materials, wiring, firmware, adjustments, troubleshooting and portable battery (Spanish + [English](replicate/english/README.md)) |
| [`simulation/`](simulation/README.md) | Guided wiring simulator that runs locally in the browser (Spanish + [English](simulation/english/README.md)) |

## Quick facts (prototype)

- Arduino Nano ESP32 + A4988 + NEMA 17 stepper
- 0–60 rpm, both directions, set with a potentiometer or over serial
- 4-digit 7-segment display showing rpm
- Power supply: under design
