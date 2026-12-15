# Polaris rev-A — Requirements Traceability

Product: Polaris rev-A cabinet machine controller, custom SMARC 2.1 carrier for a
production Renesas RZ/G2L (R9A07G044L23) module. Board 190 x 140 mm, 6 layers,
1.6 mm FR4, matte black solder mask, ENIG, aluminium box enclosure IP20.

| ID | Requirement | Source | Verification |
|---|---|---|---|
| R-001 | Production SMARC 2.1.1 carrier for RZ/G2L module with >= 32 GB eMMC, 2 GB DDR4, -40..85 C module rating, SPI1 and GPIO0-11 wired | spec §0, EE D1 | docs/module.md, pinout.yaml, check_pin_map |
| R-002 | JTAG/SWD debug through FT4232H channel C and 10-pin J_JTAGB in lid hatch | spec §0, EE D13 | design.py, check_spi_map / docs/jtag-adapter.md |
| R-003 | Service USB-C -> USB2422 upstream -> SMARC USB0 device + FT4232H; BOOT_SEL DIP / FT override; flash writer over SER3; SD boot | spec §0, EE D4/D13 | design.py, docs/programming.md |
| R-004 | Debug UARTs: FT4232H ch A SER3 console, ch B SER1, ch C JTAG, ch D reset/power/boot overrides | spec §0 | design.py, check_pin_map |
| R-005 | No NVMe (no PCIe on RZ/G2L); microSD on SMARC SDIO and eMMC >= 32 GB on module | spec §0 | design.py, docs/module.md |
| R-006 | Dual Gigabit Ethernet on two RJ45 magjacks (GBE0/GBE1 MDI) | spec §2 | design.py, check_hs |
| R-007 | USB host hub USB2517I: 3x USB-A, Wi-Fi, LTE, touch, FT231XQ RS-485 #2; service USB-C | spec §2, EE D4 | design.py, check_bom |
| R-008 | Display: DSI 4-lane -> PI3WVR648 switch -> SN65DSI84 LVDS J_LVDS and ADV7535 HDMI J_HDMI; panel power J_PNL | spec §2, EE D5 | design.py, docs/display-harness.md |
| R-009 | Camera CSI1 4-lane 22-pin FPC J_CAM FULL variant | spec §2, EE D11 | design.py, check_bom |
| R-010 | CAN-FD x2 isolated (ISOW1044) on J_COM | spec §2, EE D8 | design.py, check_creepage |
| R-011 | SER0 RS-232 DE-9 TRS3253E; SER1/SER3 FT4232H; SER2 RS-485 #1; RS-485 #2 via FT231XQ | spec §2 | design.py, check_bom |
| R-012 | SPI0 J_EXP spidev0.0 CS0 + TPM SLB9672 CS1; SPI1 isolated field SPI + AD4111 + LS7366R | spec §2, EE D6 | design.py, check_spi_map |
| R-013 | I2C_PM carrier EEPROM 0x57 at 1.8 V; I2C_GP expanders/sensor/codec at 1.8 V; I2C_CAM/display bridges | spec §2, EE D18 | design.py, check_i2c |
| R-014 | I2S0 audio codec TLV320AIC3104 to internal 2x3 header J_AUD (DV-2) | spec §2, DV-2 | design.py, check_bom |
| R-015 | SDIO microSD push-push with card detect and WP strap | spec §2 | design.py, check_bom |
| R-016 | GPIO0-11 assignment per interface YAML gpio table | spec §2, EE D9 | check_pin_map |
| R-017 | PWM to J_GATE and J_EXP; encoder input via LS7366R + AM26LV32 | spec §2, DV-3 | design.py, check_bom |
| R-018 | Analog inputs on AD4111: 4x 0-20 mA + 4x +-10 V | spec §2 | design.py, check_bom |
| R-019 | IO-Link master 4 class-A ports using 2x MAX14819A on isolated SPI | spec §3, EE D12 | design.py, check_bom |
| R-020 | Isolated DI x8 (MAX22190) and DO x8 24 V 0.5 A (MAX14912) | spec §3 | design.py, check_bom |
| R-021 | Safety monitor 2-channel diagnostic only, labelled not a safety function (DV-7) | spec §3 | design.py, docs/compliance.md |
| R-022 | Isolated RS-485 x2 (ADM2587E) with switchable termination and failsafe bias | spec §3 | design.py, check_bom |
| R-023 | Watchdog supervisor TPS3431 with SMARC WDT_TIME_OUT# wired-AND into RESET_IN#, kick GPIO2 | spec §2, EE D17 | design.py, check_bom |
| R-024 | TPM 2.0 SLB9672 on SPI0 CS1 1.8 V | spec §3 | design.py, check_bom |
| R-025 | 24 V input 18-32 V with reverse polarity, eFuse OVP 35 V, 10 ms hold-up, separate 5 V rails VDD_IN and +5V_CAR; 24 V I/O feed 6.3 A fuse | spec §3, EE D9 | check_power |
| R-026 | Chassis scheme H1-H4 GND_CHASSIS plated, single logic-GND bond 1 MOhm || 10 nF 2 kV at H1, H5/H6 NPTH | spec §3, EE D14 | design.py, check_placement |
| R-027 | Ambient rating -25..+50 C full load, +60 C at <= 16 W internal dissipation | spec §4, DV-5 | docs/enclosure/thermal.md |
| R-028 | Board 190 x 140 mm 6 layers, SMARC module 82 x 50, 5.0 mm stack, lid boss + 2.0 mm gap pad | spec §4, DV-1 | check_placement, enclosure fit check |
| R-029 | Aluminium box 200 x 146 x 50.6 mm (224 mm over flanges), 2x TS35 clips or wall mount, IP20 with plugs and hatch cover | spec §3, ME §1 | enclosure fit check |
| R-030 | All external ports ESD protected; field I/O TVS protected; conformal coating option | spec §4, EE §6.4 | design.py, docs/compliance.md |
| R-031 | STD and FULL assembly variants: FULL adds USB Wi-Fi/BT, M.2 LTE + SIM, CSI camera | spec §1.2, EE §1.2 | check_bom |
| R-032 | Manufacturing outputs: gerbers, drill, IPC-D-356, IPC-2581, ODB++, pos, BOM CSV/XLSX, schematic/fab/assembly PDF, STEP, DXF | EE §16 | check_outputs, make release |
| R-033 | Mechanical outputs: FCStd, STEP/STL per part, assembly STEP, drawings PDF, BOM, labels, fit-check.txt | ME §11 | check_outputs, enclosure/export.py |
| R-034 | CM and build-house release zips with SHA-256 and READMEs | EE §17, ME §12 | make release |
| R-035 | Traceability records complete: requirements, gates, deviations, value provenance, compliance, datasheets, toolchain, tests, reports | EE §19, ME §13 | check_docs |
