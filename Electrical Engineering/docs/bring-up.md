# Polaris rev-A — Bring-Up

1. Inspect assembly; verify no shorts on 24V, VIN_EF, VDD_IN, +5V_CAR, +3V3,
   +1V8, +1V2, +1V8_AON, +3V3_SVC, +3V3_FLD, 24V_IO.
2. Connect 24 V current-limited bench supply to J_PWR (18-32 V). Verify
   +1V8_AON before CARRIER_PWR_ON. Fit SMARC module; module asserts
   CARRIER_PWR_ON; measure +3V3, +1V8, +1V2, VDD_IN.
3. Connect service USB-C J_SVC. PC sees USB2422 hub with SMARC device + FT4232H.
   Install FTDI VCP/FTC drivers; channels: A = SER3 console, B = SER1, C =
   JTAG/MPSSE, D = reset/power/boot override.
4. Set BOOT_SEL DIP to eMMC boot word 110 (SEL0 low, SEL1/2 open). Power on;
   console on FT channel A at module console baud (see docs/module.md).
5. Program carrier EEPROM via I2C_PM 0x57 with product/revision/serial/EEEP.
6. Ethernet: link on J_ETH1/J_ETH2; USB: J_USBA1/2; display: J_LVDS or
   J_HDMI; audio J_AUD; microSD J_SD.
7. Test watchdog: enable WD_EN, stop WDT_KICK, verify reset; WD_EN low = no reset.
8. Field I/O: apply 24 V to J_DIDO 24V_IO; verify DI LEDs/state, DO outputs,
   IO-Link ports, safety diagnostic monitor, analog and encoder channels.
9. Record results in docs/test-spec.md T1..T17.
