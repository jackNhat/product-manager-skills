---
name: api-contract
description: "Define an API or integration contract: resources, errors, auth, rate limits, versioning, compatibility, and deprecation. Use when a product exposes an API, webhooks, or partner integration."
intent: Make the interface a reviewable contract with named consumers and a compatibility policy, instead of an implementation detail discovered by integrators.
type: component
---

# API Contract

## Purpose

Produce the contract an integrator can build against and a team can change safely: who consumes
it, what resources and events exist, what errors mean, how auth and quotas work, and what counts as
a breaking change. Use it before a public API, partner integration, webhook, or platform surface
ships.

## Input

**Works best with:** the integration job, the consumers, and the data they need.
**Also useful:** existing endpoints, auth model, traffic estimates, partner contracts, and the
deprecation policy.

Anything supplied with the invocation itself — text after the skill name, a pasted context dump, or
an appended `ARGUMENTS:` line — counts as answers already given. Use it and skip whatever it covers;
don't re-ask.

**Arriving empty-handed? That works too.** The skill asks for one consumer, one job, and one
resource, then drafts a minimal contract and marks unknown limits `[NEEDS SOURCE]`.

**Example invocation:** `Contract for a jobs webhook: partners need job.assigned and job.completed, retries, HMAC, 90-day deprecation.`

## Key Concepts

**A contract is a promise to consumers, not a description of your database.** Name each consumer
and the job they do. If no consumer needs a field, it is not in the contract.

**Resources and operations.** For each resource: identity, fields and types, required/optional,
nullability, create/read/update/delete semantics, pagination, filtering, and idempotency keys.

**Events and webhooks.** Event name, trigger, payload schema, ordering, at-least-once vs.
exactly-once, retry policy, signature, and replay window. Consumers must tolerate duplicates.

**Errors are part of the contract.** Stable machine-readable codes, HTTP status, retryable or not,
user-safe message, and correlation ID. "400 Bad Request" with free text is not a contract.

**Auth and quotas.** Authentication method, scopes/permissions, tenant boundary, rate limits, burst
limits, quota headers, and what happens at the limit (429 with retry-after, not a silent failure).

**Versioning and compatibility.** Version in the path or media type, never silently. Define
additive (safe) vs. breaking (new version) changes. Breaking includes removing/renaming a field,
tightening validation, changing an enum's meaning, and changing error codes.

**Deprecation is a plan.** Announcement window, sunset date, migration guide, dual-run period,
telemetry on old-version usage, and the final shutoff. Reuse `eol-*` for the customer comms.

**Contract tests.** The schema is tested against fixtures, not eyeballed. A consumer-driven contract
test fails the build before an integrator discovers the break.

## Application

1. **Name consumers and jobs.** One row per consumer; no anonymous "the market."
2. **List resources and operations.** Fields, types, nullability, pagination, idempotency.
3. **Define events.** Payload, ordering, retries, signature, replay.
4. **Write the error table.** Code, status, retryable, message, remediation.
5. **Set auth, scopes, tenancy, and quotas.** Include limit behavior.
6. **Pick a versioning and compatibility policy.** List what counts as breaking.
7. **Write the deprecation plan.** Dates, migration path, telemetry.
8. **Add contract tests and a changelog.** CI must fail on a breaking diff.

## Examples

**SaaS — Fieldlight public API.** Consumers: partner dispatch integrations. Resources: jobs,
technicians, assignments. `POST /v1/jobs` requires `Idempotency-Key`; duplicate returns the original.
Webhook `job.assigned` is at-least-once, HMAC-signed, retries 5× with backoff, replay window 7 days.
Errors: `job_not_found` (404, no retry), `technician_unavailable` (409, retry after reassignment).
Quota: 600 req/min per workspace, 429 with `Retry-After`. Breaking change → `/v2`; fields are only
added in v1. Deprecation: 90-day notice, usage telemetry, dual-run.

**Industrial — Northfield telemetry API.** Consumers: plant historians and partner dashboards.
Resources: devices, readings, alarms. Readings are append-only and idempotent by `reading_id`.
Alarms use `alarm.raised`/`alarm.cleared` with a 30-day replay. Auth is mTLS plus device scopes;
quota is per gateway. Versioning is media-type (`application/vnd.northfield.v2+json`) because
plant integrations pin URLs. Deprecation needs an on-site migration window, not a 30-day email.

## Common Pitfalls

- **Contract by implementation.** The docs are generated after the code and omit errors. Fix:
  contract first, tests against it.
- **Silent breaking change.** Renaming a field in place. Fix: versioning policy plus a breaking-diff
  CI check.
- **Retry amplification.** Consumers retry a non-idempotent write. Fix: idempotency keys and an
  explicit retryable/not table.
- **No quota behavior.** The first 429 is a surprise. Fix: publish limits and headers before launch.
- **Webhook without replay.** A missed event is lost forever. Fix: replay window and signature.
- **Deprecation without telemetry.** You cannot prove who still calls v1. Fix: per-version usage.

## References

- `../nonfunctional-requirements/SKILL.md` — security, privacy, SLO, platform envelope
- `../prd-development/SKILL.md` — where the contract is declared
- `../release-readiness/SKILL.md` — contract tests as a release gate
- `../eol-process/SKILL.md` — customer comms for a sunset
- `../build-buy-partner/SKILL.md` — vendor/partner integration risk
