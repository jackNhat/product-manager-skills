# Worked example — Fieldlight jobs API (SaaS)

**Consumers:** three dispatch partners and one internal mobile app.

| Resource | Identity | Key fields | Operations | Idempotency |
|---|---|---|---|---|
| Job | `job_id` (string) | `status` (enum), `customer_id`, `scheduled_at` (ISO-8601), `technician_id` (nullable) | create, read, list, cancel | `Idempotency-Key` on create |

**Events:** `job.assigned`, `job.completed`, `job.cancelled`. At-least-once; HMAC-SHA256 signature;
5 retries with exponential backoff; 7-day replay. Consumers must dedupe by `event_id`.

**Errors:** `job_not_found` (404, no retry), `technician_unavailable` (409, retry after
reassignment), `rate_limited` (429, retry with `Retry-After`).

**Quota:** 600 requests/min per workspace; burst 60; headers `X-RateLimit-Remaining` and
`Retry-After`. At the limit, reject with 429, never silently drop.

**Versioning:** `/v1` in the path. Additive fields are safe; removing/renaming a field, tightening
validation, or changing an enum's meaning requires `/v2`. 90-day deprecation with per-version usage
telemetry and a migration guide.

**Why this is a contract:** a partner can implement create, retry, dedupe, and error handling
without reading our code; a breaking change fails our CI before it reaches them.
