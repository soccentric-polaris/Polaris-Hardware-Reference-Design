# Polaris rev-A — Org Contract Change Proposal

The following changes to org contracts are proposed (EE §1.4); the carrier
design does not edit those repositories.

1. `Polaris-Configuration/board-manifests/polaris.json`
   - `board_name` -> "Polaris rev-A (SMARC RZ/G2L)"
   - `ttySC0` console = SER3, `ttySC1` = SER1, `ttySC2` = SER2 RS-232; SER->SCIF
     mapping is module-specific and recorded in `docs/module.md`.
   - GPIO manifest lines: 20/22/24 map to the module vendor's SMARC GPIO0/1/6
     ports instead of RZ/G2L P2_4/P2_6/P3_0. Carrier mapping: GPIO0=LED_SYS,
     GPIO1=CAN0_TERM, GPIO6=SW_REC#.
   - Add `eth1`, `wwan0` (FULL), `gpio-can1-term`; RS-485 #1 = SER2,
     RS-485 #2 = carrier FT231XQ (/dev/ttyUSB*); TPM = SLB9672 on SPI0 CS1.
   - `settings_schema app:mcu-stm32` -> RZ/G2L Cortex-M33 RPMsg flag.
2. `Polaris-HAL/src/platform_polaris_rzg2l.h`
   - Memory constants 2 GB DDR4 16-bit (no 4/8 GB, no USB 3, no NVMe).
3. `Polaris-OS/kas/boards/*.yaml` and `meta-polaris/wic/sdimage-rzg2l.wks`
   - Module vendor BSP machine + carrier DT overlay; >= 32 GB eMMC wic.
4. `docs/smarc-pin-usage.md` is delivered by EE for the overlay author.
