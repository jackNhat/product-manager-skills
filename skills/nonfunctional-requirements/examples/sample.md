# Worked example — Fieldlight dispatch (SaaS)

**Level:** Standard. Core journey: a dispatcher assigns a job and the technician receives it.

| Attribute | Target | Condition | Verification | Owner | Failure mode |
|---|---|---|---|---|---|
| Performance | Assign action p95 < 400 ms | 2× current peak, 500 concurrent dispatchers | k6 load test in staging | Platform lead | Dispatchers double-assign during the morning rush |
| Reliability | 99.9% successful assign requests / 30 days | Production, all workspaces | SLO dashboard + burn alert at 2% budget/hour | SRE | Silent failures strand jobs |
| Security | Workspace-scoped RBAC; no cross-tenant reads | Any authenticated request | RBAC integration tests + pen test | Security | One tenant sees another's customer list |
| Privacy | Customer name, address, phone retained 24 months; deletion within 30 days | All workspaces | DSR test + retention job audit | Privacy owner | Contract breach |
| Accessibility | WCAG 2.2 AA on dispatch board | Web, latest two Chrome/Safari/Edge | axe + keyboard + screen-reader pass | Design | Dispatchers with low vision cannot assign |
| Platform envelope | Chrome/Safari/Edge last 2 versions; iOS 16+ | Web + technician app | Device lab | Mobile lead | Technician app crashes on older devices |
| Permissions | Dispatcher, manager, finance roles; denied state explains the required role | All editions | Role matrix test | Product | Users stuck without a path to access |
| Offline | Read-only cache for the job list; no offline writes | Connection drops | Airplane-mode test | Mobile lead | Duplicate assignment after reconnect |

**Why this is enough:** every row has a condition and a verification. The team can argue about a
target; it cannot argue that "fast and secure" was met.

**What was cut:** a full threat model and per-locale testing. Level 2 is a US-only launch; those
move to Level 3 when the EU rollout starts.
