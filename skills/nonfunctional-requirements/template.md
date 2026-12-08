# Non-functional requirements sheet

Fill one row per attribute. Delete rows that do not apply and say why in the decision log.

| Attribute | Target | Condition | Verification | Owner | Failure mode if missed |
|---|---|---|---|---|---|
| Performance | p95 [target] on [journey] | at [load/scale] | [load test/tool] | [name] | [user impact] |
| Reliability (SLI/SLO) | [SLI] ≥ [target] over [window] | [scope] | [monitor/alert] | [name] | [user impact] |
| Security | [authn/authz/tenant/secrets] | [data class] | [review/test] | [name] | [impact] |
| Privacy | [lawful basis/retention/deletion/residency] | [data class] | [review/DSR test] | [name] | [legal/user impact] |
| Accessibility | WCAG 2.2 AA on [surfaces] | [platform] | [axe/manual/keyboard] | [name] | [who is blocked] |
| Localization | [locales, RTL, formats] | [markets] | [pseudo-locale/review] | [name] | [launch blocker] |
| Platform envelope | [OS/browser/device/store] | [supported matrix] | [device lab/store review] | [name] | [unsupported users] |
| Permissions / tenancy | [roles, tenant boundary, denied UX] | [plan/edition] | [RBAC test] | [name] | [data exposure] |
| Offline / sync | [modes, queue, conflict rule] | [connectivity] | [airplane/chaos test] | [name] | [lost work] |

## Decision log

- Level: [1 Light / 2 Standard / 3 Heavy] — why:
- Core journeys:
- Data classes and regulated scope:
- SLO window and alert owner:
- Deferred rows and the risk accepted:
- Reviewers and date:
