# Observation model

These definitions describe the evidence an operator needs. The [Coast example](examples/coast.json) uses short local identifiers. Actual provider field names and units must be established during qualification.

| Entity | Identity and relationships | Interpretation |
|---|---|---|
| Scope | Authorized principal, provider instance, tenant and fabric | Resolve before collection. Apply the whole scope to cached observations, page cursors and audit records. |
| Appliance | Scope + stable appliance ID such as `nePk` | Site, role, display name, reachability and last contact. Several appliances can share a site. |
| Alarm | Scope + owner + alarm ID | Severity, event time, active state and optional service impact. Preserve unknown impact. The example uses a separate severity summary at the same instant and scope as the detail rows. Details and summary may have different collection times. |
| Tunnel | Scope + owner + kind + local ID | Direction is from owner to peer. A bond identifies its overlay and physical children on that owner. A physical path can serve several bonds. Count each path once per owner and kind. |
| Measurement | Tunnel + direction + metric + interval | Explicit units, statistic, sample interval, observation times and volume. Time windows are half-open in UTC. Sum counts only across disjoint intervals with consistent definitions. |
| Collection | Scope + query + collection time | Track successful, empty, denied, unsupported, failed or partial results by source. Record counts, limits and completeness when known. A successful empty result applies only to the queried scope. |

## Counting and freshness

1. Keep controller reachability separate from tunnel state. Rows from an unreachable owner are last known even if a fresh controller query returns them. The example uses the owner's last contact as their cutoff.
2. For a reachable owner, count an observed up state including idle as up, an explicit down state as down, and absent or unrecognized status as unknown. Keep stale observations in a separate bucket. Do not claim a live probe.
3. Resolve children on the same owner, scope and peer. Preserve unresolved references. Deduplicate pages by stable identity. Flag conflicting or incomplete observations. Keep pass-through paths separate unless reliable per-owner evidence is available.
4. Treat timestamps of measurement and retrieval separately. Preserve precision and unknown values. Compare like intervals and directions only. A gap belongs in the report even if the first and last samples span the requested period.
