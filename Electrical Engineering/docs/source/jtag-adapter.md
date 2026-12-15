# Polaris rev-A — JTAG Adapter (J_JTAGB)

SMARC exposes no standard JTAG pins on the edge connector. The carrier provides
J_JTAGB, a 2x5 1.27 mm Arm Cortex header in the lid service hatch, connected to
FT4232H channel C through U_LSJTAG (SN74AXC4T774, VCCB = module JTAG VTREF 1.8 V).
A factory-fitted adapter cable connects J_JTAGB to the module vendor's JTAG
connector (position per vendor drawing).

J_JTAGB pinout: 1 VTREF +3V3, 2 JTAG_TMS, 3 GND, 4 JTAG_TCK, 5 GND, 6 JTAG_TDO,
7 GND, 8 JTAG_TDI, 9 GND, 10 RESET_IN#. Open-drain only; never fitted in
production shipping units.
