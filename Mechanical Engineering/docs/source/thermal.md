# Polaris rev-A — Thermal Design

## Internal dissipation (EE §6.2, ME §8)
FULL max: SMARC module 6.0 + U_5VM loss 0.67 + 5V_CAR internal loads
(M.2 2.5 + Wi-Fi 2.0 + isolated comms 2.2 + 3V3 buck input 3.7 = 10.4) +
U_5VC loss 1.91 + input stage 0.3 + field 5.3 (MAX14912 2.5, MAX14819A x2 2.0,
MAX22190 + safety 0.6, field 3.3 V 0.2) = **24.6 W**.
STD: 24.6 - 4.5 - 0.39 = **19.7 W**.
External (not heating the box): USB-A 7.5, display 5 V 2.5, HDMI 0.3,
encoder 1.25, panel 8.0 W.

## Conductance (no back-panel credit)
Lid with 15 mm fins: about 0.075 m2 effective x 7 W/m2K = 0.53 W/K.
Body sides, flanges and end plates: about 0.045 m2 x 7 = 0.32 W/K.
Total **G = 0.85 W/K** (YAML power.enclosure_conductance_min_w_per_k).

## Results and derating
FULL 24.6 W -> dT = 24.6 / 0.85 = 28.9 K -> housing 78.9 C at 50 C ambient.
Module spreader = housing + pad 0.225 K/W x 6 W (1.35 K) + boss/lid spreading
about 1.5 K = **82 C** (check against module vendor spreader limit).
STD 19.7 W -> dT 23.2 K -> housing 73.2 C at 50 C.
Derating: P_max(Tamb) = 0.85 x (78.9 - Tamb), capped at 24.6 W:
50 C -> 24.6 W, 55 C -> 20.3 W, **60 C -> 16.1 W**.
Rating: **-25..+50 C at full load, +60 C with <= 16 W internal dissipation**.

## Paths
Module -> spreader -> 2.0 mm gap pad (30 % strain) -> lid boss -> 15 mm fins
(vertical when wall-mounted). Other electronics -> PCB -> 6 PEM standoffs ->
base plate -> cabinet back panel and convection from sides.

## Prototype test
50 C chamber, CPU+GPU stress, all DO 0.5 A, IO-Link 4 x 200 mA, LTE
transmitting (FULL), USB at 0.5 A; thermocouples on spreader, lid, MAX14912,
MAX14819A, U_5VC; pass with >= 5 K margin to module limit; repeat at 60 C
with 16 W.
