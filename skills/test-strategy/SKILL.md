---
name: test-strategy
description: Build a risk-based test plan with levels, environments, regression scope, UAT, NFR checks, and exit criteria. Use when a release needs to know what was tested and what was not.
intent: Replace "QA will handle it" with a scoped, risk-ranked plan that tells a release gate what evidence to demand.
type: component
---

# Test Strategy

## Purpose

Produce the test plan a release can be judged against: what risks matter, which test levels cover
them, what environments and data are needed, what is regression scope, who signs off, and what
remains untested. Use it before a release-readiness review, for a risky migration, and when a team
confuses "tests pass" with "the system works."

## Input

**Works best with:** the release scope, the core journeys, and the known risks.
**Also useful:** the test pyramid, CI coverage, environments, test data, compliance obligations, and
the rollback plan.

Anything supplied with the invocation itself — text after the skill name, a pasted context dump, or
an appended `ARGUMENTS:` line — counts as answers already given. Use it and skip whatever it covers;
don't re-ask.

**Arriving empty-handed? That works too.** The skill asks for one journey, one risk, and the test
levels available, then drafts a Light plan and flags untested areas.

**Example invocation:** `Test plan for billing migration: invoicing, tax, refunds, 3 legacy plans, rollback.`

## Key Concepts

**Migrations need their own plan.** For a data or platform migration, add: dual-run period,
backfill and reconciliation, cutover steps, a rollback that works with the new schema, and a
customer-visible verification. "Deploy and watch" is not a migration plan.

**Risk ranks the plan.** Score each area by impact × likelihood. A high-risk area gets more levels,
more environments, and a named owner. A low-risk cosmetic change does not need a full regression.

**The test levels are different jobs.**
- **Unit:** logic and edge cases, fast, developer-owned.
- **Integration:** modules, database, queues, third-party sandboxes.
- **Contract:** API/webhook schemas and consumer expectations.
- **End-to-end:** the journey in a production-like environment.
- **Exploratory:** human judgment against the actual interface.
- **UAT:** the business owner accepts the outcome against real tasks.

No single level proves the system. "Unit tests pass" is not a release argument.

**Non-functional verification is part of the plan.** Performance at the stated load, SLO behavior,
security checks, accessibility pass, localization rendering, and offline/conflict behavior each
need a method, not a hope.

**Test data and environments are scope.** Production-like data without PII, seeded tenants, feature
flags, and third-party sandboxes. A plan that depends on a hero's laptop is not repeatable.

**Exit criteria are agreed before testing.** "Zero Sev-1/Sev-2, all P1 risks covered, UAT signed,
NFR targets met, rollback rehearsed" is testable. "QA is happy" is not.

**Say what you are not testing.** The release gate needs the residual risk list, not just a green
checkmark.

## Application

1. **List journeys and risks.** Score impact × likelihood.
2. **Choose levels per risk.** Map each P1 risk to at least two levels, including one production-like.
3. **Define environments and data.** Seed, isolate tenants, mask PII, pin third-party sandboxes.
4. **Set regression scope.** Name the suites and the areas deliberately skipped.
5. **Add NFR checks.** Performance, SLO, security, accessibility, localization, offline.
6. **Define UAT.** Who, which real tasks, what acceptance evidence.
7. **Agree exit criteria and rollback rehearsal.**
8. **Publish the residual-risk list** with the release decision.

## Examples

**SaaS — Fieldlight billing migration.** Risks: double-charge (P1), tax misapplication (P1),
legacy plan mapping (P1), invoice email (P3). Levels: contract tests for the billing provider;
integration tests for tax and proration; E2E for upgrade/downgrade/refund in staging; UAT with
finance on three real accounts; load test at 2× month-end; rollback rehearsal on a copy. Exit:
zero duplicate charges in a 1,000-account simulation, finance sign-off, rollback under 15 minutes.
Not tested: annual prepay edge cases for two legacy plans; accepted with a manual credit path.

**Industrial — Northfield firmware 4.3 rollout.** Risks: bricked controller (P1), lost
configuration on power loss (P1), incompatible laptop tooling (P2). Levels: HIL bench tests;
power-cut fault injection; contract test for the telemetry API; field pilot at two sites; offline
commissioning drill. Exit: 200 power-cut cycles with no corruption, pilot sites stable 7 days,
rollback image verified. Not tested: every historical hardware revision; residual risk accepted with
a replacement program.

## Common Pitfalls

- **Test pyramid theatre.** Counting unit tests while no E2E journey runs. Fix: map risks to levels.
- **Happy-path only.** Error, permission, and empty states untested. Fix: include them in E2E/UAT.
- **No test data plan.** Tests depend on a shared staging database. Fix: seed and isolate.
- **NFRs deferred.** Performance/security/a11y tested after launch. Fix: verification methods in the
  plan.
- **Exit criteria invented after the result.** Fix: agree before testing starts.
- **Silent residual risk.** The plan hides what was skipped. Fix: publish it with the release.

## References

- `../release-readiness/SKILL.md` — consumes the plan
- `../nonfunctional-requirements/SKILL.md` — targets to verify
- `../api-contract/SKILL.md` — contract tests
- `../user-story/SKILL.md` — story-level acceptance criteria
- `../incident-response/SKILL.md` — when the release still fails
