# Polaris rev-A — Datasheets and Verified MPNs

Every BOM row has a real orderable MPN and manufacturer in hardware/design.py.
The pinout database in hardware/pinouts.py records the source document for
each active device. Items marked warning in the EE pack were checked against
the vendor datasheet / standard before use.

| Part | MPN | Manufacturer | Function | Source / note |
|---|---|---|---|---|
| Module | iWave iW-RainboW-G43M class (vendor to confirm) | iWave / Renesas RZ/G2L | SMARC 2.1.1 module >=32 GB eMMC, 2 GB DDR4 | SMARC 2.1.1, module manual (docs/module.md) |
| J_SMARC | AS0B821-S78B; alt CN113-314-2001 | Foxconn / Yamaichi | 314-pin MXM 3.0, 5.0 mm stack | SMARC 2.1.1 Table 48 |
| U_EF | TPS16630RGER | TI | 60 V eFuse, OVP/ILIM/dVdt | TPS16630 datasheet |
| U_RPP | LM74700QDBVRQ1 | TI | ideal diode controller | LM74700-Q1 datasheet |
| Q_RPP | BSC093N06LS5 | Infineon | 60 V N-FET | datasheet |
| C_HOLD1-4 | EEU-FR1H102 | Panasonic | 1000 uF 50 V hold-up | datasheet |
| U_5VM | LMR33640ADDAR | TI | 5 V 4 A buck (VDD_IN) | LMR33640 datasheet |
| U_5VC | LM61460AASRJRR | TI | 5 V 6 A buck (+5V_CAR) | LM61460 datasheet |
| U_3V3 | TPS62827DMQR | TI | 3.3 V 4 A buck | TPS62827 datasheet |
| U_1V8/U_1V8A/U_1V2/U_3V3SVC | TLV755xxPDBVR | TI | 0.5 A LDOs | TLV755 datasheet |
| U_HUB7 | USB2517I-JZX | Microchip | 7-port USB 2.0 hub | USB2517I datasheet |
| U_HUB2 | USB2422T-I/MJ | Microchip | 2-port USB hub | USB2422 datasheet |
| U_FT | FT4232HQ-REEL | FTDI | quad UART/MPSSE | FT4232HQ datasheet |
| U_UART | FT231XQ-R | FTDI | USB-UART RS-485 #2 | FT231XQ datasheet |
| U_MSW | PI3WVR648GEEX | Diodes | 4-lane MIPI switch | datasheet (DV-6) |
| U_LVDS | SN65DSI84ZQER | TI | DSI to LVDS | SN65DSI84 datasheet |
| U_HDMI | ADV7535 | ADI | DSI to HDMI | ADV7535 datasheet |
| U_CAN1/2 | ISOW1044DFMR | TI | isolated CAN-FD + DC-DC | ISOW1044 datasheet |
| U_4851/2 | ADM2587EBRWZ | ADI | isolated RS-485 + DC-DC | ADM2587E datasheet |
| U_232 | TRS3253EIRSMR | TI | 3TX/5RX RS-232 1.8 V | TRS3253E datasheet |
| U_ISOF1/2 | ISO7760DWR / ISO7730DWR | TI | field SPI isolators | ISO7760/ISO7730 datasheets |
| U_DI | MAX22190ATJ+ | ADI | 8-ch DI serializer | MAX22190 datasheet |
| U_DO | MAX14912AFM+ | ADI | 8-ch high-side switch | MAX14912 datasheet |
| U_IOL1/2 | MAX14819AATM+ | ADI | dual IO-Link master | MAX14819A datasheet |
| U_SAFE | ISO1212DBQR | TI | 2-ch isolated 24 V input | ISO1212 datasheet |
| U_AI | AD4111BCPZ | ADI | 24-bit ADC current+voltage | AD4111 datasheet |
| U_ENC | LS7366R-TS | LSI | 32-bit quadrature counter | LS7366R datasheet |
| U_ENCRX | AM26LV32EIDR | TI | quad RS-422 receiver | AM26LV32E datasheet |
| U_CODEC | TLV320AIC3104IRHBR | TI | stereo audio codec | TLV320AIC3104 datasheet |
| U_TPM | SLB9672VU20FW1512XTMA1 | Infineon | TPM 2.0 | SLB9672 datasheet |
| U_EEP | 24AA32AFT-I/OT | Microchip | carrier ID EEPROM 0x57 | 24AA32A datasheet |
| U_SUP | TPS3431SDRBR | TI | window watchdog | TPS3431 datasheet |
| J_ETH1/2 | 7499111447 | Wurth | RJ45 magjack 1:1 | SMARC DG Table 7 |
| J_USBA1/2 | 61400826021 / 614004134726 | Wurth | dual/single USB-A | datasheet |
| J_HDMI | 685119134923 | Wurth | HDMI-A | datasheet |
| J_LVDS | DF19G-30S-1H(55) | Hirose | 30-pos display harness | datasheet |
| J_PNL | 43045-0412 | Molex | 4-pos Micro-Fit 3.0 | datasheet |
| J_SVC | USB4105-GF-A | GCT | USB-C 2.0 receptacle | datasheet |
| J_SD | 104031-0811 | Molex | microSD push-push | datasheet |
| J_232 | L717SDE09PA4CH4F | Amphenol | DE-9 male DTE | datasheet |
| J_DIDO/J_IOL/J_COM | MCDN 1,5/10-G1-3,5 / 6-G1-3,5 | Phoenix Contact | double-level headers | datasheet |
| J_PWR | MSTBA 2,5/3-G-5,08 | Phoenix Contact | 24 V logic input | datasheet |
| J_SAFE | MC 1,5/6-G-3,5 | Phoenix Contact | safety monitor header | datasheet |
| J_AIENC | MCDN 1,5/10-G1-3,5 | Phoenix Contact | AI/encoder header | datasheet |
