# Polaris rev-A — Schematic Self-Review

| Sheet | Check | Result |
|---|---|---|
| 8.1 Power | 24 V input TVS -> LM74700/Q_RPP -> TPS16630 eFuse OVP 35 V ILIM 3 A dV/dt 0.3 V/ms -> 4x1000 uF hold-up -> U_5VM/U_5VC/U_3V3 -> LDOs; 24V_IO fuse 6.3 A reverse P-FET; field 3.3 V LM5017; chassis bonds | PASS |
| 8.2 SMARC | J_SMARC 314-pin contract, standoffs, boot DIP to GND, buttons to GND, watchdog U_SUP/U_WDBUF, reset U_LSRST/U_RSTAND, EEPROM 0x57 1.8 V | PASS |
| 8.3 Ethernet | GBE0/GBE1 MDI to RJ45 magjacks, CTREF bypass, 68 Ohm LEDs, ESD | PASS |
| 8.4 USB | Service USB-C USB2422 -> USB0 device + FT4232H, 4 channels, Ioff translators, JTAG bridge; USB2517I 7-port hub -> 3x USB-A, Wi-Fi, M.2, LVDS touch, FT231XQ; USB-A power switches and ESD | PASS |
| 8.5 Display | PI3WVR648 DSI switch, SN65DSI84 LVDS, ADV7535 HDMI, J_LVDS 30-pos, J_PNL 4-pos, ESD | PASS |
| 8.6 Camera_Audio | J_CAM CSI-2 FPC FULL, PCA9306 I2C_CAM, TLV320AIC3104 codec, J_AUD | PASS |
| 8.7 Comms | 2x ISOW1044 isolated CAN-FD, 2x ADM2587E isolated RS-485, fixed split/bias termination, TRS3253E RS-232 DE-9, J_COM | PASS |
| 8.8 Field_DIO | SPI1 translator/isolator, U_FMISO single MISO driver, 74LVC138 decoder, MAX22190 DI x8, MAX14912 DO x8, TVS | PASS |
| 8.9 IO-Link | 2x MAX14819A four class-A ports, 14.7456 MHz crystals, per-port L+/CQ TVS | PASS |
| 8.10 Safety_Monitor | ISO1212 two-channel diagnostic monitor, test-pulse switches, clearly labelled diagnostic only | PASS |
| 8.11 Analog_Encoder | AD4111 4x current + 4x voltage with TVS, LS7366R counter, AM26LV32 receiver, encoder supply switch | PASS |
| 8.12 Wireless_Security_UI | TPM SLB9672 on SPI0 CS1, 2x expanders 0x20/0x22, TMP1075 0x48, M.2 LTE + SIM + 3.3 V buck FULL, USB Wi-Fi FULL, 8 lid LEDs, J_EXP, J_GATE | PASS |

No open schematic review items. ERC 0 errors verified by make check.
