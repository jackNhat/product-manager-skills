# Worked example — Brightwater trial operations tree (life sciences)

**North star:** studies with on-time visit completion.
Formula: studies where ≥90% of scheduled visits completed within the protocol window / active
studies. Owner: Clinical PM. Source: Trialpath warehouse, audited monthly.

| Input | Formula | Link | Leading |
|---|---|---|---|
| Site activation time | days from site selection to first patient | capacity | yes |
| Schedule-template adoption | sites using a template / active sites | efficiency | yes |
| Coordinator time per visit | median minutes to schedule | efficiency | yes |
| Query rate | queries per 100 visits | quality | no |

**Guardrails:** data-integrity exceptions (zero unresolved), audit findings, patient-safety events
(zero). **Segments:** study phase (1–3), site type (academic, community).

**Events:** `visit_schedule_opened`, `visit_slot_selected`, `visit_scheduled`, `visit_schedule_failed`.
Patient identifiers never enter the event stream.

**Review:** monthly, with the clinical operations lead; a safety event stops the review and triggers
an incident, not a metric discussion.
