# Product metrics tree

## North star

| Field | Value |
|---|---|
| Metric | [name] |
| Formula | [numerator / denominator] |
| Window | [7/28 days] |
| Population | [accounts/users] |
| Exclusions | [internal/test] |
| Owner | [name] |
| Source | [dashboard/table] |

## Inputs

| Input | Formula | Link to north star | Leading? | Owner | Event/source |
|---|---|---|---|---|---|
| [input] | [formula] | [causal/mathematical] | [yes/no] | [name] | [event] |

## Guardrails

| Guardrail | Threshold | Consequence if breached | Owner |
|---|---|---|---|
| Quality | [threshold] | [action] | [name] |
| Latency / SLO | [threshold] | [action] | [name] |
| Support load | [threshold] | [action] | [name] |
| Margin | [threshold] | [action] | [name] |
| Safety | zero | stop | [name] |

## Segments

| Segment | Why it matters | Report separately? |
|---|---|---|
| [segment] | [risk/opportunity] | [yes/no] |

## Review

- Cadence: [weekly inputs / monthly outcome]
- Alert thresholds:
- Retired metrics:

## Instrumentation gaps

| Metric | Missing event/definition | Owner | Due |
|---|---|---|---|
| [metric] | [event] | [name] | [date] |
