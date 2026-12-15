# Polaris rev-A — Enclosure Deviations

| ID | Planned | Change | Reason |
|---|---|---|---|
| DEV-M1 | Module vendor heat-spreader drawing | YAML heat_spreader top 12.2 mm (placeholder warning) | Vendor drawing not yet available; boss height 8.4 mm is derived from YAML so it updates automatically. |
| DEV-M2 | Purchased mating plug solids in assembly STEP | Analytic plug-envelope checks from YAML mate dimensions + connector windows; plug solids listed in mech BOM but not in FCStd | Keeps FCStd lightweight and avoids non-redistributable vendor geometry; windows are sized body + 2 x 0.30 mm and interference is checked against the real PCB STEP. |
| DEV-M3 | TS35 DIN clips in model | Listed in mech BOM/drawings as option, not modelled in FCStd envelope | Optional accessory; envelope is defined without clips (200 x 146 x 50.6 mm). |
| DEV-M4 | Antenna vendor bulkhead model | Parametric cylinders in lid holes | Vendor drawing warning; position and hole diameter from YAML. |
