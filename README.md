# Two-stage Miller-compensated CMOS op-amp (65 nm)

An academic analog IC design project exploring a two-stage, Miller-compensated CMOS operational amplifier in TSMC 65 nm technology at a 1.2 V supply. The workflow spans analytical sizing, schematic simulation, physical layout, verification and post-layout characterization.

## Post-layout results (typical corner)

| Metric | Result |
|---|---:|
| Low-frequency gain | 60.5 dB |
| Unity-gain frequency | 966 MHz |
| Phase margin | 62.9° |
| Power consumption | 0.91 mW |
| DRC / LVS | Clean |

## Design approach

- PMOS differential input stage and current-mirror load for single-ended conversion.
- Second gain stage with Miller compensation and a nulling resistor.
- Physical layout and parasitic-aware verification using Cadence Virtuoso and Siemens Calibre.

## Repository contents

- [Full project report](Analog_Project_Full_Report%20%281%29.pdf) — design calculations, simulations and layout documentation.
- [Project presentation](Two-stage%20operational%20amplifier.pptx) — design overview and results.

The results are simulation-based, not measured silicon data. Foundry PDKs and licensed design libraries are not distributed here. See the project report for project contributors and further details.
