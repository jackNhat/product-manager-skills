---
name: technical-debt-case
description: "Build a business case for technical debt: register, interest, risk, capacity rule, and paydown options. Use when debt competes with features for roadmap capacity."
intent: Make debt visible and fundable with evidence, instead of routing it out of stories into an unowned backlog.
type: component
---

# Technical Debt Case

## Purpose

Turn "the codebase is slowing us down" into a ranked, funded decision: what the debt is, what it
costs in velocity/incidents/margin, which capacity rule funds it, and which paydown option to take.
Use it in roadmap planning, sprint capacity fights, and after an incident caused by deferred work.

## Input

**Works best with:** the debt items, the symptoms they cause, and the capacity you control.
**Also useful:** incident history, cycle-time data, cloud cost, attrition signals, and the next two
quarters of feature commitments.

Anything supplied with the invocation itself — text after the skill name, a pasted context dump, or
an appended `ARGUMENTS:` line — counts as answers already given. Use it and skip whatever it covers;
don't re-ask.

**Arriving empty-handed? That works too.** The skill asks for one symptom and one area, then drafts
a Light case and labels every unmeasured cost `[NEEDS SOURCE]`.

**Example invocation:** `Debt case for the billing service: two Sev-2 incidents this quarter, deploys take 3 days, 20% of sprint on workarounds.`

## Key Concepts

**Debt is a loan with interest.** Principal is the cleanup cost. Interest is the recurring tax:
slower delivery, incidents, on-call load, cloud spend, hiring difficulty, and missed commitments.

**Four debt types, different cases.**
- **Deliberate/reckless:** shipped knowingly with no record.
- **Deliberate/prudent:** shipped knowingly with a dated plan.
- **Inadvertent/reckless:** nobody knew; discovered by incident.
- **Inadvertent/prudent:** discovered and recorded; now learn and pay.

**Measure interest, don't assert it.** Cycle time, deploy frequency, change-failure rate, incident
minutes, cloud cost per transaction, onboarding time, and the number of workarounds per sprint.
A case without one measured interest line is an opinion.

**Capacity rule beats a one-off cleanup.** Examples: 15–20% of each sprint, one engineer per team,
or a fixed "debt budget" per quarter. A one-off sprint is forgotten; a rule compounds.

**Paydown options are a ladder.** Boy-scout (touch it, improve it), targeted refactor, strangler
(route traffic to a new path), rewrite, or retire. Rewrite is the most expensive and riskiest; require
evidence that the others failed.

**Risk-weighted ranking.** Score interest × blast radius × reversibility. A debt item that can cause
a cross-tenant leak outranks a slow admin page.

## Application

1. **Register the items.** Area, type, symptom, blast radius, owner, first seen.
2. **Measure interest.** Pick 2–3 metrics and get a baseline; label estimates.
3. **Estimate principal.** Cleanup effort and the risk of doing it.
4. **Rank.** Interest × blast radius × reversibility; separate "fix now" from "fund steadily."
5. **Choose a paydown option.** Boy-scout, refactor, strangler, rewrite, retire.
6. **Set the capacity rule.** Name the percentage or headcount and who protects it.
7. **Write the business case.** Cost of delay vs. cost of cleanup; what features are traded.
8. **Review quarterly.** Re-measure interest; retire items that no longer pay.

## Examples

**SaaS — Fieldlight billing service.** Symptoms: two Sev-2 incidents, deploy takes 3 days, 20% of
sprint on manual reconciliation. Interest: ~$180K/quarter in engineering time plus incident cost.
Principal: 6 engineer-weeks for a strangler refactor. Capacity rule: 20% of the billing squad per
sprint. Decision: strangler, not rewrite; rewrite would freeze features for a quarter.

**Industrial — Northfield controller firmware.** Symptoms: every hardware revision needs a manual
patch, test cycle 3 weeks, one recalled build. Interest: delayed releases and a recall. Principal:
4 engineer-weeks to abstract the hardware layer. Decision: targeted refactor plus a HIL test matrix;
capacity rule: one engineer per release train.

## Common Pitfalls

- **Debt as a moral argument.** "We should fix it" with no cost. Fix: measure interest.
- **Rewrite by default.** The riskiest, slowest option. Fix: try boy-scout/refactor/strangler first.
- **One-off cleanup sprint.** The debt returns. Fix: a capacity rule.
- **No owner.** Every item has an owner and a review date.
- **Feature roadmap ignores it.** The trade-off is hidden. Fix: put the capacity line in the roadmap.
- **Unmeasured "interest."** A guess presented as fact. Fix: baseline or label `[ESTIMATE]`.

## References

- `../roadmap-planning/SKILL.md` — where the capacity rule is funded
- `../prioritization-advisor/SKILL.md` — ranking alongside features
- `../incident-response/SKILL.md` — incidents as interest evidence
- `../build-buy-partner/SKILL.md` — replace vs. pay down
- `../test-strategy/SKILL.md` — regression safety for refactors
