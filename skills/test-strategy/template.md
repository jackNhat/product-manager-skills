# Test strategy sheet

## Scope and risks

| Area / journey | Impact | Likelihood | Risk | Owner |
|---|---|---|---|---|
| [journey] | H/M/L | H/M/L | [risk] | [name] |

## Levels per risk

| Risk | Unit | Integration | Contract | E2E | Exploratory | UAT | NFR |
|---|---|---|---|---|---|---|---|
| [risk] | [suite] | [suite] | [suite] | [journey] | [charter] | [who] | [method] |

## Environments and data

- Staging / production-like:
- Test data and PII masking:
- Tenant isolation:
- Third-party sandboxes:
- Feature flags / cohorts:

## Regression scope

- In scope (suites):
- Deliberately out of scope (and why):

## NFR verification

| Requirement | Method | Environment | Pass condition |
|---|---|---|---|
| Performance | [load test] | [staging] | [p95 at load] |
| SLO behavior | [chaos/burn test] | [staging] | [error budget] |
| Security | [scan/pen test] | [staging] | [no critical] |
| Accessibility | [axe/manual] | [build] | [WCAG AA] |
| Localization | [pseudo-locale] | [build] | [no overflow] |
| Offline / sync | [airplane/conflict] | [device] | [no data loss] |

## UAT

- Owner:
- Real tasks:
- Acceptance evidence:
- Sign-off date:

## Exit criteria

- [ ] All P1 risks covered by ≥2 levels
- [ ] Zero open Sev-1/Sev-2
- [ ] NFR targets met or explicitly waived
- [ ] UAT signed
- [ ] Rollback rehearsed
- [ ] Residual risk published with the release decision

## Migration / cutover (when applicable)

| Step | Method | Verification | Rollback |
|---|---|---|---|
| Backfill | [script] | [row counts/reconciliation] | [restore] |
| Dual run | [old + new] | [diff report] | [route back] |
| Cutover | [steps] | [customer check] | [revert plan] |

## Residual risk

| Not tested | Why | Mitigation | Accepted by |
|---|---|---|---|
| [area] | [reason] | [manual path] | [name] |
