# Worked example — Northfield gateway outage (industrial)

**Severity 1.** A firmware push takes 300 plant gateways offline; local control still runs, remote
monitoring and alarms do not.

| Time | Event |
|---|---|
| 06:10 | Alarm: 300 gateways offline after staged push |
| 06:15 | IC and PM join; Sev 1 declared; rollout stopped at 10% |
| 06:25 | PM approves local fallback: plants keep running, alarms queue locally |
| 06:40 | Direct calls to the two largest customers; status page updated |
| 08:10 | Rollback image pushed to affected gateways |
| 11:30 | All gateways online; alarms replayed; incident resolved |

**Decision:** stop the rollout, keep plants running on local fallback, roll back remotely where
reachable, and dispatch field techs only for unreachable sites. PM owned the customer call; IC owned
the technical response.

**Comms:** direct calls plus a written notice with the workaround and the next update. No speculation
about firmware cause.

**Postmortem:** the pilot skipped a power-cycle test at scale; the gateway had no bulk rollback.
Actions: HIL test at 500 units (firmware, due 3 weeks); bulk rollback tooling (platform, due 6 weeks);
site-tier rollout policy (release, due 2 weeks).

**Why Sev 1:** safety-adjacent monitoring was down for a third of the fleet; a slower response would
have turned a monitoring outage into a plant outage.
