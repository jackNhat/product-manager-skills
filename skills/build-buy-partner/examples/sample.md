# Worked example — Fieldlight SSO (SaaS)

**Capability:** enterprise SSO with SCIM. **Differentiation:** table stakes. **Deadline:** six weeks,
two enterprise deals blocked.

| Option | 3-year cost | Time to value | Lock-in | Decision |
|---|---|---|---|---|
| Build | 1.5 engineers × 6 months + on-call | 5 months | low | Too slow |
| Buy vendor A | $45K/yr + $20K integration | 4 weeks | 3-year term, 30-day export | Rejected |
| Buy vendor B | $60K/yr + $15K integration | 3 weeks | monthly, standard SAML/SCIM export | **Chosen** |
| Extend | current auth tool lacks SCIM | 3 months | plugin limits | Rejected |

**Why B:** higher year-1 cost, lower 3-year cost after integration and renewal uplift; monthly terms
and standard export reduce lock-in. Security questionnaire passed; SLA 99.9%; references checked.

**Exit plan:** standard SAML, user export, 60-day notice; fallback to the current auth tool for
password login.

**Review trigger:** price increase >10%, SCIM gaps, or acquisition.

**What we give up:** roadmap control over the login experience; accepted because SSO is not why
customers choose Fieldlight.
