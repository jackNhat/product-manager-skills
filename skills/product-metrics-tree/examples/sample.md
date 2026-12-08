# Worked example — Fieldlight activation tree (SaaS)

**North star:** weekly active workspaces that assigned at least one job.
Formula: workspaces with ≥1 `job.assigned` in the last 7 days / eligible workspaces. Excludes
internal and test workspaces. Owner: Growth PM. Source: product warehouse.

| Input | Formula | Link | Leading |
|---|---|---|---|
| Trial-to-workspace conversion | workspaces created / trials started | acquisition | yes |
| Checklist completion | workspaces completing all steps / started | activation | yes |
| Time-to-first-job | median hours signup → first assignment | activation | yes |
| Invite rate | workspaces inviting ≥1 teammate / activated | expansion | yes |

**Guardrails:** assignment p95 <400 ms; support contacts per 100 accounts; refund rate <2%.
**Segments:** crew size (1–5, 6–50, 50+), dispatch-only vs. field-only.

**Events:** `onboarding_started`, `checklist_step_completed`, `first_job_assigned`, `teammate_invited`.
Missing: `checklist_step_completed` lacks `step_id` in the legacy app; fix before reporting the
funnel by step.

**Review:** weekly inputs, monthly north star; alert if activation drops 3 points week over week.
