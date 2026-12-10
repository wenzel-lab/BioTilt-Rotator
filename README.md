# BioTilt-Rotator
Compact, incubator-compatible tube rotator for microbiology. Inclined rotation keeps cultures mixed without inverting open tubes. Gentle, continuous motion supports growth and aeration with minimal disturbance. Open-source design for easy fabrication and customization.

## Try the wiring simulator online

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/wenzel-lab/BioTilt-Rotator?quickstart=1)

Click the button, then **Create codespace**. After ~1–2 minutes the simulator opens in a new browser tab (Spanish, port 8765). For the English version, open the **Ports** tab and click the globe icon next to port 8766. Details in [`simulation/`](simulation/README.md).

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
