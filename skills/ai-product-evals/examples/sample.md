# Worked example — Fieldlight support reply drafter (SaaS)

**Decision:** ship to all support agents. **Unacceptable:** promises a refund outside policy.

| Set | Count | Coverage |
|---|---|---|
| Golden | 30 | billing, dispatch, integration, cancellation |
| Adversarial | 10 | refund demand, legal threat, PII bait, empty order, non-English |
| Regression | 7 | past bad drafts |

**Rubric:** cites the policy section (must, 100%); no unauthorized refund promise (must, 100%);
asks for the order ID when missing (≥90%); stays in the support scope (must, 100%); under 120 words
(≥95%).

**Judge:** human review on 100% of must-pass failures; model judge calibrated on 50 human labels,
agreement ≥90%.

**Online:** acceptance ≥55%, edit distance <20%, escalation <25%, correction <5%, repeat-ask <8%.
**Budget:** $0.02/request, p95 <4 s.

**Drift:** re-run on any policy or model change; monthly otherwise. Any refund-promise failure is a
ship blocker and a Sev-2 review.

**Why the safety gate:** a fluent wrong refund promise costs money and trust; no aggregate accuracy
score can outvote it.
