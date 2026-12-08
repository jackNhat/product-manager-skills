# Worked example — Fieldlight activation (SaaS)

**Decision:** does the guided checklist shorten time-to-first-assigned-job?

| Event | Trigger | Required properties | Identity | PII | Owner |
|---|---|---|---|---|---|
| `onboarding_started` | Trial user opens the checklist | `source` (enum: invite, ads, partner) | anonymous | none | Growth PM |
| `checklist_step_completed` | User completes a step | `step_id` (enum), `elapsed_seconds` (number) | user | none | Growth PM |
| `first_job_assigned` | First job is assigned in the workspace | `workspace_id` (string), `job_type` (enum) | account | none | Dispatch PM |
| `onboarding_abandoned` | 24 h with no step after start | `last_step_id` (enum) | anonymous | none | Growth PM |

**Identity:** anonymous trial ID at first visit; stitch to user and workspace at signup. Pre-login
events attach on stitch; if the user never signs up, they stay anonymous and out of the activation
funnel.

**QA:** staging fire test; `event_id` dedupe; `step_id` not null; weekly volume check. A step name
cannot change without a version bump.

**What this buys:** the team can compare time-to-first-job for checklist vs. non-checklist cohorts
without asking engineering for a query.
