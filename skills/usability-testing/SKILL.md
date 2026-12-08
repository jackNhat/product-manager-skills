---
name: usability-testing
description: Plan and run moderated usability tests with tasks, consent, severity, and a decision. Use when a prototype or flow needs evidence that people can complete it.
intent: Replace opinion and demo confidence with observed task performance, while protecting participants and separating usability from demand.
type: workflow
---

# Usability Testing

## Purpose

Run a small, honest usability test: define the tasks, recruit the right participants, moderate
without leading, record what happened, rate severity, and decide what to change. Use it on a
prototype, a new flow, or a released feature that support says is confusing.

## Input

**Works best with:** the prototype or flow, the user segment, and the decision the test informs.
**Also useful:** the tasks, the current design, known support complaints, and consent requirements.

Anything supplied with the invocation itself — text after the skill name, a pasted context dump, or
an appended `ARGUMENTS:` line — counts as answers already given. Use it and skip whatever it covers;
don't re-ask.

**Arriving empty-handed? That works too.** The skill asks for one flow and one user goal, then drafts
a 5-participant Light test with three tasks.

**Example invocation:** `Test the new job-assignment flow with 6 dispatchers; can they assign and reschedule without help?`

## Key Concepts

**Usability is not demand.** A participant completing a task proves the interface is learnable, not
that anyone will buy. Say which question you are answering.

**Five participants per homogeneous segment finds most severe issues.** More is better for
quantification; fewer is fine for a Light test. Never generalize from one segment to another.

**Tasks, not opinions.** "Assign this job to the nearest technician" is a task. "Do you like it?" is
not. Ask participants to think aloud; do not teach the interface during the task.

**Moderator neutrality.** Read the task, then stop talking. Do not point, explain, or rescue unless
the participant is stuck for a defined time. A rescued task is a failed task with a note.

**Measure what matters:** task success (unassisted), time on task, errors, assistance needed, and a
single ease question (SEQ: 1–7). Record quotes and observed confusion.

**Severity:** blocker (cannot complete), major (completes with difficulty or assistance), minor
(cosmetic/slow), observation (preference). Rank fixes by severity × frequency.

**Consent and privacy.** Explain recording, purpose, retention, and withdrawal. Get consent before
recording. Do not collect more PII than needed; delete raw recordings on a stated date.

**Synthesis separates observation from inference.** "Three participants looked for the button in the
header" is observation. "The header is the wrong place" is inference. Label both.

## Application

1. **State the decision.** What will change based on the result?
2. **Pick the segment and sample.** 5–8 per homogeneous segment; recruit real users.
3. **Write 3–5 tasks.** Real goal, realistic data, no UI vocabulary.
4. **Prepare consent and recording.** Purpose, retention, withdrawal, PII handling.
5. **Pilot with one participant.** Fix the script, not the product.
6. **Run sessions.** Read the task, stay quiet, record success/assistance/errors/time/SEQ.
7. **Rate severity and frequency.** Blocker/major/minor; count participants.
8. **Synthesize:** observations, inferences, what to change, what not to change.
9. **Decide and hand off.** Design fix, re-test, or accept; link to the backlog.

## Examples

**SaaS — Fieldlight assignment flow.** Six dispatchers, tasks: assign a job, reschedule, find why a
technician is unavailable. Result: 5/6 assigned unassisted; 4/6 looked for reschedule in the job
menu, not the calendar; 2 needed help with the unavailability reason. Severity: reschedule discovery
major; reason copy major; icon minor. Decision: move reschedule to the job header, rewrite the
reason, re-test with 5.

**Industrial — Northfield commissioning panel.** Five technicians on a bench unit, tasks: commission
a controller, recover from a failed step, switch to offline mode. Result: 4/5 commissioned; 3/5
could not recover without the manual; 2/5 missed the offline indicator. Severity: recovery blocker
for field use; indicator major. Decision: add an inline recovery path and a persistent offline
badge; re-test on-site.

## Common Pitfalls

- **Leading the participant.** "Try the blue button" invalidates the task. Fix: script + silence.
- **Demo, not test.** The designer drives. Fix: participant drives, moderator reads tasks.
- **Friends and colleagues.** They are not the segment. Fix: recruit real users.
- **Opinion questions.** "Do you like it?" Fix: task success and observed behavior.
- **No consent.** Recording without permission. Fix: written consent, retention, withdrawal.
- **One participant generalizes.** Fix: report counts and segment, not universals.
- **No decision.** A report nobody acts on. Fix: severity-ranked fixes and a re-test.

## References

- `../discovery-interview-prep/SKILL.md` — interview craft
- `../storyboard/SKILL.md` — artifacts to test
- `../pol-probe/SKILL.md` — demand vs. usability
- `../analytics-instrumentation/SKILL.md` — post-launch behavioral evidence
- `../test-strategy/SKILL.md` — system-level acceptance
