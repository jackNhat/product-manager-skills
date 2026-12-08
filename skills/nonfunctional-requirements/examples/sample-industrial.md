# Worked example — Northfield NFA-500 commissioning (industrial)

**Level:** Heavy. Core journey: a technician commissions a controller on a factory floor with
intermittent connectivity.

| Attribute | Target | Condition | Verification | Owner | Failure mode |
|---|---|---|---|---|---|
| Performance | Commissioning screen responds p95 < 250 ms locally | Air-gapped laptop, 8-year-old CPU | Bench test | Firmware lead | Technician waits between steps |
| Reliability | Local write succeeds 99.99% once accepted | Power loss during write | Fault-injection test | Reliability | Corrupt configuration bricks a unit |
| Security | Device credentials rotate every 90 days; signed firmware only | Field updates | Rotation test + signature test | Security | Rogue firmware on a plant floor |
| Privacy | No operator PII leaves the plant; logs retained 12 months locally | All sites | Log audit | OT security | Customer data crosses a network boundary |
| Accessibility | Keyboard-only commissioning path; 4.5:1 contrast on the panel | Panel + laptop | Manual pass | UX | Gloved/limited-vision technicians blocked |
| Localization | EN/DE/FR; metric units; 24-hour time | EU sites | Pseudo-locale + native review | Localization | Wrong units on a commissioning sheet |
| Platform envelope | Windows 10/11 laptop; NFA-500 firmware 4.x | Supported hardware | Device matrix | Firmware lead | Unsupported laptop cannot connect |
| Permissions | Commissioning, operator, auditor roles; auditor read-only | Plant roles | Role test | Product | Operator changes safety limits |
| Offline / sync | Writes queue for 24 h; per-field last-writer-wins with audit trail | Connectivity loss | Air-gap + conflict drill | Firmware lead | Two technicians overwrite each other |

**Why Heavy:** safety-relevant hardware, regulated sites, and a field update path. A missed
security or conflict requirement is a plant outage, not a support ticket.

**What good looks like:** the technician never sees a spinner; every accepted write survives a
power cut; the audit trail names who changed which limit.
