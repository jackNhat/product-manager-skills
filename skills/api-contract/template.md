# API contract sheet

## Consumers

| Consumer | Job | Version | Contact / owner |
|---|---|---|---|
| [name] | [job] | [v1] | [name] |

## Resources

| Resource | Identity | Fields (type, required, nullable) | Operations | Pagination | Idempotency |
|---|---|---|---|---|---|
| [resource] | [id] | [field: type, req/opt, null?] | [CRUD] | [cursor/page] | [key/header] |

## Events / webhooks

| Event | Trigger | Payload schema | Ordering | Delivery | Retry | Signature | Replay |
|---|---|---|---|---|---|---|---|
| `object.action` | [trigger] | [fields] | [none/per-key] | [at-least-once] | [policy] | [HMAC] | [window] |

## Errors

| Code | HTTP | Retryable | Meaning | Remediation |
|---|---|---|---|---|
| `code` | [status] | [yes/no] | [meaning] | [what to do] |

## Auth, tenancy, quotas

- Auth method:
- Scopes / roles:
- Tenant boundary:
- Rate limit / burst / quota headers:
- Behavior at the limit:

## Versioning and compatibility

- Scheme: [path / media type]
- Additive (safe):
- Breaking (new version):
- Deprecation window and migration path:
- Per-version usage telemetry:

## Verification

- [ ] Contract tests pass in CI
- [ ] Breaking-diff check fails the build
- [ ] Error codes are stable and documented
- [ ] Webhook duplicate/replay test passes
- [ ] Quota and 429 behavior tested
- [ ] Deprecation telemetry exists before announcing
