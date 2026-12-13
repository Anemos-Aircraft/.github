# Anemos Aircraft

**Anemos Aircraft** is a student aircraft design team at Selçuk University in Konya, Türkiye. We design, build, and flight-test **ANY1**, an electric fixed-wing tilt-tricopter VTOL UAV that takes off vertically without a runway and cruises on its wing.

## ANY1 — Key Specifications (G0 Design Freeze)

| Parameter | Value |
|---|---|
| Layout | Tilt-tricopter VTOL, V-tail on carbon boom (`Ø25 mm`), fixed tricycle landing gear (`G`) |
| Wingspan / Area / Length | `2.944 m` (`0.589 m²`, `AR 14.70`, `SD7062`) / `1.562 m` length |
| Take-off mass / MTOW | `8.14 kg` (2 nodes) / `8.32 kg` (4 nodes) on `12S3P`; limit `≤ 10.0 kg` (`İHA1 / M1`) |
| Speeds | Cruise `19.0 m/s` TAS, Stall `≤ 15.0 m/s` CAS, `V_H ≥ 26.0 m/s` TAS, `V_NE = 28.0 m/s` CAS |
| Endurance | `80–88 min` cruise on `12S3P` (`≥ 60 min` req.); `≥ 120 min` on `12S4P` (`ANY1-M`) |
| Propulsion & Battery | `3 × T-Motor V505 KV260`, `17″` CF props, `12S3P Molicel P50B` (`15 000 mAh`, `628.56 Wh` min) |
| Flight control & Avionics | `ArduPilot` (`Pixhawk 6C`), `Raspberry Pi 5`, CAN bus, `LoRa 869.4–869.65 MHz`, `Remote ID` |
| Mission & Payload | Swappable CG bay (`≤ 1.0 kg`): LWIR thermal (`Tiny1-C`) + RGB hotspot mapping, LoRa crew alerts, VTOL drop of sentinel nodes (`≤ 120 g`, `≥ 48 h`) |
| Operating envelope | Wind `≤ 13 m/s`, elevation `≤ 1 500 m`, `−10…+40 °C`, `IP53`, `≤ 15 min` tool-free setup |
| Goal | `TEKNOFEST 2027` (`Uluslararası İHA — Serbest Görev`) |

*Figures reflect the G0 design-freeze baseline (December 2026) and are subject to confirmation in ground and flight testing.*

## Team

| Area | What we do |
|---|---|
| Structures | CAD, composite airframe, `TM-2` tilt mechanism, fixed tricycle landing gear |
| Aerodynamics and Strength | AVL, VSPAERO, loads, Ansys, flutter, composite layups |
| Avionics and Software | Power distribution, CAN bus, ArduPilot, SITL, Raspberry Pi 5, hotspot detection, LoRa |
| Pilot and Flight Test | Propulsion & mechanism test rigs, ground and flight tests, safety |
| Manufacturing | Tooling, composite layup, assembly, repairs |

We are looking for teammates and partners: [anemosaircraft.com](https://anemosaircraft.com) · [team@anemosaircraft.com](mailto:team@anemosaircraft.com)

## Public Repositories

- [`anemos-aircraft-any1-public`](https://github.com/Anemos-Aircraft/anemos-aircraft-any1-public) — ANY1 tilt-tricopter VTOL UAV overview and technical specifications.
- [`anemosworks`](https://github.com/Anemos-Aircraft/anemosworks) — AnemosWorks: AI CAD automation engine & MCP server for SOLIDWORKS and Autodesk Fusion (docs, validation and releases).
- [`brand-public`](https://github.com/Anemos-Aircraft/brand-public) — Public brand kit (brandbook, logos, colors, fonts, wallpapers) and press kit.

**Website:** [anemosaircraft.com](https://anemosaircraft.com)
