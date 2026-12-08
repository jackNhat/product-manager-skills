# Worked example — Northfield telemetry API (industrial)

**Consumers:** plant historians, two partner dashboards, and field service laptops.

| Resource | Identity | Key fields | Operations | Idempotency |
|---|---|---|---|---|
| Device | `device_id` | `model`, `firmware`, `site_id` | read, list | n/a |
| Reading | `reading_id` | `device_id`, `metric`, `value`, `unit`, `recorded_at` | append, read | `reading_id` |

**Events:** `alarm.raised`, `alarm.cleared`, `device.offline`. At-least-once with a 30-day replay;
mTLS plus device scopes. Payloads are versioned by media type
(`application/vnd.northfield.v2+json`) because plant integrations pin URLs.

**Errors:** `device_unknown` (404), `reading_conflict` (409, duplicate `reading_id`),
`gateway_quota_exceeded` (429, retry after the next gateway window).

**Compatibility:** additive fields only within v2. A unit change is breaking: a plant historian
would silently compare °C to °F. Deprecation requires an on-site migration window and a dual-run
period, not a 30-day email.

**Why the stricter scheme:** a URL change breaks a PLC integration that nobody can update remotely;
the contract has to be replaceable without moving the endpoint.
