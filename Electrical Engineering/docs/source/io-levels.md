# Polaris rev-A — IO Voltage and Translator Table

All SMARC 2.1.1 logic pins are 1.8 V. No net joins a 1.8 V SMARC pin to a
device pin whose V_IH exceeds 1.8 V x 0.7, and no carrier pull-up above 1.8 V
is placed on a module net.

| Interface | Module V | Device V | Translator / method |
|---|---|---|---|
| SER0 RS-232 | 1.8 | 1.8 (VL) | TRS3253E direct |
| SER1, SER3 <-> FT4232H | 1.8 | 3.3 | U_LSSVC1 SN74AXC4T774 |
| SER2 RS-485 #1 | 1.8 | 3.3 | U_LS485 SN74AXC4T774 + U_DEINV |
| CAN0/1 | 1.8 | 1.8 VIO | ISOW1044 direct |
| SPI0 TPM | 1.8 | 1.8 | direct |
| SPI0 J_EXP | 1.8 | 3.3 | U_LSEXP1 SN74AXC4T774 |
| SPI1 field | 1.8 | 3.3 | U_LSSPI1 (out), U_LSSPI2 (MISO in), U_LSIN (IRQ in) |
| I2C_PM/GP/LCD | 1.8 | 1.8 | direct, no carrier pull-ups |
| I2C_GP -> J_EXP, I2C_CAM | 1.8 | 3.3 | PCA9306 U_I2CEXP / U_I2CCAM |
| I2S0 | 1.8 | 1.8 | direct to TLV320AIC3104 |
| Straps, buttons, resets | 1.8 | - | open-drain to GND only |
| JTAG | module VTREF 1.8 | 3.3 | U_LSJTAG SN74AXC4T774 |
| GPIO outputs | 1.8 | - | low-Vth FET / photoMOS LED drive |
| J_GATE | 1.8 | 5 | U_LSG1/U_LSG2/U_LSG3 |
