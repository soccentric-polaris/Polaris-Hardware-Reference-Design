# Polaris — Mechanical Design

Polaris rev-A: RZ/G2L SMARC 2.1 carrier and DIN-rail aluminium enclosure. This folder holds the mechanical design: the FreeCAD enclosure model with STEP and STL exports, drawings, labels, a mechanical BOM and the board-to-enclosure fit check. The board is in [Electrical Design](../Electrical%20Design/). [Back to overview](../README.md).

![Polaris enclosure, 3D view](images/Polaris-enclosure.png)

## Enclosure

|  |  |
|---|---|
| Overall size | 200.0 x 146.0 x 50.6 mm (X x Y x Z incl. fins) |
| Parts | body, front-plate, hatch-cover, lid, light-pipes, rear-plate |
| Model | Polaris-Enclosure-FULL.FCStd, Polaris-Enclosure.FCStd |

## Mechanical bill of materials

| Part | Qty | Description |
|---|---|---|
| body | 1 | 6063-T5 aluminium extrusion, CNC, clear anodise 10 um |
| lid | 1 | 6063 extrusion / ADC12 die-cast, 15 mm fins, boss |
| front-plate | 1 | 5052-H32 2.0 mm sheet, laser |
| rear-plate | 1 | 5052-H32 2.0 mm sheet, laser |
| hatch-cover | 1 | 5052-H32 1.5 mm sheet |
| light-pipes | 8 | Clear PC rod dia 2.0 mm |
| pem-standoff-m3 | 6 | PEM SO-M3-6 press-in standoff |
| screw-M3x8 | 6 | M3x8 ISO 14580 A2 Torx + serrated washer |
| screw-M2.5x6 | 4 | M2.5x6 ISO 14580 A2 captive |
| gap-pad | 1 | Soft gap pad 78 x 38 x 2.0 mm, >= 3 W/mK |
| antenna-bulkhead | 4 | RP-SMA x2, SMA x2 (FULL) / blank plugs (STD) |
| earth-stud | 1 | M4 earth stud PEM FHS-M4-10 + nut/washer |
| terminal-plug-set | 1 | Phoenix MCDN/MC/MSTBA plug set + blanking plugs |
| front-mating-plugs | 1 | RJ45 x2, USB-A/C, HDMI, DE-9, Micro-Fit, DF19 |
| din-clip-ts35 | 2 | Steel TS35 DIN clip, rated >= 2.5 kg |
| rating-label | 1 | 3M 7871 55 x 22 mm |
| hatch-label | 1 | 3M 7871 46 x 20 mm |

The full list is in [`Polaris-mech-bom.csv`](Polaris-mech-bom.csv).

## Board-to-enclosure fit check

11 of 11 checks pass. Results are published as reported; details and measured values are in [`fit-check.txt`](fit-check.txt).

| # | Check | Result |
|---|---|---|
| 01 | Envelope matches YAML 200 x 146 x 50.6 | PASS |
| 02 | Real PCB STEP imported and placed at PCB datum | PASS |
| 03 | Board on 6 standoffs, module stack 5.0 mm and pad strain windows | PASS |
| 04 | Zero interference PCB / module / thermal pad / purchased vs housing | PASS |
| 05 | All front/rear windows from YAML, webs >= 1.5 mm, opening tops clear | PASS |
| 06 | Light pipes aligned, hatch access + SIM travel, antennas positioned | PASS |
| 07 | Masked bonding faces H1-H4 + end strips, earth stud, H5/H6 not masked | PASS |
| 08 | Screw engagement >= 1.5 x D | PASS |
| 09 | Module on 5.0 mm stack, spreader/boss stack and pad_gap = 1.4 mm | PASS |
| 10 | Rating label 55 x 22, hatch/rear/front legends and IP20 statement | PASS |
| 11 | STD/FULL FCStd, assembly STEP and per-part STEP hashes written | PASS |

## Folder guide

| Path | Contents |
|---|---|
| `*.FCStd` | FreeCAD parametric enclosure model |
| `*.step` | Part and assembly STEP models |
| `*.stl` | Part STL meshes |
| `*mech-bom.csv` | Mechanical bill of materials |
| `drawings/` | 2D drawings of each part and the assembly (PDF) |
| `labels/` | Label and legend artwork (PDF/SVG) |
| `reference/` | The board's STEP model the enclosure was fitted against |
| `fit-check.txt` | Board-to-enclosure fit check results and assumptions |
| `images/` | Images used by this README |
| `interface.yaml` | Electrical-to-mechanical interface contract (identical to the copy in the electrical folder) |

## Drawings

- [`Polaris-assembly-instructions.pdf`](drawings/Polaris-assembly-instructions.pdf)
- [`body.pdf`](drawings/body.pdf)
- [`din-clip.pdf`](drawings/din-clip.pdf)
- [`front-plate.pdf`](drawings/front-plate.pdf)
- [`hatch-cover.pdf`](drawings/hatch-cover.pdf)
- [`lid.pdf`](drawings/lid.pdf)
- [`light-pipes.pdf`](drawings/light-pipes.pdf)
- [`rear-plate.pdf`](drawings/rear-plate.pdf)

## Using this as a starting point

This is a complete reference design. To build your own product from it:

1. Open the `.FCStd` model in FreeCAD, or start from the STEP files in any CAD tool.
2. Change the enclosure to match your board: outline, openings and mounting positions.
3. Replace `reference/*.step` with your own board's STEP export from Electrical Design/3d/ and check the board against the enclosure for interference.
4. Keep `interface.yaml` identical in both folders; it is the contract between them.

The design files are native KiCad and FreeCAD projects, so they can be edited directly. The scripts that generated them are not part of this repository. Re-verify everything before you order boards or tooling.

## Changelog

### rev-A

- Initial release: schematic, routed PCB, fabrication and assembly outputs, and enclosure model.

## License

Copyright 2026 Soccentric. This source describes Open Hardware and is licensed under the CERN-OHL-P v2 (permissive). You may use, modify and distribute it, including commercially, provided the license text and notices are kept. See [LICENSE](../LICENSE) for the full text.
