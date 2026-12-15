# Polaris rev-A — SMARC RZ/G2L Module Requirements

## Module selection
Production SMARC 2.1.1 module based on Renesas RZ/G2L (R9A07G044L23):
- 2x Cortex-A55 @ 1.2 GHz, Cortex-M33 @ 200 MHz, Mali-G31, H.264 1080p
- 2 GB DDR4 (16-bit), >= 32 GB eMMC, QSPI boot
- -40..85 C module rating, product longevity >= 10 years
- Reference: iWave iW-RainboW-G43M class; vendor order code to be confirmed
  before production order (spec warning).

## Hard requirements to confirm in writing with vendor
- SMARC pin table shows SPI1 wired to P54-P58 with CS0/CS1 usable as SPI chip
  selects (SMARC 2.1.1 Table 2 marks SPI1 "Should"; module without SPI1 is not
  accepted).
- GPIO0-GPIO11 wired to the SMARC edge, with SoC port mapping table.
- SER0-SER3 wired, with SER->SCIF mapping table (console = SER3).
- SDIO I/O voltage switching support and UHS-I signalling.
- Heat spreader drawing: 82 x 42 mm outline, top height 12.2 mm above carrier
  PCB top (5.0 + 1.2 + 6.0) - replace YAML value if vendor drawing differs.
- Module JTAG connector position and VTREF voltage; factory adapter cable to
  J_JTAGB in the lid service hatch.
- USB0 OTG/device mode with OTG_ID floating; no PCIe (RZ/G2L has none).
- CARRIER_STBY# not used (S3 not supported); OS must never request standby.

## SER -> SCIF mapping (vendor table placeholder)
| SMARC | Signal | Linux device | Use |
|---|---|---|---|
| SER0 | TX/RX/RTS#/CTS# | ttySC2 | RS-232 DE-9 (TRS3253E) |
| SER1 | TX/RX | ttySC1 | FT4232H ch B |
| SER2 | TX/RX/RTS#/CTS# | ttySC0? | RS-485 #1 (DE = NOT RTS#) |
| SER3 | TX/RX | console | FT4232H ch A console |

The final mapping is the vendor module manual table; all docs and the OS
device tree overlay quote this table.
