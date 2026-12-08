---
name: nonfunctional-requirements
description: "Specify performance, reliability, security, privacy, accessibility, localization, and platform requirements. Use when a PRD or launch needs testable quality requirements."
intent: Turn vague "fast, secure, scalable" into a small set of measurable quality requirements with a verification method and an owner.
type: component
---

# Non-Functional Requirements

## Purpose

Produce the quality-requirements sheet a software team can build and test against: performance,
reliability, security, privacy, accessibility, localization, platform envelope, permissions, and
offline behavior. Use it before a PRD is considered ready, before a launch gate, and whenever a
team says "we'll handle security/performance later."

## Input

**Works best with:** the product or feature, its core user journeys, and the platforms it runs on.
**Also useful:** expected scale, data classes, regulated markets, existing SLOs, and the launch date.

Anything supplied with the invocation itself — text after the skill name, a pasted context dump, or
an appended `ARGUMENTS:` line — counts as answers already given. Use it and skip whatever it covers;
don't re-ask.

**Arriving empty-handed? That works too.** The skill asks for one core journey, the platform, and
the data class, then drafts a Light sheet and marks every unknown `[NEEDS SOURCE]`.

**Example invocation:** `NFR sheet for self-serve onboarding on web and iOS: p95 first action, SSO, GDPR, WCAG AA.`

## Key Concepts

**A quality attribute is not a feature.** "SSO" is a feature; "an admin can enforce SSO for all
users in under 5 minutes, verified in staging" is a requirement.

**Every requirement needs five parts:** attribute, target, condition, verification, owner. Without
a condition ("p95 under 300 ms at 2× current peak") and a verification ("load test in staging"),
it is a wish.

**Right-size the sheet (Level 1/2/3).**
- **Level 1 — Light:** the core journey plus the legal/platform gates that can block launch.
- **Level 2 — Standard:** all attributes below with one or two targets each. The default.
- **Level 3 — Heavy:** per-journey SLOs, threat model, DPIA, accessibility audit, locale matrix,
  and a capacity plan. Use for regulated, high-scale, or safety-relevant products.

Never default to Level 3. A small internal tool with a Light sheet beats a blank Heavy template.

**Reliability language.** SLI = what you measure (success rate, latency). SLO = the target
(99.9% of requests succeed over 30 days). Error budget = 100% − SLO; burn it deliberately.

**Security and privacy are acceptance conditions, not optimizations.** Define data classes,
authentication and authorization, tenant isolation, secrets handling, retention and deletion, and
the review gate. "Add authz later" is how an unauthenticated endpoint ships.

**Accessibility, localization, platform, permissions, offline** each get a row only when the
product surface makes them relevant. A CLI does not need WCAG; a consumer mobile app does.

## Application

1. **Name the journeys.** Pick at most three core journeys; every target hangs off one.
2. **Set the level.** Light, Standard, or Heavy; state why.
3. **Fill one row per attribute.** Use the template. For each: target, condition, verification,
   owner, and the failure mode if missed.
4. **Reliability:** define one SLI and SLO per core journey, plus the alert that fires on burn.
5. **Security/privacy:** list data classes, authn/authz, tenancy, secrets, retention, deletion,
   residency, and the review owner. Mark regulated data explicitly.
6. **Accessibility/localization:** name the standard (WCAG 2.2 AA), the assistive test method, the
   locale matrix, and who verifies.
7. **Platform/offline/permissions:** supported OS/browser/device matrix, store constraints,
   connectivity modes, sync and conflict behavior, role/tenant model, denied-state UX.
8. **Review with engineering and security.** Delete rows nobody will verify; keep the rest.

## Examples

**SaaS — Fieldlight dispatch.** The core journey is "dispatcher assigns a job." Standard level:
p95 assignment under 400 ms at 2× peak; 99.9% monthly success; tenant isolation by workspace;
WCAG 2.2 AA for the dispatch board; no offline writes, read-only cache when the connection drops.
Verification: k6 load test, RBAC integration test, axe + keyboard pass, chaos test for the cache.

**Industrial — Northfield NFA-500 commissioning.** A technician commissions a controller on a
factory floor with intermittent connectivity. Heavy level: local writes queue for 24 hours, sync
conflicts resolve last-writer-wins per field with an audit trail, device credentials rotate every
90 days, and the commissioning flow works offline. Verification: air-gapped bench test, conflict
drill, credential-rotation test.

## Common Pitfalls

- **"Fast" with no percentile or condition.** Fix: p95/p99, at a stated load, on a named journey.
- **Security as a later story.** Fix: authn/authz and tenant isolation are acceptance conditions;
  they cannot be deferred to a hardening sprint.
- **Compliance as a checkbox.** "GDPR done" is not a requirement. Fix: name the data, lawful basis,
  retention, deletion path, and owner.
- **A sheet nobody verifies.** Fix: every row has a verification method; if it cannot be tested,
  it is not a requirement.
- **Heavy by default.** Fix: use the level dial; a Light sheet with three real targets beats a
  blank Heavy template.

## References

- `../prd-development/SKILL.md` — where the sheet is consumed
- `../release-readiness/SKILL.md` — the go/hold gate that checks it
- `../incident-response/SKILL.md` — what happens when an SLO burns
- `../test-strategy/SKILL.md` — how each requirement is verified
- WCAG 2.2 AA: https://www.w3.org/TR/WCAG22/
- Google SRE workbook (SLOs and error budgets): https://sre.google/workbook/
