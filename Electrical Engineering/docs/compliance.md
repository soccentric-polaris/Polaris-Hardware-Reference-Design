# Polaris rev-A — Compliance and Protection

## Standards
- Product safety: IEC 61131-2 (PLC equipment), IEC 61010-2-201 / UL 61010-2-201
  (SELV/PELV only), supply interruption PS2 10 ms at nominal and 18 V.
- EMC: IEC 61000-6-2 / -6-4 Class A; shielded RJ45/USB/HDMI/DE-9 bonded to
  end plate or chassis.
- IO-Link: IEC 61131-9 (SDCI), v1.1.3 class A, 200 mA L+ limit per port.
- Climate: -25..+50 C at full load, +60 C at <= 16 W internal; IEC 60068-2-1/
  -2/-30/-6 (2 g)/-27 (15 g).
- Radio (FULL): RED/FCC with certified Wi-Fi/BT and LTE modules, approved
  antennas only.
- Security: IEC 62443-4-2 SL2 intent: TPM 2.0 SLB9672, secure boot, JTAG
  bridge not fitted in production.
- Materials: RoHS 3, REACH, WEEE.

## Surge and clamp coordination (24 V input)
`J_PWR 24V -> D_PWR1 SMBJ33A -> U_RPP LM74700/Q_RPP -> U_EF TPS16630`
(OVP 35 V, ILIM 3.0 A, dV/dt 0.3 V/ms) `-> C_HOLD1-4 4x1000 uF -> U_5VM /
U_5VC -> U_3V3 -> U_1V8/U_1V2`. D_PWR2 SMBJ33A clamps the post-eFuse rail.
SMBJ33A stand-off 33 V > 32 V maximum input; clamp voltage at 5 A is below
the 60 V absolute maximum of the eFuse and the 42 V buck absolute maximum.

## Port protection
- J_PWR: D_PWR1/D_PWR2 TVS, reverse polarity ideal diode, eFuse.
- 24V_IO: Q_IOREV reverse P-FET, F_IO 6.3 A time-lag fuse, D_IO1 SMBJ33A.
- Field DI/DO/IO-Link/safety: per-port SMBJ33A / SMBJ33CA TVS and D_DO1-8.
- Analog inputs: D_AI1-8 SMAJ15CA; encoder lines D_ENC1-3 SM712.
- CAN: D_CAN1-2 ESD2CAN24-Q1; RS-485: D_485_1-2 SM712; RS-232 ESD.
- USB/Ethernet/HDMI/LVDS/SD: TPD4E05U06/TPD4E02B04/TPD12S016/TPD6E05U06.
- Chassis: H1-H4 GND_CHASSIS; single GND <-> GND_CHASSIS bond 1 MOhm || 10 nF
  2 kV at H1; FE pins J_PWR/J_DIDO to chassis; H5/H6 non-plated.

## Safety monitor label
J_SAFE and U_SAFE are diagnostic only: "SAFETY MONITOR — DIAGNOSTIC ONLY. NOT A
SAFETY FUNCTION." No SIL/PL claim.
