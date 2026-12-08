---
name: okr-outcomes
description: Set objectives and key results with baselines, leading indicators, owners, and a review cadence. Use when a team needs outcome goals instead of a feature list.
intent: Turn strategy into a small set of measurable outcomes that survive a quarter, with leading signals and an explicit learning loop.
type: component
---

# OKRs and Outcomes

## Purpose

Write a small set of objectives and key results that describe changed customer or business
outcomes, not shipped features. Use it at quarter planning, when a roadmap is a list of projects,
and when a team cannot say what would make the quarter a success.

## Input

**Works best with:** the strategy or product bet, the current baseline, and the quarter's constraints.
**Also useful:** existing metrics, leading indicators, team ownership, and last quarter's results.

Anything supplied with the invocation itself — text after the skill name, a pasted context dump, or
an appended `ARGUMENTS:` line — counts as answers already given. Use it and skip whatever it covers;
don't re-ask.

**Arriving empty-handed? That works too.** The skill asks for one bet and one baseline, then drafts a
single objective with two key results and labels every missing number `[NEEDS SOURCE]`.

**Example invocation:** `OKRs for Q3 self-serve: activation baseline 32%, target 45%, expansion flat.`

## Key Concepts

**An objective is a qualitative change worth caring about.** One sentence, no numbers, no feature
names. "Make first-week value obvious to self-serve teams" is an objective; "ship onboarding v2" is a
project.

**A key result is a measured outcome with a baseline and a target.** `Activation: 32% → 45% by Sep 30`
is a KR. "Launch the checklist" is a task. If it can be done without changing a customer behavior,
it is not a KR.

**Leading and lagging.** Lagging KRs (revenue, retention) tell you what happened. Leading KRs
(activation, time-to-first-value, qualified trials) tell you whether you are on track. Pair them.

**Three to five KRs per objective.** More than five means the team has not chosen. Fewer than two
usually means a project, not an outcome.

**Baseline or it is a wish.** Every KR needs the current number, the source, and the owner. Unknown
baseline → the first KR is "establish the baseline by [date]".

**Guardrails prevent cheating.** A volume KR can be hit by discounting; a growth KR by lowering
quality. Add guardrails (margin, churn, error rate, NPS) that must not degrade.

**Cadence beats ceremony.** Weekly check on leading indicators, monthly on lagging, end-of-quarter
on the learning. A KR that cannot be reviewed is not a KR.

## Application

1. **Name the bet.** What must be true this quarter for the strategy to work?
2. **Write one to three objectives.** Qualitative, customer/business change, no features.
3. **Write 2–5 KRs per objective.** Metric, baseline, target, date, owner, source.
4. **Add leading indicators.** One or two early signals per objective.
5. **Add guardrails.** What must not degrade.
6. **Set the review cadence.** Weekly/monthly/quarterly, with who attends.
7. **Agree what happens on a miss.** Learn, adjust, or stop; no silent carryover.

## Examples

**SaaS — Fieldlight Q3 self-serve.** Objective: make first-week value obvious to self-serve teams.
KRs: activation 32% → 45%; time-to-first-job 3.2 → 1.5 days; 30-day retention 61% → 68%. Leading:
checklist completion, first-invite rate. Guardrails: support contacts per 100 accounts, refund rate.
Cadence: weekly leading, monthly lagging.

**Industrial — Northfield service revenue.** Objective: make commissioning a repeatable service.
KRs: remote commissioning share 10% → 35%; average commissioning time 5.5 → 3 days; warranty calls
per 100 units 8 → 5. Leading: certified technician count, remote-session success. Guardrails:
safety incidents zero, first-time-right rate. Cadence: monthly.

## Common Pitfalls

- **Project list as OKRs.** "Ship X" is a task. Fix: name the behavior change and the metric.
- **No baseline.** A target with no starting point cannot be judged. Fix: baseline or a baseline KR.
- **Too many KRs.** Ten priorities means none. Fix: 2–5 per objective.
- **Sandbagging.** Targets set to guarantee a hit. Fix: stretch with a credible path, review mid-quarter.
- **No leading signal.** The team learns at quarter end. Fix: weekly leading indicators.
- **No guardrails.** Growth bought with margin or quality. Fix: add guardrails.

## References

- `../product-strategy-session/SKILL.md` — the bet the OKRs serve
- `../product-metrics-tree/SKILL.md` — the metric definitions behind the KRs
- `../roadmap-planning/SKILL.md` — sequencing against the outcomes
- `../business-health-diagnostic/SKILL.md` — lagging health metrics
- `../launch-metrics/SKILL.md` — launch-specific outcomes
