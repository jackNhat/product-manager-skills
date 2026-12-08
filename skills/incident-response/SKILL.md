---
name: incident-response
description: "Run a production incident: severity, escalation, PM decision rights, customer comms, rollback, and postmortem actions. Use when a launch or live product degrades and someone must decide."
intent: Give the PM a practiced role in an incident instead of inventing one at 02:00, and turn every incident into owned backlog work.
type: workflow
---

# Incident Response

## Purpose

Run the product side of an incident end to end: classify severity, assemble the response, decide
degrade/disable/rollback, communicate to customers and the business, and convert the postmortem into
owned actions. Use it when a live product or launch is failing and the team needs a decision, not a
status thread.

## Input

**Works best with:** what is failing, who is affected, and the current severity guess.
**Also useful:** the SLO, the last deploy, the feature flag, the status page, and the on-call rota.

Anything supplied with the invocation itself — text after the skill name, a pasted context dump, or
an appended `ARGUMENTS:` line — counts as answers already given. Use it and skip whatever it covers;
don't re-ask.

**Arriving empty-handed? That works too.** The skill asks three triage questions — impact, breadth,
trend — then assigns a provisional severity and walks the response.

**Example invocation:** `Checkout is failing for ~20% of EU users since the 14:05 deploy; payments provider is up.`

## Key Concepts

**Severity is about customer impact, not internal panic.**

| Sev | Test | Examples | Cadence |
|---|---|---|---|
| 1 | Safety, data loss, or a core journey down for many | Checkout down; cross-tenant data exposure | War room, update every 15 min |
| 2 | Core journey degraded or a large segment blocked | EU checkout 20% errors; exports failing | War room, update every 30 min |
| 3 | Workaround exists; limited segment | One report type missing; slow search | Ticket + owner, daily update |
| 4 | Cosmetic or single-user | Label overlap; one user's avatar | Normal backlog |

**Roles, not a crowd.** Incident commander (runs the response), comms lead (customers + status
page), subject-matter lead (diagnosis), and the PM (product trade-offs, priority, customer
obligations). One person can hold two roles in a small incident; name them anyway.

**The PM's decision rights.** The PM decides: degrade vs. disable, feature-flag scope, rollback vs.
forward-fix, customer credit/communication, and whether to pause a rollout. Engineering decides the
fix. Say who can pull the kill switch before you need it.

**Rollback is not free.** Code rollback does not reverse a data migration. Prefer a forward fix
when the schema changed; have a restore plan and a compatibility window.

**Communicate in customer language.** What is broken, who is affected, what workaround exists, when
the next update comes. No internal codenames, no speculation about cause, no blame.

**The postmortem is a backlog input.** Blameless timeline, contributing causes, detection gap,
response gap, and 1–3 owned actions with dates. An incident without an owned action recurs.

## Application

1. **Triage in three questions.** Impact, breadth, trend. Assign provisional Sev; confirm in 15 min.
2. **Name roles and open one channel.** IC, comms, subject lead, PM. Pin the timeline.
3. **Stabilize before diagnosing.** Can a flag, rollback, or degrade stop the harm? Decide with the
   PM and record who approved it.
4. **Communicate on a cadence.** Status page + direct customers for Sev 1–2. State the next update.
5. **Track the error budget.** If the SLO is burning, the release train stops until it is restored.
6. **Resolve and verify.** Fix, monitor, confirm the customer-visible symptom is gone.
7. **Run the postmortem within 5 business days.** Timeline, causes, detection/response gaps.
8. **File owned actions.** Link each to the backlog, with an owner and date. Review at the next
   launch readiness.

## Examples

**SaaS — Fieldlight checkout outage.** Sev 2: EU checkout 20% errors after a deploy. PM disables the
new tax calculator by flag; engineering rolls back the deploy; comms posts "EU checkout degraded,
workaround: retry in 10 minutes" and updates every 30 min. Postmortem finds the tax service had no
contract test; action: add consumer-driven contract test and a canary cohort for EU.

**Industrial — Northfield gateway outage.** Sev 1: a gateway firmware push takes 300 plants offline.
PM approves stopping the rollout at 10% and enables local fallback; comms calls the two largest
customers directly. Postmortem: the pilot skipped a power-cycle test at scale; actions: HIL test,
staged rollout by site tier, and a customer notification template.

## Common Pitfalls

- **Severity by seniority.** A VP's pet feature is Sev 1 while checkout is Sev 3. Fix: customer impact.
- **No named decision owner.** Everyone debates rollback. Fix: PM owns product trade-offs; IC runs it.
- **Rollback that cannot restore data.** Fix: test rollback and migration together.
- **Comms silence.** Customers learn from Twitter. Fix: cadence with a next-update time.
- **Postmortem without an owner.** Actions evaporate. Fix: 1–3 owned, dated backlog items.
- **Blame.** People hide the next incident. Fix: blameless timeline; fix systems, not names.

## References

- `../release-readiness/SKILL.md` — prevents some incidents; defines the rollback plan
- `../nonfunctional-requirements/SKILL.md` — SLOs and error budgets
- `../test-strategy/SKILL.md` — detection and regression coverage
- `../launch-plan/SKILL.md` — launch-day operations and comms
- Google SRE book, "Managing Incidents": https://sre.google/sre-book/managing-incidents/
