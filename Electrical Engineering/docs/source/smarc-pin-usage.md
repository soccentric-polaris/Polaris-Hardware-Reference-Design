# Polaris rev-A — SMARC 2.1.1 Pin Usage

The full 314-pin accounting is generated in `build/kicad/pinout.yaml`
(`smarc_pins` rows, one per pin with net or NC reason) from
`hardware/pinouts.py` and `hardware/design.py`. Unused pins are left open per
SMARC 2.1.1 §3.25.1.

| SMARC signal group | Carrier use | Module V | Device V / translator |
|---|---|---|---|
| GBE0_MDI0-3 +-, CTREF, SDP | J_ETH1 magjack, SDP to J_EXP | analog / 3.3 V LED | direct, LEDs via 68 Ohm |
| GBE1_MDI0-3 +-, CTREF, SDP | J_ETH2 magjack | analog | direct |
| USB0 D+/D-, VBUS_DET | USB2422 downstream port 1 (device mode) | 3.3/5 V analog | direct, OTG_ID NC |
| USB1 D+/D- | USB2517I upstream | analog | direct |
| DSI0 CLK/D0-D3 +- | PI3WVR648 switch, SN65DSI84, ADV7535 | 1.8 V | direct |
| CSI1 CK/D0-D3 +-, CAM_MCK | J_CAM 22-pin FPC (FULL) | 1.8 V | direct |
| I2C_PM | U_EEP 0x57 only | 1.8 V | direct, module pull-ups |
| I2C_GP | U_EXP 0x20, U_EXP2 0x22, U_TMP 0x48, U_CODEC 0x18, J_EXP via PCA9306 | 1.8 V | direct / PCA9306 to 3.3 V |
| I2C_CAM0 / I2C_LCD | camera 3.3 V via PCA9306; LVDS/HDMI bridges 1.8 V | 1.8 V | direct / PCA9306 |
| SER0 | RS-232 TRS3253E VL=1.8 V | 1.8 V | direct |
| SER1, SER3 | FT4232H ch B/A | 1.8 V | U_LSSVC1 SN74AXC4T774 |
| SER2 | RS-485 #1 + U_DEINV | 1.8 V | U_LS485 SN74AXC4T774 |
| CAN0/CAN1 TX/RX | ISOW1044 x2 | 1.8 V | direct VIO 1.8 V |
| SPI0 CS0/CK/DIN/DO | J_EXP (spidev0.0) | 1.8 V | U_LSEXP1 to 3.3 V |
| SPI0 CS1 | TPM SLB9672 | 1.8 V | direct |
| SPI1 CS0/CS1/CK/IO0/IO1 | field isolator + AD4111/LS7366R | 1.8 V | U_LSSPI1/2, U_LSIN |
| I2S0 + AUDIO_MCK | TLV320AIC3104 codec | 1.8 V | direct |
| SDIO CK/CMD/D0-D3/CD/WP/PWR_EN | microSD J_SD, U_SDSW | 3.3 V / 1.8 V switch | direct |
| GPIO0-11 | YAML gpio table | 1.8 V | open-drain/FET/translators |
| BOOT_SEL0-2#, FORCE_RECOV# | SW_BOOT DIP to GND + FT overrides | 1.8 V | open-drain only |
| POWER_BTN#, RESET_IN# | buttons/FT/U_SUP | 1.8 V | open-drain to GND |
| RESET_OUT#, CARRIER_PWR_ON | U_LSRST/U_RSTAND, U_3V3 EN | 1.8 V | SN74AXC1T45 / direct |
| WDT_TIME_OUT# | U_WDBUF -> RESET_IN# + U_EXP2 | 1.8 V | open-drain buffer |
| VDD_IN / VDD_RTC | 5 V module power / supercap C_RTC via R_RTC | | |
| Left open | PCIe, SATA, USB SS, HDMI/DP/eDP native, BATLOW#, SLEEP#, LID#, CARRIER_STBY# | | listed in pinout.yaml NC reasons |
