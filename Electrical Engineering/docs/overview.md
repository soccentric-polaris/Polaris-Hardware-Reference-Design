# Polaris rev-A

Product: Polaris  
Revision: A

## Board

- Size: 190.0 x 140.0 mm, 6 layers, 1.6 mm
- Corner radius: 2.0 mm
- Max component height: 20.0 mm top, 3.0 mm bottom
- Mounting holes: 6
- Edge connectors: 10
- LEDs: 0

## Design

- Parts: 449 (ALL, FULL variants)
- Nets: 430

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
