# Research and decisions

**Baseline** · [NetClaw 9e916aa](https://github.com/automateyournetwork/netclaw/tree/9e916aadd200c5c4e582209bcf653d989b164ae5), version 2.1.11. Decisions below are proposed for review.

## Separate EdgeConnect status from the rest of R6

[R6](../../docs/COVERAGE-ROADMAP.md#r6--hpe-aruba-central--clearpass--edgeconnect--greenlake) includes Central, ClearPass, GreenLake, EdgeConnect and UXI. Its candidates include a unified HPE server and a smaller discovery-oriented interface. A single provider might eventually serve several products. The meaningful unit of qualification here is one EdgeConnect fabric and the evidence available to its operator. Keep other R6 decisions open.

The existing [Cisco workflow](../../workspace/skills/sdwan-ops/SKILL.md) relies on vManage concepts. The [Prisma status workflow](../../workspace/skills/prisma-sdwan-status/SKILL.md) uses a different object model. Aruba CX switch status cannot establish EdgeConnect tunnel relationships. Use explicit product routing and two small EdgeConnect workflows.

## Qualify a provider before selecting one

Prefer direct MCP integration when a supported version satisfies the [provider contract](contracts/provider.md). The [roadmap's manifest measurements](../../docs/COVERAGE-ROADMAP.md#rule-3--measure-the-manifest-before-deciding-adopt-vs-build) show why tool count alone is a poor estimate of prompt cost. Measure the actual schemas and initialization instructions together.

A thin adapter can restrict callable operations, bound large results or normalize units. It cannot reconstruct an absent parent-child relationship or a missing observation time. A new REST client would introduce another authentication, versioning and support obligation. Defer that decision unless a tested gap justifies it.

## Test permissions at the operation boundary

HPE documents [separate read-only API keys](https://arubanetworking.hpe.com/techdocs/sdwan/docs/orch/orchestrator/server/api-key/) and [alarm retrieval by appliance](https://developer.arubanetworks.com/edgeconnect/reference/getappliancealarms) using POST. A blanket method filter could suppress useful evidence. For any REST-backed provider, verify exact operation semantics, permitted parameters and effective identity. If the restricted identity cannot retrieve alarm detail, report the limitation and retain the summary. Never request broader privileges automatically.

## Evidence still needed

- Versioned discovery output, sanitized successful and failed calls, transport, distribution and supported Orchestrator and ECOS versions.
- Evidence for tenant isolation, enforced read-only access, result bounds and safe audit handling.
- Real identifier scope, freshness semantics, time units, pagination behavior, loss denominators and supported statistics.

These questions affect adoption. They do not require a decision on a specific vendor implementation to review the operator scenarios. No provider has been tested or selected.
