# Worked example — Northfield controller firmware (industrial)

**Symptoms:** every hardware revision needs a manual patch; the test cycle is three weeks; one
recalled build last year.

| Interest | Baseline | Cost |
|---|---|---|
| Release delay per hardware revision | 3 weeks | 4 revisions/year |
| Manual patch work | 1 engineer-week per revision | 4 weeks/year |
| Recall | 1 last year | ~$250K |

**Principal:** four engineer-weeks to abstract the hardware layer, plus a HIL test matrix.
**Risk:** safety-relevant paths; requires fault injection and a staged pilot.

**Decision:** targeted refactor plus the test matrix; not a rewrite. **Capacity rule:** one engineer
per release train, protected by the PM.

**Review:** after two hardware revisions; if patch work does not fall, escalate to a strangler.

**Why not buy:** the hardware abstraction is core to the controller; a vendor layer would add a
supply-chain dependency without removing the test burden.
