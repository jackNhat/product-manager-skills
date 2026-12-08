# Worked example — Fieldlight billing migration (SaaS)

**Scope:** move 4,000 accounts from legacy invoicing to a new billing provider.

| Risk | Impact | Likelihood | Levels |
|---|---|---|---|
| Double charge | H | M | Contract test (provider), integration (idempotency), E2E upgrade/downgrade/refund, 1,000-account simulation |
| Tax misapplied | H | M | Integration with tax sandbox, UAT with finance on three accounts |
| Legacy plan mapping | H | H | Data migration test, E2E for each plan, UAT |
| Invoice email | L | M | E2E template test |

**Environment:** staging with masked production-like accounts; provider sandbox; separate tenant
per test run.

**NFR:** load test at 2× month-end; rollback rehearsal under 15 minutes; audit log for every charge.

**Exit:** zero duplicate charges in simulation, finance UAT signed, rollback rehearsed, residual risk
published. **Not tested:** two annual-prepay legacy plans; accepted with a manual credit path.

**Why this is enough:** the three risks that can lose customer money each have at least two levels
plus a UAT owner; the cosmetic risk has one.
