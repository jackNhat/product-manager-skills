# Worked example — Northfield downtime analytics (industrial)

**Capability:** plant downtime analytics. **Differentiation:** adjacent, not core. **Constraint:** no
in-house data-science capacity.

| Option | 3-year cost | Time to value | Lock-in | Decision |
|---|---|---|---|---|
| Build | 2 hires + 9 months | 12 months | low | Too slow |
| Buy analytics suite | $180K/yr, per-site pricing | 4 months | data export only at exit | Rejected |
| Partner specialist | 20% rev share + integration | 3 months | raw telemetry stays ours | **Chosen** |
| Extend | current dashboards cannot model downtime | 6 months | upgrade treadmill | Rejected |

**Why partner:** fastest path to customer value; raw telemetry stays in Northfield's lake; the
partner's model is not the product. Contract includes a 12-month pilot, data portability, and a
reversal to in-house if volume exceeds the partner's pricing tier.

**Exit plan:** raw telemetry export (Parquet), 90-day parallel run, 6-month notice, deletion proof.

**Review trigger:** >500 sites, partner acquisition, or a price increase above the contracted band.

**What we give up:** control of the analytics roadmap; accepted because the differentiation is the
controller and the data, not the dashboard.
