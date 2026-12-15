# Polaris rev-A — Value Provenance

| Part / parameter | Value | Source | Note |
|---|---|---|---|
| Board outline | 190.0 x 140.0 mm | spec/interface.yaml board width/height (DV-1) | EE/ME single source |
| Board thickness / layers | 1.6 mm +-0.16 mm, 6 layers | interface.yaml board.thickness/layers | stackup L1/L2 GND/L3 signal/L4 power/L5 GND/L6 |
| J_SMARC location | (111.0, 37.0), 80.0 x 6.0 body, 7.8 mm height | interface.yaml smarc_module.connector + internal_parts | +-0.05 mm placement |
| Module stack height | 5.0 mm | interface.yaml smarc_module.connector.stack_height | SMARC 2.1.1 Table 48 |
| Module outline / holes | x 70..152, y 40..90; holes (74,46),(148,46),(74,79),(148,79) | interface.yaml smarc_module | 82 x 50 module |
| Heat spreader top | 12.2 mm above PCB top | interface.yaml smarc_module.heat_spreader | vendor drawing pending |
| Gap pad | 2.0 mm, 30 % nominal strain, 15-50 % RSS window | interface.yaml enclosure_reference.thermal_pad | >= 3 W/mK |
| Lid boss height | 8.4 mm | derived: 22.0 - 12.2 - (1 - 0.30) x 2.0 | ME §4 |
| Enclosure envelope | 200.0 x 146.0 x 50.6 mm, 224.0 over flanges | interface.yaml enclosure_reference.envelope | derived asserted in params |
| Hold-up capacitors | 4 x 1000 uF 50 V (Panasonic EEU-FR1H102) | EE §5.1, §6.1 | 10 ms at 18 V at full load |
| eFuse OVP / ILIM / dV/dt | 35.0 V / 3.0 A / 0.3 V/ms | EE §6.1, TPS16630 datasheet | TPS16630RGER |
| VDD_IN / +5V_CAR | 5.0 V / 5.0 V | EE §6.1 | 1.2 A / 4.39 A max loads |
| +3V3 / +1V8 / +1V2 / +1V8_AON | 3.3 / 1.8 / 1.2 / 1.8 V | EE §6.1 | LDOs TLV755xx |
| 24V_IO fuse | 6.3 A time-lag, 4.92 A load = 78 % | EE §5.1, §6.1 | Littelfuse 0451006.MRL |
| Internal dissipation FULL / STD | 24.6 W / 19.7 W | EE §6.2, ME §8 | EE-verified arithmetic |
| Enclosure conductance | 0.85 W/K minimum (no back-panel credit) | ME §8 | lid fins 0.53 + body 0.32 |
| Ambient rating | -25..+50 C full, +60 C at <=16 W | EE D15, ME §8 | label and YAML power.label |
| Mounting screw engagement | M3x8: 8 - 1.6 - 0.6 = 5.8 >= 1.5 x D = 4.5 mm | interface.yaml mounting_hole_screw | PEM SO-M3-6 |
| Hatch screw engagement | M2.5x6 captive: 4.0 >= 3.75 mm | interface.yaml service_hatch | 5.0 mm tapped boss |
| USB-C CC resistors | 5.1 kOhm Rd | EE §5.3, USB-C spec | R_SVC_CC1/2 |
| Feedback dividers | 5VM 100k/24k9 (1.0 V ref -> 5.016 V); 5VC 100k/24k9 -> 5.016 V; 3V3 100k/22k1 (0.6 V -> 3.314 V); FLD 100k/59k0 (1.225 V -> 3.301 V); M2 100k/32k4 (0.8 V -> 3.269 V) | vendor feedback references, check_power.py | all within tolerance |
| SMARC GPIO table | GPIO0-11 per interface.yaml gpio | EE D9, ISS-039 | check_pin_map.py |
