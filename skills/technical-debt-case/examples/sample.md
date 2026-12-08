# Worked example — Fieldlight billing service (SaaS)

**Symptoms:** two Sev-2 incidents this quarter; a deploy takes three days; 20% of each sprint goes
to manual reconciliation.

| Interest | Baseline | Quarterly cost |
|---|---|---|
| Cycle time | 9 days | ~3 weeks lost |
| Deploy frequency | 1 per 3 days | slower releases |
| Incidents | 2 Sev-2 | ~$40K + trust |
| Manual reconciliation | 20% of sprint | ~$140K engineering |

**Principal:** six engineer-weeks for a strangler refactor. **Risk:** payment paths; needs contract
tests and a dual-run.

**Decision:** strangler, not rewrite. A rewrite would freeze billing features for a quarter and
carry a higher regression risk.

**Capacity rule:** 20% of the billing squad every sprint, protected by the PM. **Review:** quarterly;
re-measure cycle time and incidents.

**What the case buys:** the debate moves from "quality vs. features" to a funded 20% line with a
measured return.
