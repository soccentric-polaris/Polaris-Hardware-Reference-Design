# Polaris rev-A — Enclosure Requirements

| ID | Requirement | Source | Verification |
|---|---|---|---|
| REQ-001 | Body: 6063-T5 aluminium U-extrusion, base 3.0, walls 3.0, cut length 142.0, flanges 12.0 (224 overall) | ME §1, YAML enclosure_reference | params.csv, fit check 1 |
| REQ-002 | Lid: 3.0 plate, 15.0 fins x 2.0 thick x 6.0 pitch over x 66..156 along Y, boss 72..150 x 46..84 x 8.4 | YAML fin/boss | fit check 1, 9 |
| REQ-003 | FrontPlate/RearPlate 2.0 mm 5052 sheet outside end faces y -3..-1 / 141..143, openings per YAML, webs >= 1.5 | ME §5.1 | fit check 5 |
| REQ-004 | HatchCover 1.5 mm 5052 50 x 24 at x14..64 y24..48, 4x M2.5x6 captive into 5.0 deep tapped bosses | YAML service_hatch | fit check 5, 6, 8 |
| REQ-005 | 8 light pipes OD 2.0 in dia 2.1 lid holes aligned to LEDs, LED top + 0.2 gap | YAML lid_items | fit check 6 |
| REQ-006 | 4 antenna bulkheads RP-SMA x2 / SMA x2 in lid, pitch >= 25, outside fins (FULL; blank plugs STD) | YAML antennas | fit check 6 |
| REQ-007 | PCB on 6 standoffs (H1-H4 plated chassis, H5/H6 NPTH), PCB bottom Z=0, base outer Z=-9 | YAML mounting_holes | fit check 3, 7 |
| REQ-008 | Gap pad 2.0 mm, 30 % nominal strain, 15-50 % RSS, 7.5-60 % linear extremes | YAML thermal_pad/boss | fit check 3, 9 |
| REQ-009 | Envelope 200.0 x 146.0 x 50.6 (224 over flanges) | YAML envelope | fit check 1 |
| REQ-010 | IP20 with all plugs and hatch cover fitted; no vents; label states IP20 | ME §1, §3 | labels, fit check 10 |
| REQ-011 | Ambient rating -25..+50 C full load, +60 C at <=16 W internal; label text from YAML power.label | YAML power, ME §8 | thermal.md, fit check 10 |
| REQ-012 | 2x TS35 DIN clips option or 4x M5 wall slots; >= 2.5 kg | ME §1, §5.2 | mech BOM, drawings |
| REQ-013 | Chassis bonding: masked H1-H4 spots and end-plate strips; M4 earth stud on rear plate; end plates >=4 screws each | ME §3, §5.1 | fit check 7 |
| REQ-014 | Screw engagement board M3x8 5.8 >=4.5, hatch M2.5x6 4.0 >=3.75 | YAML screws | fit check 8 |
| REQ-015 | Outputs: STEP/STL per part, assembly STEP, drawings PDF, mech BOM, labels, fit-check.txt, FCStd STD+FULL | ME §11 | check_outputs, fit-check 11 |
| REQ-016 | Build-house package zip with README-build-house.md, step/, stl/, drawings/, bom/, labels/, source/ | ME §12 | make release |
