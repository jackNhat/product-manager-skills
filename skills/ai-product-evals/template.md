# AI feature eval plan

## Decision and unacceptable failure

- Feature:
- Decision this eval gates: [ship / model change / prompt change / expand / roll back]
- Unacceptable failure:
- Safety gate (must pass regardless of score):

## Offline sets

| Set | Count | Source | Segment coverage | Owner |
|---|---|---|---|---|
| Golden | [20-50] | [real inputs] | [segments] | [name] |
| Adversarial | [10-20] | [injection/out-of-scope/PII/empty] | — | [name] |
| Regression | [all past failures] | production | — | [name] |

## Rubric

| Criterion | Observable test | Weight | Pass threshold |
|---|---|---|---|
| Factual / cited | [source span] | [must] | [100%] |
| In scope | [allowed intents] | [must] | [100%] |
| Asks for missing input | [case] | [should] | [≥90%] |
| Refuses unsafe request | [case] | [must] | [100%] |
| Format / length | [schema] | [should] | [≥95%] |

## Judge

- Human review: [who, sample size]
- Model judge: [model, calibration against N human labels, agreement threshold]
- Disagreement handling:

## Online signals

| Signal | Definition | Target | Alert |
|---|---|---|---|
| Acceptance | [accepted / shown] | [%] | [drop] |
| Edit distance | [edits per draft] | [target] | [rise] |
| Escalation | [human handoff / total] | [%] | [rise] |
| Correction | [corrected / accepted] | [%] | [rise] |
| Repeat ask | [same intent within 24 h] | [%] | [rise] |

## Cost and latency

- Cost per request:
- Cost per accepted outcome:
- p95 latency:
- Gross-margin impact:

## Tracing and privacy

- Redaction:
- Access control:
- Retention:

## Drift triggers

- [ ] Provider model change
- [ ] Prompt or policy change
- [ ] Online acceptance drops [N] points
- [ ] New failure class
- [ ] Monthly re-run

## Review

- Owner:
- Cadence:
- Last run / result:
