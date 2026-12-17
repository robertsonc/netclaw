# MCP evidence contract

The table defines required observations. It imposes no tool names, transport or vendor response shape. Record the provider version, actual operation and fields, permissions, evidence and any gap for each row during qualification. All rows are currently unverified.

| ID | Inputs | Evidence expected | If unavailable |
|---|---|---|---|
| C1 · P0 | Operator's authorized target | Product, identity boundary, tenant, fabric and accessible scope | Stop before data reads on ambiguity or denial. |
| C2 · P0 | Selected fabric or site | Stable IDs, names, site, role, reachability, source time or explicit unknown | Report incomplete inventory. Do not infer fabric totals. |
| C3 · P0 | Scoped appliance IDs, active view | Severity totals and bounded detail with ID, owner, time, impact and completeness | Keep known totals. Report denied or truncated detail. |
| C4 · P0 | Source IDs and optional peer | Bond and physical identities, direction, state, peer, WAN labels and explicit child relationships | Report individual observations with unresolved relationships. |
| C5 · P1 | Scoped path, metric, direction and UTC window | Interval bounds, units, statistic, volume, latency, jitter and pre/post-FEC counts | Suppress unsupported comparisons. |
| C6 · P1 | Same selection and sampling interval | Timestamped samples, missing intervals, sample count and actual coverage | Restrict conclusions to the supplied resolution. |

## Qualification procedure

1. Capture sanitized `initialize`, `tools/list` and representative `tools/call` exchanges with version and transport. Measure the full advertised schemas plus initialization instructions against the 5,000-token budget. Record tokenizer and count. A hidden tool that remains callable is still exposed.
2. Verify the permitted operations and input schema against a controlled double. Require effective read-only credentials, verified TLS for network transport, fixed authorized targets, no raw command or arbitrary URL capability, and no write-capable escape path. Never test a mutation against a live fabric.
3. Document timeout, page, row and concurrency limits. For the offline boundary case, default to two pages of two records and one in-flight request. AC-09 raises the page budget for the repeated-cursor variant. Stop at a repeated cursor or the first exhausted limit. Preserve partial results. Do not retry denied requests with wider scope.
4. Treat provider strings as untrusted data. Keep credentials, session material and raw responses out of prompts, output, errors and GAIT. Audit sanitized scope references, time, operation, coverage, outcome and decisions including denials.
5. Qualify P0 only after C1–C4 pass against a populated read-only lab and the applicable [cases](../acceptance.md) pass offline. P1 additionally needs C5–C6. A missing deployment, unavailable data or failed case remains a documented gap.
