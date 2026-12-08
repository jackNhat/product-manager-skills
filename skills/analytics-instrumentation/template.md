# Tracking plan

## Decisions

| # | Question | Decision it changes | Metric | Owner |
|---|---|---|---|---|
| 1 | [question] | [decision] | [metric] | [name] |

## Identity model

- Anonymous ID: [source]
- User ID: [source]
- Account / tenant ID: [source]
- Stitch point: [when anonymous becomes known]
- Pre-login events: [kept / dropped / attached on stitch]

## Events

| Event | Trigger | Required properties (type) | Optional | Identity | PII class | Owner | Decision |
|---|---|---|---|---|---|---|---|
| `object_action` | [exact moment] | `prop` (string/enum/number) | [list] | anon/user/account | none/pseudonymous/sensitive | [name] | [decision] |

## QA

- [ ] Event fires in staging with the expected properties
- [ ] Duplicate delivery is deduplicated (`event_id`)
- [ ] Required properties are never null
- [ ] Definition has an owner and a version
- [ ] Volume is within the expected order of magnitude
- [ ] PII review passed; retention set

## Deprecations

| Event | Replaced by | Remove after | Owner |
|---|---|---|---|
| [event] | [event] | [date] | [name] |
