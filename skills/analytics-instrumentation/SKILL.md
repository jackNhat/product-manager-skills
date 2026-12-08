---
name: analytics-instrumentation
description: Design an event taxonomy and tracking plan tied to decisions, with identity keys, property types, QA, and PII rules. Use when a metric question has no trustworthy events behind it.
intent: Make product questions answerable by specifying the events, properties, and identity model before analysis, instead of guessing from dashboards after launch.
type: component
---

# Analytics Instrumentation

## Purpose

Produce the tracking plan that lets a team answer its product questions: which events fire, when,
with which properties, under which identity model, and who owns each definition. Use it before
launch, when a metric is contested, and whenever `usage-data-investigation` finds that the events
cannot support the question.

## Input

**Works best with:** the decisions and metrics the team needs, plus the core user journeys.
**Also useful:** the current event names, the analytics tool, identity/login model, and known PII.

Anything supplied with the invocation itself — text after the skill name, a pasted context dump, or
an appended `ARGUMENTS:` line — counts as answers already given. Use it and skip whatever it covers;
don't re-ask.

**Arriving empty-handed? That works too.** The skill asks for one decision, one journey, and the
identity model, then drafts a minimal plan and flags every definition that needs an owner.

**Example invocation:** `Tracking plan for self-serve onboarding: activation, invite, first integration; anonymous-to-known identity.`

## Key Concepts

**Events exist to answer a decision.** If no decision changes when an event fires, delete it.

**One naming convention.** Default `object_action` in snake_case (`job_assigned`,
`checkout_started`). Pick one and enforce it; mixed casing is how two teams ship the same event twice.

**Every event row has:** name, trigger, properties (with types), identity key, owner, decision it
serves, and retention/PII class. A name without a trigger and an owner is not a definition.

**Identity model.** Anonymous ID → user ID → account/tenant ID. State when the stitch happens and
what happens to pre-login events. Without this, funnels silently drop anonymous users.

**Properties are a schema, not a junk drawer.** Stable names, explicit types, enums for categorical
values, no free-text PII. Version a property when its meaning changes; never redefine in place.

**Instrumentation QA is part of the plan.** Events must be tested for firing, deduplication,
property presence, and stable definition across releases. "The dashboard looks plausible" is not QA.

**PII and consent.** Classify every property (none, pseudonymous, sensitive). Never put emails,
names, or health data in event properties when an ID will do. Honor consent and deletion.

## Application

1. **Start from decisions.** List 3–7 questions the team will act on. Delete metrics with no owner.
2. **Map the journey.** Name the moments that separate success from failure (viewed, started,
   completed, failed, invited, upgraded).
3. **Name events** with the convention. One event per moment; no catch-all `button_clicked`.
4. **Define properties** with types and enums. Mark required vs optional.
5. **Set identity.** Anonymous → user → account; document the stitch and the fallback.
6. **Assign owners and PII class.** Every event has one owner and one retention rule.
7. **Write QA checks.** Firing test, duplicate test, property test, and a weekly volume check.
8. **Hand off to analysis.** Give `usage-data-investigation` the event names and definitions; it
   should not reverse-engineer them from a dashboard.

## Examples

**SaaS — Fieldlight activation.** Decision: "Does the guided checklist shorten time-to-first-job?"
Events: `onboarding_started`, `checklist_step_completed`, `first_job_assigned`; identity stitches
anonymous trial → workspace at signup; properties include `step_id` (enum) and `elapsed_seconds`
(number); no email in properties. QA: fire in staging, dedupe by `event_id`, assert `step_id`
never null.

**Life sciences — Brightwater Trialpath.** Decision: "Where do site coordinators abandon visit
scheduling?" Events: `visit_schedule_opened`, `visit_slot_selected`, `visit_scheduled`,
`visit_schedule_failed`; identity is pseudonymous site-user ID, never patient ID; properties carry
`study_id` and `visit_type` only. PII class: sensitive-adjacent; retention 24 months; access logged.

## Common Pitfalls

- **Vanity events.** `page_viewed` everywhere, no decision. Fix: tie each event to a question.
- **PII in properties.** Emails, names, free-text notes. Fix: IDs plus a lookup, never raw PII.
- **Unstable definitions.** `active_user` changes meaning per team. Fix: one owner, one definition,
  versioned when it changes.
- **No identity stitch.** Anonymous and logged-in funnels never join. Fix: document the stitch.
- **Ship first, instrument later.** The launch produces no baseline. Fix: instrumentation is a
  release-readiness check, not a follow-up.
- **Event sprawl.** Hundreds of one-off events. Fix: a reviewed plan and a deprecation list.

## References

- `../usage-data-investigation/SKILL.md` — consumes the plan
- `../product-metrics-tree/SKILL.md` — the metrics the events must serve
- `../prd-development/SKILL.md` — where instrumentation is declared
- `../nonfunctional-requirements/SKILL.md` — privacy and retention constraints
- `../release-readiness/SKILL.md` — instrumentation as a launch gate
