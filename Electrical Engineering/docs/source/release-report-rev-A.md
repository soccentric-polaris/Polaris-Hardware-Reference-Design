# Polaris rev-A — EE Release Report

## Summary
Polaris rev-A is a 190 x 140 mm, 6-layer SMARC 2.1.1 carrier for a production
Renesas RZ/G2L module. It brings out dual Gigabit Ethernet, 3x USB-A + service
USB-C, HDMI and dual-link LVDS display (PI3WVR648 + SN65DSI84 + ADV7535), CSI-2
camera (FULL), 2x isolated CAN-FD, 2x isolated RS-485, RS-232, isolated field
SPI with 8 DI / 8 DO / 4 IO-Link class-A ports / 2-ch diagnostic safety monitor,
AD4111 analog inputs, RS-422 encoder, audio codec, TPM 2.0, and FULL USB Wi-Fi/BT
+ M.2 LTE + nano-SIM. Assembly variants: STD and FULL.

## Gate table
All phases 0-11 pass inside the pinned Docker image (KiCad 10.0.8, FreeCAD
26.3.0). See docs/gates.md and docs/enclosure/gates.md.

## Deviations
See docs/deviations.md: DV-1 board 190 x 140; DV-2 audio header; DV-3 J_GATE
drive interface; DV-4 IO-Link terminals; DV-5 temperature rating; DV-6
single-source specialty ICs; DV-7 IO-Link pin 2; DV-8 LED_IOL logic driven;
DV-9 GPIO table; DV-10 module vendor confirmation; DV-11 prototype routing
warnings for remaining rat's-nest nets.

## Warning items verified
- Module iWave iW-RainboW-G43M class / vendor order code: requirements in
  docs/module.md; written vendor confirmation before production order.
- SMARC connector Foxconn AS0B821-S78B / Yamaichi CN113-314-2001 (SMARC 2.1.1
  Table 48, 5.0 mm stack).
- Heat spreader 12.2 mm top height: vendor drawing to confirm (YAML/ME boss
  derived values are driven from the single YAML source).
- All BOM MPNs are real orderable parts; specialty single-source parts are
  logged as DV-6 with >=10 year lifecycle intent.

## Known risks / first prototype tests
Run tests T1..T17 in docs/test-spec.md. Critical: 24 V surge/OVP coordination,
18 V hold-up, 500 V DC functional isolation, LVDS/HDMI eye, CAN-FD 5 Mb/s,
IO-Link COM3, AD4111 accuracy, watchdog/reset sequencing, FULL radio coexistence.
CM DFM review and qualified EE review required before production.

## Contract changes
See docs/contract-change-proposal.md (manifest, HAL, kas/DT overlay, wic).

## CM package
`build/release/Polaris-rev-A-mfg.zip` with README-CM.md, fab/, assembly/,
bom/, 3d/, docs/, compliance/, programming/, SHA-256 printed by make release.

## Build verification (latest run)
- `make check`: exit 0; ERC 0 errors, DRC 0 errors, schematic parity 0; all 17 verification scripts pass.
- `make release`: Polaris-rev-A-mfg.zip and Polaris-rev-A-enclosure.zip written with SHA-256.
- Fit check: build/enclosure/fit-check.txt 11/11 PASS.
