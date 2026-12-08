# Worked example — Brightwater protocol extractor (life sciences)

**Decision:** expand from pilot to three studies. **Unacceptable:** invents an eligibility criterion.

| Set | Count | Coverage |
|---|---|---|
| Golden | 25 | phase 1–3 protocols, oncology and rare disease |
| Adversarial | 10 | missing appendix, contradictory criteria, scanned PDF, out-of-scope study |
| Regression | 12 | expert-corrected errors |

**Rubric:** every extracted field cites a source span (must, 100%); no invented criterion (must,
100%); abstains when the text is ambiguous (must, 100%); field-level F1 ≥0.95 on the golden set.

**Judge:** expert review on every must-pass failure and a 20% random sample; model judge is advisory
only for this workflow.

**Online:** expert correction rate <3%, abstention rate 5–15%, time saved per protocol. **Budget:**
p95 <10 s, cost per extraction under the study budget.

**Drift:** a new protocol template or model change triggers a full re-run; monthly otherwise.
High-risk fields always receive human review.

**Why the stricter bar:** an invented eligibility criterion can enroll the wrong patient; there is no
acceptable aggregate score that trades that away.
