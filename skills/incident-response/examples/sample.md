# Worked example — Fieldlight EU checkout outage (SaaS)

**Severity 2.** 20% of EU checkout attempts fail with a tax-calculation error after the 14:05 deploy.

| Time | Event |
|---|---|
| 14:20 | Alert: checkout error rate 18% in EU |
| 14:24 | PM and IC join; Sev 2 declared |
| 14:31 | PM disables the new tax calculator by flag; errors fall to 2% |
| 14:35 | Status page: "EU checkout degraded; retry in 10 minutes" |
| 14:50 | Deploy rolled back; error rate normal |
| 15:05 | Incident resolved; monitoring continues 24 h |

**Decision:** disable the flag first (fast, reversible), then roll back the deploy. Data: no charges
were written twice; the tax calculator failed before persistence.

**Comms:** status page plus an in-app banner for EU workspaces. Next update promised at 15:00 and
delivered.

**Postmortem:** the tax service had no consumer-driven contract test, and the canary cohort was US-only.
Actions: contract test in CI (owner: platform, due 2 weeks); EU canary cohort (owner: release, due 30
days); status-page template for checkout (owner: support, due 1 week).

**Why it worked:** the PM had a pre-agreed kill switch, and the severity was set by customer impact,
not by which team caused it.
