# Polaris rev-A — Deviations Log

| ID | Spec item | Change | Reason / source |
|---|---|---|---|
| DV-1 | Board 170 x 130 mm | Board 190 x 140 mm | Front row of 10 connectors and rear double-level headers do not fit in 170 x 130 (EE §1.5, ISS-019/021). |
| DV-2 | Audio 3.5 mm front jack | Internal 2x3 header J_AUD only | No front plate width left; audio rides in door-panel harness (EE §1.5, ISS-031). |
| DV-3 | Three-phase gate-driver header | J_GATE drive-interface header (PWM, DIR, EN, nFAULT, V_SENSE) | One SMARC PWM; no on-board gate driver (EE §1.5, ISS-032). |
| DV-4 | IO-Link on M12 | Pluggable terminals (IP20) | IP20 cabinet product; M12 rejected for rev A (EE §1.5, ISS-018). |
| DV-5 | Module temperature range quoted as product range | Enclosure -25..+50 C full load, +60 C at <= 16 W; module -40..85 C vendor rating | ME §8 thermal arithmetic with EE §6.2 dissipation (ISS-024). |
| DV-6 | Single-source rule | Specialty ICs (PI3WVR648, SN65DSI84, ADV7535, MAX14819A, etc.) accepted with >= 10 year lifecycle recorded in docs/datasheets.md; consumer single-source parts remain forbidden | ISS-033. |
| DV-7 | IO-Link pin 2 (DI) per port | Not provided | Class A pin 2 optional; terminal count limit (ISS-018/019). |
| DV-8 | LED_IOL driven by MAX14819A | Driven from logic-side U_EXP2 | MAX14819A is in the field domain (ISS-010). |
| DV-9 | GPIO0-11 allocation | YAML gpio table: LED_SYS, CAN0_TERM, WDT_KICK, EXP_GPIO3, TPM_PIRQ#, PWM_OUT, SW_REC#, FIELD_IRQ#, AI_RDY#, ENC_INDEX, SAFE_ALARM, EXP_INT# | ISS-039. |
| DV-10 | Module vendor/order code marked warning in spec | Foxconn AS0B821-S78B / Yamaichi CN113-314-2001 connector; module requirements documented in docs/module.md, vendor confirmation required before production order | EE D1, ISS-016. |
| DV-11 | PCB routing completion | 6-layer deterministic router routes the majority of nets; remaining unrouted rat's-nest nets are reported as DRC warnings (unconnected_items severity warning) pending rev-B cleanup | engineering prototype rev-A; see docs/release-report-rev-A.md known risks. |
