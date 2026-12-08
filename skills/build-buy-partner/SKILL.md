---
name: build-buy-partner
description: Decide build, buy, partner, or extend using differentiation, 3-year TCO, lock-in, time-to-value, and exit cost. Use when a capability gap needs a make-or-buy call.
intent: Replace an ROI-only feature debate with an explicit sourcing decision, including vendor evaluation and an exit plan.
type: interactive
---

# Build vs Buy vs Partner

## Purpose

Guide a make-or-buy decision for a capability the product needs: build, buy, partner, or extend an
existing tool. Produce the decision, the 3-year cost, the lock-in assessment, and the exit plan. Use
it when a feature request is really a sourcing question, and when a vendor demo is about to become a
contract.

## Input

**Works best with:** the capability, the customer job it serves, and the deadline.
**Also useful:** internal skills and capacity, candidate vendors, budget, security constraints, and
the current workaround.

Anything supplied with the invocation itself — text after the skill name, a pasted context dump, or
an appended `ARGUMENTS:` line — counts as answers already given. Use it and skip whatever it covers;
don't re-ask.

**Arriving empty-handed? That works too.** The advisor asks one question about differentiation and
one about the deadline, then offers a provisional path with labeled assumptions.

**Example invocation:** `Build vs buy for SSO: enterprise deals blocked, 6-week deadline, two vendors shortlisted.`

## Key Concepts

**Differentiation decides the default.**
- If the capability is **core to why customers choose you**, build or partner deeply.
- If it is **table stakes**, buy.
- If it is **adjacent and fast-moving**, partner or buy, with an exit.
- If it is **already partially built**, extend before replacing.

**Compare the same three years.** Build: people, infra, maintenance, on-call, opportunity cost.
Buy: license, implementation, integration, training, renewal uplift. Partner: revenue share, joint
roadmap risk, support boundaries. Extend: migration, plugin limits, upgrade treadmill.

**Lock-in is a cost line.** Data export format, API limits, pricing at scale, contract term,
termination fee, escrow, and whether the vendor can raise prices unilaterally. Name the exit cost.

**Time-to-value is a risk line.** A six-week vendor integration that misses the quarter is worse than
a smaller build that ships. Compare the first customer-visible outcome, not the contract signature.

**Security and privacy are gates, not scores.** A vendor that cannot pass the questionnaire is out,
regardless of TCO. Use the same data classes as your NFR sheet.

**The exit plan is part of the decision.** Export, parallel run, contract notice, data deletion,
rollback to the prior tool, and who owns the migration.

## Application

### Facilitation Source of Truth

Use [`workshop-facilitation`](../workshop-facilitation/SKILL.md) as the default interaction protocol for this skill.

**Default entry mode:** Guided (library default; the user's own choice in the session always wins). On the first turn, offer all three modes, then open in the default without waiting for a pick: Guided asks the first question, Context dump invites the paste, Best guess asks for a one-sentence minimum and drafts with every assumption labeled.

1. **Name the capability and the customer job.** Is it differentiated, table stakes, or adjacent?
2. **List the real options.** Build, buy, partner, extend, defer. Include "do nothing" with its cost.
3. **Score the decision.** Differentiation fit, 3-year TCO, time-to-value, lock-in, security,
   support burden, roadmap control, exit cost.
4. **Run vendor diligence** for any buy/partner option: security questionnaire, SLA, pricing at
   scale, references, escrow, data portability.
5. **Choose and record the trade-off.** Name what you are giving up.
6. **Write the exit plan before signing.** Export format, notice period, parallel run, deletion proof.
7. **Set a review trigger.** Usage, price change, acquisition, or a missed SLA reopens the decision.

## Examples

**SaaS — Fieldlight SSO.** Enterprise deals blocked on SSO; six-week deadline. SSO is table stakes,
not differentiation: buy. Two vendors pass security; the cheaper one has a 3-year term and a 30-day
export. Choose the higher-priced vendor with monthly terms and SCIM support; TCO is higher in year 1,
lower in year 3 after the integration cost. Exit: standards-based SAML, user export, 60-day notice.

**Industrial — Northfield analytics.** Plant customers want downtime analytics; the team has no data
science capacity. Analytics is adjacent, not core: partner with a specialist, keep the raw telemetry
and a documented export. Contract includes a 12-month pilot, a data-portability clause, and a
reversal to in-house if volume exceeds the partner's pricing tier.

## Common Pitfalls

- **Feature ROI mistaken for sourcing.** Comparing a build estimate to a license fee, ignoring
  maintenance and on-call. Fix: 3-year TCO.
- **Buying differentiation.** Outsourcing the thing customers choose you for. Fix: differentiation test.
- **Ignoring lock-in.** Cheap now, unexportable later. Fix: exit plan and portability clause.
- **Security as a score.** A failing vendor is not "80% good." Fix: gate.
- **No review trigger.** The decision is never revisited. Fix: usage/price/SLA trigger.
- **Partner roadmap dependency.** Their roadmap becomes your commitment. Fix: contractual boundaries.

## References

- `../feature-investment-advisor/SKILL.md` — feature ROI, not sourcing
- `../nonfunctional-requirements/SKILL.md` — security, privacy, SLO gates
- `../api-contract/SKILL.md` — integration contract
- `../technical-debt-case/SKILL.md` — extend vs. replace
- `../eol-process/SKILL.md` — retiring the replaced capability
