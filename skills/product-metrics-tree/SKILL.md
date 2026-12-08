---
name: product-metrics-tree
description: Define a north-star metric and an input tree with formulas, segments, guardrails, and instrumentation. Use when dashboards disagree or a team lacks a product metric model.
intent: Connect one outcome metric to the few inputs a team can move, with definitions that survive a dashboard rebuild.
type: component
---

# Product Metrics Tree

## Purpose

Produce the metric model a product team manages against: one north-star outcome, the input metrics
that drive it, the guardrails that stop gaming, and the definitions and events that make each number
trustworthy. Use it before a dashboard, at planning, and when two teams quote different numbers for
the same word.

## Input

**Works best with:** the product, the core journey, and the outcome the business cares about.
**Also useful:** current dashboards, event names, segment definitions, and known guardrails.

Anything supplied with the invocation itself — text after the skill name, a pasted context dump, or
an appended `ARGUMENTS:` line — counts as answers already given. Use it and skip whatever it covers;
don't re-ask.

**Arriving empty-handed? That works too.** The skill asks for one outcome and one journey, then
drafts a three-level tree and marks unknown definitions `[NEEDS SOURCE]`.

**Example invocation:** `Metric tree for self-serve activation: weekly active workspaces, onboarding funnel, guardrails.`

## Key Concepts

**The north star is an outcome, not a revenue line.** It should move when customers get value and
predict the business result. "Weekly active workspaces that assigned a job" beats "page views."

**The tree has three levels.**
- **North star:** the outcome.
- **Inputs:** 3–5 levers that mathematically or causally drive it (acquisition, activation,
  frequency, retention, expansion).
- **Guardrails:** what must not degrade (quality, latency, support load, margin, safety).

**Every metric has a definition, owner, source, and segment.** Formula, window, population,
exclusions, and the event or table behind it. "Active user" without these is a debate, not a metric.

**Leading vs. lagging.** Leading inputs change within days (first action, invite, setup); lagging
outcomes change over weeks (retention, revenue). Manage the leading; report the lagging.

**One primary segment at a time.** Aggregate metrics hide the segment that is failing. Name the
segments that matter and report them separately.

**Instrumentation is part of the tree.** Each input links to events from `analytics-instrumentation`.
If the event does not exist, the metric is a plan, not a number.

**Gaming is a design flaw.** A volume target invites low-quality volume. Pair every input with a
guardrail and a quality check.

## Application

1. **Name the outcome.** One sentence; the customer value and the business result.
2. **Write the north star.** Formula, window, population, exclusions, owner, source.
3. **Choose 3–5 inputs.** Show the causal or mathematical link; avoid a flat list of every metric.
4. **Add guardrails.** Quality, latency, support, margin, safety.
5. **Define segments.** Which segments must not be hidden by the average?
6. **Link instrumentation.** Event names and owners; flag missing events.
7. **Set review cadence and thresholds.** Weekly inputs, monthly outcome, alert thresholds.
8. **Retire metrics.** A metric nobody acts on is noise; remove it.

## Examples

**SaaS — Fieldlight activation tree.** North star: weekly workspaces that assigned a job. Inputs:
trial-to-workspace conversion, checklist completion, time-to-first-job, invite rate. Guardrails:
assignment p95, support contacts, refund rate. Segments: crew size, dispatch vs. field-only.
Events: `onboarding_started`, `checklist_step_completed`, `first_job_assigned`.

**Life sciences — Brightwater trial operations.** North star: studies with on-time visit completion.
Inputs: site activation time, schedule-template adoption, coordinator time per visit, query rate.
Guardrails: data-integrity exceptions, audit findings, patient-safety events (zero). Segments:
study phase, site type. Events: `visit_schedule_opened`, `visit_scheduled`, `visit_schedule_failed`.

## Common Pitfalls

- **Metric soup.** Forty metrics, no decision. Fix: one north star, 3–5 inputs.
- **Vanity north star.** Page views or registered users. Fix: an outcome tied to value.
- **Undefined terms.** "Active" differs by team. Fix: formula, window, population, source, owner.
- **No guardrails.** Growth bought with quality or margin. Fix: pair each input with a guardrail.
- **Aggregate-only.** A failing segment hides in the average. Fix: name and report segments.
- **Dashboard before definition.** The chart is built on unstable events. Fix: define, instrument, then chart.

## References

- `../analytics-instrumentation/SKILL.md` — the events behind the tree
- `../okr-outcomes/SKILL.md` — the goals the tree serves
- `../usage-data-investigation/SKILL.md` — diagnosing movement
- `../launch-metrics/SKILL.md` — launch-specific metrics
- `../business-health-diagnostic/SKILL.md` — finance and retention health
