---
name: ai-product-evals
description: "Evaluate a shipped AI feature with golden, adversarial, and regression sets plus online quality, cost, latency, and drift. Use before launch or a model change."
intent: Give the PM a repeatable evaluation loop for model behavior, instead of demo-based confidence or a single accuracy number.
type: component
---

# AI Product Evals

## Purpose

Define how a shipped AI feature is judged: the eval sets, the rubric, the online signals, the cost
and latency budgets, the drift triggers, and who reviews. Use it before an AI feature ships, after a
model or prompt change, and when support starts seeing confident wrong answers.

## Input

**Works best with:** the AI feature, the user job, and the failure that would be unacceptable.
**Also useful:** example inputs, model/provider, latency and cost budget, human review capacity, and
privacy constraints.

Anything supplied with the invocation itself — text after the skill name, a pasted context dump, or
an appended `ARGUMENTS:` line — counts as answers already given. Use it and skip whatever it covers;
don't re-ask.

**Arriving empty-handed? That works too.** The skill asks for one job, one unacceptable failure, and
one real input, then drafts a Light eval with a golden set of five cases.

**Example invocation:** `Evals for a support reply drafter: must cite the policy, no refund promises, p95 < 4 s.`

## Key Concepts

**An eval is a decision, not a score.** Name the decision it gates: ship, model upgrade, prompt
change, expand to a segment, or roll back.

**Three offline sets.**
- **Golden:** representative real inputs with expected behavior or a graded rubric.
- **Adversarial:** prompt injection, out-of-scope requests, ambiguous input, missing data, hostile
  language, PII bait.
- **Regression:** every past production failure, added permanently.

**Grade behavior, not vibes.** Use a rubric with observable criteria (factual, cited, refuses
unsafe request, asks for missing input, stays in scope) and a pass threshold. For open-ended output,
pair human review with a model judge calibrated against human labels; never trust the judge alone.

**Online quality is part of the eval.** Acceptance rate, edit distance on drafts, escalation rate,
correction rate, thumbs-down with reason, and "user asked again" rate. A golden set can pass while
real users fail.

**Cost and latency are quality.** Track cost per request, cost per accepted outcome, p95 latency, and
gross-margin impact. A feature that is correct but unaffordable is not shippable.

**Tracing must redact.** Store inputs/outputs with PII redaction and access control. The eval set is
production data; treat it as such.

**Drift is expected.** Model updates, prompt changes, data shifts, and adversarial pressure move
quality. Set triggers: a drop in online acceptance, a spike in escalations, a provider model change,
or a new failure class.

## Application

1. **Name the decision and the unacceptable failure.** One sentence each.
2. **Build the golden set.** 20–50 real cases for Standard; 5 for Light; stratify by segment.
3. **Add adversarial cases.** Injection, out-of-scope, missing data, PII bait, ambiguous requests.
4. **Write the rubric.** Observable pass/fail criteria plus a threshold.
5. **Choose the judge.** Human review for high-stakes; model judge calibrated to human labels for scale.
6. **Define online signals.** Acceptance, edit, escalation, correction, repeat-ask.
7. **Set cost and latency budgets.** Per request and per accepted outcome.
8. **Add tracing with redaction and access control.**
9. **Set drift triggers and a review cadence.** Re-run on model/prompt change and monthly.
10. **Add every production failure to the regression set.**

## Examples

**SaaS — Fieldlight support reply drafter.** Unacceptable: promises a refund not in policy.
Golden 30 real tickets; adversarial 10 (refund demand, legal threat, PII bait, non-English, empty
order); rubric: cites policy, no unauthorized promise, asks for missing order ID, stays in scope.
Online: acceptance rate, edit distance, escalation to human, correction rate. Budget: <$0.02 per
draft, p95 < 4 s. Drift trigger: acceptance drops 5 points or a policy change lands.

**Life sciences — Brightwater protocol extractor.** Unacceptable: invents an eligibility criterion.
Golden 25 protocols with expert-labeled fields; adversarial 10 (missing appendix, contradictory
criteria, scanned PDF, out-of-scope study); rubric: every extracted field cites a source span, no
invention, abstains when uncertain. Online: expert correction rate, abstention rate, time saved.
Budget: p95 < 10 s, cost per extraction. Drift: new protocol template or model change triggers a
full re-run. Human review is mandatory for high-risk fields.

## Common Pitfalls

- **Demo-based confidence.** Five happy examples and a launch. Fix: golden + adversarial sets.
- **One accuracy number.** Hides unsafe failures. Fix: behavior rubric with a must-pass safety gate.
- **Judge without calibration.** The model judge rewards verbosity. Fix: calibrate to human labels.
- **No online signal.** Offline passes, users hate it. Fix: acceptance and correction metrics.
- **Cost discovered at scale.** Fix: per-request and per-outcome budgets.
- **Unredacted traces.** Production PII in an eval tool. Fix: redaction and access control.
- **Frozen eval set.** It stops representing users. Fix: add failures monthly; retire stale cases.

## References

- `../agent-orchestration-advisor/SKILL.md` — evals for internal PM agent workflows
- `../analytics-instrumentation/SKILL.md` — online events and identity
- `../nonfunctional-requirements/SKILL.md` — privacy, latency, SLO
- `../test-strategy/SKILL.md` — regression and release gates
- `../incident-response/SKILL.md` — when an AI feature fails in production
