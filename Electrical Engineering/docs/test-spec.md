# Polaris rev-A — Test Specification

No destructive step on a unit that must ship.

| # | Test | Limit / expected |
|---|---|---|
| T1 | Supply 18/24/32 V; reverse polarity (<=100 mA, <=30 V); OVP 34 V no trip, 36 V trip; dV/dt <=1 V/ms; rails | Pass |
| T2 | Boot vendor BSP + carrier DT overlay from eMMC and SD; console on FT ch A | Pass |
| T3 | ETH1/ETH2 iperf >= 900 Mb/s; PTP SDP pulse on J_EXP | Pass |
| T4 | USB-A x3, hub ports, FT channels, USB gadget through J_SVC hub | Pass |
| T5 | LVDS 10" panel dual-link 1280x800 + USB touch over 1.0 m harness; HDMI 1080p60; switch both ways | Pass |
| T6 | CAN-FD x2 2 Mb/s and 5 Mb/s, RS-485 x2 115200, RS-232 full handshake; termination fitted/removed | Pass |
| T7 | DI/DO; IO-Link 4 ports COM2/COM3, L+ 200 mA limit trip | Pass |
| T8 | AI 0/4/12/20 mA +-0.1 % FS, +-10 V +-0.05 % FS, open-wire; encoder 1 MHz + index | Pass |
| T9 | Safety monitor both channels, test-pulse fault raises SAFE_ALARM | Pass |
| T10 | FULL: Wi-Fi/BT, LTE attach, camera capture; TPM; audio loopback | Pass |
| T11 | Hold-up: 24 V and 18 V interrupt 10 ms at full load, no reset; watchdog stop kick -> reset; WD_EN low no reset | Pass |
| T12 | Rail and level matrix: VDD_IN ripple <= 50 mV pk-pk; rails per EE 6.1; all 1.8 V nets <= 1.8 V +0.1 V at module | Pass |
| T13 | Isolation 500 V DC 60 s between 0V_IO, GND_ISO and logic GND (1 mA limit, module removed) | No breakdown |
| T14 | Carrier EEPROM program + verify I2C_PM 0x57 | Read-back equal |
| T15 | USB-C CC/Rd 5.1 kOhm, OTG_ID floating, module enumerates as gadget behind hub | Pass |
| T16 | SD card writable, card detect, UHS-I if module supports | Pass |
| T17 | Conformal-coat keep-outs masked (UV lamp visual) | Pass |
