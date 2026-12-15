# Polaris rev-A — Enclosure Release Report

## Summary
Aluminium controller box: 6063-T5 U-extrusion Body (base 3.0, walls 3.0,
flanges 12.0), extruded/die-cast Lid with 15 mm fins and 8.4 mm boss, 2.0 mm
5052 FrontPlate/RearPlate, 1.5 mm HatchCover, 8 clear PC light pipes, 4 antenna
bulkheads, M4 earth stud. Overall size 200.0 x 146.0 x 50.6 mm (224.0 mm over
flanges). Mass estimate: aluminium parts about 1.2 kg, total about 1.4 kg.

## Gate table
All ME phases 1-8 pass (see docs/enclosure/gates.md). Fit check:
build/enclosure/fit-check.txt reports **11/11 PASS** against the real
build/3d/Polaris.step.

## Fit check
Board STEP hash and per-part hashes are written in fit-check.txt. Check points:
envelope, real PCB STEP datum, standoffs/module stack/pad strain, zero
interference, windows/webs, light pipes/hatch/antennas, bonding/earth stud,
screw engagement, module/boss stack, labels/rating, STD+FULL models/STEPs.

## Deviations and YAML changes
See docs/enclosure/deviations.md (DEV-M1..M4) and
docs/enclosure/yaml-change-request.md (none).

## Thermal
See docs/enclosure/thermal.md: G = 0.85 W/K, FULL 24.6 W -> dT 28.9 K,
STD 19.7 W -> dT 23.2 K; rating -25..+50 C full load, +60 C at <=16 W.
Prototype chamber test at 50 C full load and 60 C/16 W must confirm >=5 K
margin to module spreader limit.

## Package
`build/release/Polaris-rev-A-enclosure.zip` contains README-build-house.md,
step/, stl/, drawings/, bom/, labels/, source/. SHA-256 is printed by
make release. Build-house DFM review and prototype fit test mandatory before
production tooling.

## Build verification (latest run)
- `make check` and `make release` pass in Docker with KiCad 10.0.8 / FreeCAD 26.3.0.
- build/enclosure/fit-check.txt: 11/11 PASS against the real build/3d/Polaris.step.
- build/release/Polaris-rev-A-enclosure.zip and Polaris-rev-A-mfg.zip written with SHA-256.
