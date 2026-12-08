# Worked example — Northfield firmware 4.3 (industrial)

**Scope:** controller firmware update across 1,200 installed units.

| Risk | Impact | Likelihood | Levels |
|---|---|---|---|
| Bricked controller | H | M | HIL bench, power-cut injection, staged field pilot |
| Lost configuration on power loss | H | M | Fault injection, offline drill |
| Laptop tooling incompatible | M | M | Device matrix, field pilot |
| Telemetry contract break | M | L | Contract test against v2 schema |

**Environment:** hardware-in-the-loop bench, two pilot plants, air-gapped laptop, telemetry sandbox.

**NFR:** 200 power-cut cycles with no corruption; commissioning works offline for 24 hours; firmware
signature verified.

**Exit:** 200 cycles clean, pilot stable 7 days, rollback image verified, support briefed.
**Not tested:** every historical hardware revision; replacement program covers the remainder.

**Why Heavy:** a bad flash is a plant outage and a truck roll, not a support ticket.
