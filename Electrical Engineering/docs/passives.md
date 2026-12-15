# Polaris rev-A — Mandatory Passives and Straps

| Group | Parts / value | Qty |
|---|---|---|
| USB-C CC | R_SVC_CC1/2 = 5.1 kOhm to GND | 2 |
| USB2517I | R_HUB7_RBIAS 12.0 kOhm, config straps, reset pull-up | 3+ |
| USB2422 | R_HUB2_RBIAS 12.0 kOhm, reset pull-up | 2 |
| FT4232H | R_FT_RST 10k, EEPROM pull-ups, 12 MHz crystal load caps | 6 |
| Crystals | Y_HUB7, Y_HUB2, Y_FT, Y_UART, Y_IOL1/2, Y_ENC load caps | 16 |
| Pull-ups on module nets | none above 1.8 V; SW_REC# 100k, EXP_INT# 10k, TPM_PIRQ# 10k to +1V8_AON | 3 |
| SDIO | R_SD_WP 1k to GND, R_SD_CD 10k to +3V3 | 2 |
| I2C | translator B-side pull-ups only: 2.2 kOhm to +3V3 (I2CEXP, I2CCAM) | 4 |
| GbE LEDs | 68 Ohm series per LED x2 per jack | 4 |
| GbE CTREF | 10 nF bypass per jack x2 | 4 |
| LEDs | series resistors for 8 lid LEDs (1 kOhm) | 8 |
| Boot | BOOT_SEL0-2#, FORCE_RECOV# DIP to GND, no carrier pull-up; 4.7 kOhm override gate resistors | 4 |
| RS-485 | 120 Ohm termination, 680 Ohm bias pair per port | 6 |
| CAN | split termination 2x60 Ohm + 4.7 nF per port | 6 |
| Straps | WP strap R_WP; expander address straps to GND | 6 |
| eFuse/UVLO | OVP divider 100k/3k9, ILIM 15k, dVdT 10 nF, UVLO divider 100k/24k9, buck feedback dividers | 10 |
| USB power switches | R_ILIM 22k per channel | 3 |
| Field SPI | field MISO gate U_FMISO OE# = CS_FIELD_B | 1 |
