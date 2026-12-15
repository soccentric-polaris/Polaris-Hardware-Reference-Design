# Polaris rev-A — Issues and Resolution Log

| ID | Finding | Resolution | Status |
|---|---|---|---|
| ISS-001 | Interface voltages / 1.8 V logic architecture | EE D3, translator table, docs/io-levels.md | resolved |
| ISS-006 | WDT_TIME_OUT# vs LED_ERR net separation | separate LED_ERR on U_EXP P16, watchdog via U_WDBUF | resolved |
| ISS-007 | Service USB-C topology | USB2422 upstream -> SMARC USB0 + FT4232H | resolved |
| ISS-009 | Heat spreader height/drawing warning | YAML 12.2 documented; vendor drawing to confirm | open warning |
| ISS-010/035 | Three isolated regions + shared GND_ISO | YAML keepouts field x0..95.85 y104..141 and iso x161.49..190 y84..141, 2.0 mm barrier | resolved |
| ISS-011 | Carrier EEPROM on I2C_PM 0x57 1.8 V | U_EEP 24AA32A +1V8_AON | resolved |
| ISS-015 | Field MISO single driver | U_FMISO OE# = CS_FIELD_B | resolved |
| ISS-016 | SPI1 not wired on some modules | Hard module requirement D1, docs/module.md | resolved (vendor confirm open) |
| ISS-018 | IO-Link connectors | pluggable terminals IP20 (DV-4), class A pin 2 omitted (DV-7) | resolved |
| ISS-019/021 | Board size 190 x 140 and front/rear rows | DV-1, YAML board width/height, 1.5 mm min web | resolved |
| ISS-022 | IP20 with plugs and hatch cover fitted | label and enclosure docs | resolved |
| ISS-023 | Chassis bonding H1-H4, H5/H6 NPTH | YAML mounting_holes + single GND bond at H1 | resolved |
| ISS-024 | Ambient rating -25..+50 C / +60 C derated | DV-5, YAML power.rating/label | resolved |
| ISS-025/036 | Enclosure envelope/boss stack in YAML v2 | YAML schema 2, ME asserts derived values | resolved |
| ISS-029 | Hold-up arithmetic at 18 V | 4 x 1000 uF, 11.6 ms at 18 V | resolved |
| ISS-030 | VDD_RTC supercap direct | C_RTC via R_RTC 1k, no diode | resolved |
| ISS-031 | Audio jack omitted | J_AUD internal header (DV-2) | resolved |
| ISS-032 | Gate driver header | J_GATE drive interface (DV-3) | resolved |
| ISS-033 | Single-source specialty ICs | DV-6 lifecycle >=10 y | resolved |
| ISS-037 | Panel supply separate harness | J_PNL 4-pos Micro-Fit with PTC 1.1 A | resolved |
| ISS-039 | GPIO0-11 table | YAML gpio + check_pin_map | resolved |
| ISS-041 | Screw engagement | M3x8 5.8 >= 4.5; M2.5x6 4.0 >= 3.75 | resolved |
| ISS-042 | H3/H4 symmetry | H3/H4 at x4/186 y70 | resolved |
| ISS-051 | SER->SCIF mapping module-specific | docs/module.md table | resolved (vendor table open) |
| ISS-054 | No floating USB power switch channels | U_VBUS1/1B/2 each single channel used | resolved |
| ISS-056 | J_SMARC placement tolerance | 0.05 mm; check_placement | resolved |
| ISS-057 | Overall width including flanges 224 mm | YAML envelope size_with_flanges_x + ME params | resolved |
| ISS-058 | Hatch access to J_JTAGB only | hatch items include J_JTAGB | resolved |
| ISS-067 | Position conventions body centre | YAML schema 2 | resolved |
