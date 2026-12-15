# Polaris rev-A — Power Budget (EE §6.2)

| Load | Rail | Typ W | Max W | Internal to box? |
|---|---|---|---|---|
| SMARC module | VDD_IN | 3.0 | 6.0 | yes |
| U_5VM loss (90 %) | | 0.3 | 0.67 | yes |
| USB-A x3 (3 x 0.5 A) | 5V_CAR | 0 | 7.5 | no |
| Display harness 5 V | 5V_CAR | 0.5 | 2.5 | no |
| HDMI 5 V | 5V_CAR | 0 | 0.3 | no |
| Encoder 5 V (0.25 A) | 5V_CAR | 0.3 | 1.25 | no |
| M.2 LTE (FULL) | 5V_CAR | 0.3 | 2.5 | yes |
| Wi-Fi/BT (FULL) | 5V_CAR | 0.3 | 2.0 | yes |
| Isolated comms (2x ISOW1044, 2x ADM2587E) | 5V_CAR/3V3 | 0.6 | 2.2 | yes |
| +3V3 buck input | 5V_CAR | 1.2 | 3.7 | yes |
| 5V_CAR output total | | 3.5 | 21.95 | internal 10.4 |
| U_5VC loss (92 %) | | 0.3 | 1.91 | yes |
| Input stage | | 0.1 | 0.3 | yes |
| Field 24V_IO losses | 24V_IO | 1.0 | 5.3 | yes |
| Panel via F_PNL | 24V_PNL | 4.0 | 8.0 | no |
| Input power at J_PWR | | ~12 | 38.8 | |
| Internal dissipation FULL | | | 24.6 | |
| Internal dissipation STD | | | 19.7 | |

Hold-up: C = 4 x 1000 uF -20 % = 3.2 mF; 30.8 W load; E = 1/2 C (V1^2 - 10^2).
At 24 V: 24.7 ms; at 18 V: 11.6 ms; both exceed the 10 ms PS2 requirement.
