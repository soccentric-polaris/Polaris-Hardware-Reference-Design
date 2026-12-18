# Polaris — Electrical Design

Polaris rev-A: RZ/G2L SMARC 2.1 carrier and DIN-rail aluminium enclosure. This folder holds the electrical design: the KiCad project for the 6-layer 190 × 140 mm 1.6 mm thick PCB, with the fabrication, assembly, BOM, 3D and ERC/DRC outputs generated from it. The enclosure is in [Mechanical Design](../Mechanical%20Design/). [Back to overview](../README.md).

![Polaris PCB, 3D view](images/Polaris-pcb.png)

## Board

- Size: 190 × 140 mm, 6 layers, 1.6 mm thick
- Corner radius: 2.0 mm
- Max component height: 20.0 mm top, 3.0 mm bottom
- Mounting holes: 6

The design has 449 parts and 430 nets across 12 schematic sheets.

## Schematic sheets

| # | Sheet | Content |
|---|---|---|
| 8.1 | Power | 24 V input, reverse polarity, eFuse, hold-up, 5 V / 3.3 V / 1.8 V / 1.2 V rails, 24 V I/O feed (89 parts) |
| 8.2 | SMARC | J_SMARC 314-pin MXM 3.0, standoffs, boot/reset/watchdog, carrier EEPROM (49 parts) |
| 8.3 | Ethernet | 2x GbE MDI magjack, CTREF, LED resistors, ESD (12 parts) |
| 8.4 | USB | USB2517I 7-port hub, 3x USB-A, service USB-C, USB2422, FT4232H, FT231XQ (65 parts) |
| 8.5 | Display | PI3WVR648 MIPI switch, SN65DSI84 LVDS, ADV7535 HDMI, J_LVDS, J_PNL, J_HDMI (19 parts) |
| 8.6 | Camera_Audio | J_CAM CSI-2 FPC, I2C_CAM level shifter, TLV320AIC3104 codec, J_AUD (16 parts) |
| 8.7 | Comms | 2x ISOW1044 isolated CAN-FD, 2x ADM2587E isolated RS-485, TRS3253E RS-232 (38 parts) |
| 8.8 | Field_DIO | SPI1 isolators, 74LVC138 field decoder, MAX22190 DI x8, MAX14912 DO x8, field 3.3 V (43 parts) |
| 8.9 | IO-Link | 2x MAX14819A four class-A IO-Link master ports, per-port protection (17 parts) |
| 8.10 | Safety_Monitor | ISO1212 two-channel 24 V diagnostic monitor, test pulses, alarm (11 parts) |
| 8.11 | Analog_Encoder | AD4111 4x current + 4x voltage, LS7366R counter, AM26LV32 RS-422 receiver (27 parts) |
| 8.12 | Wireless_Security_UI | USB Wi-Fi, M.2 LTE + SIM, TPM 2.0, expanders, LEDs, buttons, DIP, J_EXP, J_GATE (63 parts) |

## Bill of materials

| Variant | Line items | Parts placed | Manufacturers |
|---|---|---|---|
| STD | 232 | 425 | 26 |
| FULL | 243 | 443 | 28 |

CSV and XLSX lists are in [`bom/`](bom/). The same data is in `docs/bom-summary.md`.

## Verification

| Check | Result |
|---|---|
| ERC | 0 violations |
| DRC | 0 violations, 24 unconnected items, 0 schematic parity errors |

Full reports are in [`reports/`](reports/). Results are published as reported.

## Folder guide

| Path | Contents |
|---|---|
| `kicad/` | KiCad project: hierarchical schematic, PCB, symbol and footprint libraries, design rules |
| `fab/` | Fabrication data: Gerbers and drill files, IPC-2581, IPC-D-356 netlist, ODB++ |
| `assembly/` | Pick-and-place and test-point lists |
| `bom/` | Bills of materials per variant (CSV, XLSX) and the approved vendor list |
| `3d/` | 3D model (STEP), board outline (DXF) and renders |
| `reports/` | ERC and DRC reports (JSON and text) |
| `docs/` | Schematic, fabrication and assembly PDFs, plus generated overview, BOM and verification summaries |
| `images/` | Images used by this README |
| `interface.yaml` | Electrical-to-mechanical interface contract (identical to the copy in the mechanical folder) |

## Using this as a starting point

This is a complete reference design. To build your own product from it:

1. Open `kicad/Polaris.kicad_pro` in KiCad.
2. Change the board outline, connectors and parts for your product, then update the schematic and layout.
3. Re-run ERC and DRC and regenerate the Gerbers, drill files, BOM and pick-and-place.
4. If the outline, mounting holes or connector positions moved, update `interface.yaml` in both folders (Electrical Design and Mechanical Design), then re-run the enclosure fit check.

The design files are native KiCad and FreeCAD projects, so they can be edited directly. The scripts that generated them are not part of this repository. Re-verify everything before you order boards or tooling.

## Changelog

### rev-A

- Initial release: schematic, routed PCB, fabrication and assembly outputs, and enclosure model.

## License

Copyright 2026 Soccentric. This source describes Open Hardware and is licensed under the CERN-OHL-P v2 (permissive). You may use, modify and distribute it, including commercially, provided the license text and notices are kept. See [LICENSE](../LICENSE) for the full text.
