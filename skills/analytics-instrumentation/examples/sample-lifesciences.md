# Worked example — Brightwater Trialpath (life sciences)

**Decision:** where do site coordinators abandon visit scheduling, and does a saved-template
shortcut reduce abandonment?

| Event | Trigger | Required properties | Identity | PII | Owner |
|---|---|---|---|---|---|
| `visit_schedule_opened` | Coordinator opens scheduling for a visit | `study_id` (string), `visit_type` (enum) | pseudonymous site user | pseudonymous | Clinical PM |
| `visit_slot_selected` | A slot is chosen | `study_id`, `day_offset` (number) | pseudonymous site user | pseudonymous | Clinical PM |
| `visit_scheduled` | Visit is saved | `study_id`, `visit_type`, `template_used` (bool) | pseudonymous site user | pseudonymous | Clinical PM |
| `visit_schedule_failed` | Save returns an error | `study_id`, `error_code` (enum) | pseudonymous site user | pseudonymous | Clinical PM |

**Identity:** site-user pseudonymous ID. Patient IDs, names, and dates of birth never enter event
properties; the visit record stays in the clinical system with its own access controls.

**Privacy:** pseudonymous, 24-month retention, access logged. A deletion request removes the
user-event link, not the clinical record.

**QA:** staging fire test with a synthetic study; `study_id` and `error_code` never null; a
`template_used` change requires a version note.

**Why the extra care:** an event stream that leaks patient identifiers is a regulatory incident,
not a tracking bug.
