# EdgeConnect SD-WAN investigations

**Spec 234 · Phase 0 proposal · 16 December 2026**

Branch `234-edgeconnect-sdwan` · [Roadmap R6](../../docs/COVERAGE-ROADMAP.md#r6--hpe-aruba-central--clearpass--edgeconnect--greenlake) · [Acceptance cases](acceptance.md) · [Plan](plan.md)

A branch can lose one WAN path and keep its overlay up. A different branch can lose contact with Orchestrator while the controller continues to show old tunnel records. A morning report should tell the operator which findings need investigation and what the available evidence can establish.

Phase 0 proposes the EdgeConnect status portion of R6. This review covers the workflows, evidence requirements, synthetic examples and qualification plan. It adds no runtime support. Other HPE products retain their existing roadmap status.

## User scenarios and testing

### US1 · Triage one fabric (P0)

As a NOC engineer, I want to know which sites need attention before I start troubleshooting individual alarms.

1. Given one authorized fabric, when I ask for EdgeConnect health, identify the visible appliances, rank critical and service-affecting alarms, and group related observations by site, appliance and peer.
2. Given an unreachable appliance, separate the loss of controller contact from last-known tunnel states. Explain what cannot be confirmed about forwarding.
3. Given incomplete visibility, name the affected scope and preserve observations from successful reads. Never describe the whole fabric as healthy on partial evidence.

**Independent review** · [AC-01 through AC-04](acceptance.md#fabric-health-p0) cover routing, counts, missing details and management reachability. [AC-08 and AC-09](acceptance.md#boundaries-p0) apply to every workflow.

### US2 · Explain a tunnel failure (P0)

As the WAN engineer, I need to distinguish a failed underlay with a surviving sibling from a down bond with no remaining path to that peer.

1. Given a selected source and peer, show the bond and its explicitly associated physical paths with status and WAN labels.
2. When membership is unavailable, show the observations separately and state what additional evidence would connect them. A label or similar name alone cannot prove membership.
3. If the request names a site with several appliances, include all matches in the site report. Ask which appliance before a single-device investigation.

**Independent review** · [AC-05 through AC-07](acceptance.md#tunnel-health-p0) exercise both failure patterns, duplicate identifiers and missing relationships.

### US3 · Compare path quality (P1)

As an incident responder, I want to compare the paths to one peer during a specified interval and find out how much loss remained after forward error correction (FEC).

1. Given comparable observations, report the requested and actual windows, sample gaps, latency, jitter, traffic and loss before and after FEC.
2. If traffic or samples are missing, distinguish measured zero from unavailable data. State whether the evidence can establish application impact or an overlay brownout.

**Independent review** · [AC-10 through AC-12](acceptance.md#path-quality-p1) qualify this optional capability separately.

## Functional requirements

| ID | Required behavior | Acceptance |
|---|---|---|
| FR-01 | Resolve product, tenant and fabric within authorized scope before any provider read. Preserve Cisco SD-WAN, Prisma SD-WAN and Aruba CX routing. | AC-01, AC-08 |
| FR-02 | Preserve site, appliance and peer identities, including multiple appliances per site. Report visible scope and collection time. | AC-02, AC-07 |
| FR-03 | Report severity totals independently of returned detail rows. Group related alarms without claiming a common cause. | AC-02, AC-03 |
| FR-04 | Distinguish current, last-known and unknown observations. Stop dependent live investigation on an unreachable appliance. | AC-04, AC-06 |
| FR-05 | Count bonded and physical paths separately by owner. Require direct evidence for membership and report missing joins. | AC-05, AC-06, AC-07 |
| FR-06 | Distinguish empty, denied, failed, unsupported and truncated reads. Bound work and identify missing coverage. | AC-03, AC-09, AC-12 |
| FR-07 | Allow scoped observations only. Protect credentials, isolate tenants, and retain a sanitized audit trail of requests, decisions and failures. | AC-08, AC-09 |
| FR-08 | Compare aligned measurements with explicit units, direction, sample counts, traffic and pre/post-FEC loss. | AC-10, AC-11 |
| FR-09 | Separate observations from hypotheses. Require direct evidence for steering, brownout or application impact. | AC-05, AC-10, AC-11, AC-12 |

## Success criteria

- **SC-01** · The morning report reproduces all alarm and tunnel subtotals in the [worked example](quickstart.md) and correctly distinguishes the three affected appliances.
- **SC-02** · All nine P0 cases pass before fabric health is advertised. Ambiguous targets, denied operations and cross-tenant requests cause zero unauthorized provider calls.
- **SC-03** · All three additional P1 cases pass before path comparison is advertised. An unsupported measurement never appears as a zero.
- **SC-04** · Every qualification run identifies its scope, versions, gaps and result. A fresh installation and an authorized comparison against a populated fabric are required for a live support claim.

## Assumptions and exclusions

An operator can identify the intended fabric and has permission to observe it. Visibility may cover only a subset. [Evidence definitions](data-model.md) describe the required relationships. Provider availability and field coverage remain open qualification questions.

Exclude alarm acknowledgement and clearance, arbitrary commands, active probes, traffic generation, configuration changes, upgrades and appliance removal. Routing, application and change-history investigations can be specified separately. No part of this proposal grants device access.
