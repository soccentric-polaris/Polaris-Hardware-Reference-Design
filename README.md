# Polaris-Hardware-Reference-Design

Renesas RZ/G2L SMARC 2.1 carrier board and DIN-rail aluminium enclosure, revision A.

This repository holds the KiCad electrical design, the FreeCAD enclosure and the files made from them: fabrication outputs, bills of materials, drawings and check reports. It is for hardware engineers who want to review, change or build the design. It contains no software.

![Polaris board](Electrical%20Design/images/Polaris-pcb.png)

## Features

- SMARC 2.1 module connector (314 pins); 24 V input (18-32 V)
- 2x Gigabit Ethernet, USB hub, HDMI, LVDS display, audio
- 2 isolated CAN FD, 2 isolated RS-485, RS-232
- 8 digital inputs, 8 digital outputs, 4 IO-Link master ports
- 4 current and 4 voltage analog inputs (AD4111), encoder input, TPM
- Two-channel monitor circuit, for diagnostics only; it is not a safety function
- Two build variants: `STD`, and `FULL`, which adds CSI-2 camera, M.2 LTE with SIM, USB Wi-Fi

## Status

Revision A is a reference design. No built board, bring-up, first-article inspection or certification is recorded in this repository.

Known gaps:

- **The layout is not finished.** The last DRC report lists 24 unconnected items. Do not order boards from the files in `fab/` as they stand.
- **Open values.** 30 values in `interface.yaml` carry a warning sign because they still need to be confirmed.
- **Reports list errors only.** ERC and DRC warnings are not included.

## Design data

| Item | Value |
|---|---|
| Board | 6-layer, 190 x 140 mm, 1.6 mm thick |
| Schematic | 12 sheets, 449 parts, 430 nets |
| BOM `STD`, lines / placed parts | 232 / 425 |
| BOM `FULL`, lines / placed parts | 243 / 443 |
| ERC | 0 violations |
| DRC | 0 violations, 24 unconnected items |
| Enclosure | 200.0 x 146.0 x 50.6 mm with fins |
| Fit check | 11 of 11 checks pass |
| Design ambient range | -25 to +50 C (not tested) |

The ERC and DRC reports were made with KiCad 10.0.8 on 2026-12-16.

## Requirements

- KiCad 10 for the schematic and board; older versions cannot open these files
- FreeCAD for the enclosure. The models were saved with a 26.3 development build, so an older release may not open them correctly
- Any STEP, STL or PDF viewer if you only want to look

## Quick start

```bash
git clone https://github.com/soccentric-polaris/Polaris-Hardware-Reference-Design.git
cd Polaris-Hardware-Reference-Design
```

Then open these files:

| To see | Open |
|---|---|
| Schematic and board | [`kicad/Polaris.kicad_pro`](Electrical%20Design/kicad/Polaris.kicad_pro) in KiCad |
| Schematic without KiCad | [`docs/schematic.pdf`](Electrical%20Design/docs/schematic.pdf) |
| Enclosure | [`Polaris-Enclosure.FCStd`](Mechanical%20Design/Polaris-Enclosure.FCStd) in FreeCAD |
| Enclosure, `FULL` variant | [`Polaris-Enclosure-FULL.FCStd`](Mechanical%20Design/Polaris-Enclosure-FULL.FCStd) in FreeCAD |
| Board and enclosure together | [`Polaris-assembly.step`](Mechanical%20Design/Polaris-assembly.step) |

## Outputs

Paths are inside `Electrical Design/`:

| Output | Path |
|---|---|
| Gerber and drill files | `fab/gerbers/`, `fab/drill/` |
| Other fabrication formats | `fab/Polaris.ipc2581.xml`, `fab/Polaris-odb.zip` |
| Electrical test netlist | `fab/Polaris.ipc356` |
| Pick-and-place, test points | `assembly/pos.csv`, `assembly/testpoints.csv` |
| Bills of materials | `bom/Polaris-rev-A-bom-STD.csv`, `bom/Polaris-rev-A-bom-FULL.csv` (also `.xlsx`) |
| Approved vendors | `bom/avl.csv` |
| Fabrication and assembly drawings | `docs/fab-drawing.pdf`, `docs/assembly-top.pdf`, `docs/assembly-bottom.pdf` |
| 3D model and outline | `3d/Polaris.step`, `3d/Polaris-outline.dxf` |
| Check reports | `reports/erc.rpt`, `reports/drc.rpt` (also `.json`) |

In `Mechanical Design/`, each enclosure part has a STEP and an STL file. The parts list is `Polaris-mech-bom.csv`, the drawings are in `drawings/` and the label artwork is in `labels/`.

## Changing the design

The board and the enclosure share one contract, `interface.yaml`, with the outline, holes, connectors and heights. A copy sits in each design folder, and the two must stay identical.

1. Change the schematic or board in KiCad, and run ERC and DRC again.
2. Update both `interface.yaml` copies if anything mechanical moved.
3. Export the board STEP and copy it to `Mechanical Design/reference/`.
4. Update the enclosure and check the fit again.
5. Export the fabrication files, BOMs and drawings again.

The scripts that generated the outputs and ran the fit check are not in this repository.

## Checks

There are no automated tests. The recorded checks are:

- [ERC report](Electrical%20Design/reports/erc.rpt) and [DRC report](Electrical%20Design/reports/drc.rpt)
- [Electrical verification](Electrical%20Design/docs/verification.md): summary of the ERC, DRC and fit-check results
- [Fit check](Mechanical%20Design/fit-check.txt): board against enclosure

## Repository layout

| Path | Contents |
|---|---|
| `Electrical Design/kicad/` | KiCad project, symbol library, pinout and placement data |
| `Electrical Design/fab/`, `assembly/`, `bom/`, `3d/` | Manufacturing outputs |
| `Electrical Design/docs/`, `reports/` | Schematic PDF, drawings, verification notes, ERC and DRC reports |
| `Mechanical Design/` | FreeCAD model, part files, drawings, labels and fit check |
| `docs/` | Overview, getting started, system diagram |

## How it fits

![How Polaris-Hardware-Reference-Design fits in](docs/diagrams/system.drawio.svg)

It is the board and enclosure for the Polaris platform. No code or configuration link to another repository was confirmed, so it is unconnected in the diagram.

## Documentation

- [Electrical design](Electrical%20Design/README.md) and [electrical overview](Electrical%20Design/docs/overview.md)
- [Mechanical design](Mechanical%20Design/README.md)
- [BOM summary](Electrical%20Design/docs/bom-summary.md)
- [Overview](docs/overview.md), [getting started](docs/getting-started.md) and [changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md).

## License

Dual licensed: CERN-OHL-P-2.0 ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
