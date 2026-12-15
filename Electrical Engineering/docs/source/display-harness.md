# Polaris rev-A — Display Harness (J_LVDS)

J_LVDS: Hirose DF19 30-pos right-angle, shielded locking harness, max length
1.0 m to the 10" door panel.

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| 1/2 | LVDS TX0 P/N | 3/4 | LVDS TX1 P/N |
| 5/6 | LVDS TX2 P/N | 7/8 | LVDS TX3 P/N |
| 9/10 | LVDS CLK P/N | 11/12 | spare |
| 21/22 | USB touch D+/D- | 23 | +5V logic 0.5 A |
| 24-29 | GND returns | 30 | shield |

Differential pairs 100 Ohm; per-pair shield returns; no panel backlight power
on J_LVDS. Panel 24 V power and BL_EN/BL_PWM are on separate 4-pos Micro-Fit
J_PNL (pin 1 24V_PNL, 2 0V, 3 BL_EN, 4 BL_PWM); backlight converter is inside
the panel. SN65DSI84 drives dual-link LVDS (8 data + 2 clock pairs); ADV7535
drives J_HDMI when PI3WVR648 selects path b.
