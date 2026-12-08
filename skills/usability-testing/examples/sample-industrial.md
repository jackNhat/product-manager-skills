# Worked example — Northfield commissioning panel (industrial)

**Decision:** whether the recovery path is safe enough for field use. **Not proven:** that
technicians will prefer the new panel.

**Participants:** 5 field technicians on a bench NFA-500; two had never used the panel.

| Task | Success | Assistance | Finding |
|---|---|---|---|
| Commission a controller | 4/5 | 1 | One missed the network step |
| Recover from a failed step | 2/5 | 3 | Three opened the manual; no inline recovery |
| Switch to offline mode | 3/5 | 2 | Offline badge was missed |

**Severity:** recovery = blocker for field use (3/5); offline indicator = major (2/5); network step
= major (1/5).

**Synthesis:** observation — technicians left the panel to find recovery; inference — the panel hides
the recovery path. **Change:** inline recovery plus a persistent offline badge. **Not changing:** the
commissioning step order; one miss is not a pattern. **Re-test:** on-site with 5 technicians.

**Why Heavy:** a field technician without recovery stops a line; usability here is operational
safety, not preference.
