# Polaris rev-A — Programming and Service Access

## Interfaces
- J_SVC: service USB-C 2.0 UFP, CC1/CC2 5.1 kOhm Rd. Cable power only
  (+3V3_SVC) powers USB2422 and FT4232H so console works with module off.
- USB2422 upstream: downstream port 1 -> SMARC USB0 (device mode, OTG_ID
  floating), port 2 -> FT4232H.
- FT4232H channels:
  - A: SER3 console (1.8 V via U_LSSVC1)
  - B: SER1 debug (1.8 V via U_LSSVC1)
  - C: JTAG/MPSSE -> U_LSJTAG -> J_JTAGB -> factory-fitted cable to module JTAG
  - D: open-drain overrides power/reset/boot via Q_OV1-4
- BOOT_SEL DIP SW_BOOT to GND only: eMMC boot word `110` = SEL0 low, SEL1 and
  SEL2 open; FORCE_RECOV# position 4 to GND for recovery.
- Renesas Flash Writer over SER3; module vendor tool over JTAG; SD boot and
  SWUpdate A/B supported by OS image.

## Production
1. Program U_FT_EEP with `Polaris-SVC` descriptor through FT4232H.
2. Program U_EEP on I2C_PM 0x57: product, revision, serial, EEEP checksum.
3. Download production image to eMMC via Flash Writer or SD boot, enable
   secure boot/TPM provisioning; program serial/QR label.
4. Remove/do not fit JTAG adapter cable in production units (hatch keeps
   J_JTAGB accessible for service only).
