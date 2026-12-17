# Delivery plan for EdgeConnect SD-WAN

**Branch** `234-edgeconnect-sdwan` · **Created** 16 December 2026 · [Spec](spec.md) · [Decisions](research.md) · [Tasks](tasks.md)

## Phase 0 · Review the investigation design

The review decision is whether to accept scoped, read-only fabric health as the first deliverable and qualify path comparison independently. Review the [worked example](quickstart.md), challenge the [acceptance criteria](acceptance.md) and confirm the [evidence contract](contracts/provider.md). A reviewer can do this offline.

The proposal leaves transport, distribution, tool names, credentials and provider selection open. No code, deployed skill, installer entry, production access or release accompanies this draft.

## Technical approach

Use NetClaw's existing MCP boundary. One selected provider supplies scoped observations to two proposed skills. The [data model](data-model.md) describes their common evidence. A conversation can use the second workflow only if its prerequisites are present.

| Proposed skill | Investigation sequence | Stop condition |
|---|---|---|
| `edgeconnect-fabric-health` | Resolve target. Read visible inventory, alarm summary and bounded detail. Join scoped bond and physical observations. Rank findings and report freshness and gaps. | Ambiguous scope stops all reads. Missing data stops dependent claims. |
| `edgeconnect-path-health` | Resolve source, peer, path membership and direction. Request an explicit UTC interval. Align samples, compare like metrics, report unmatched observations and limits. | Unknown ownership, units, direction or intervals prevent that comparison. |

Keep operator-facing controls in the skills and enforce authorization at the provider boundary. Audit sanitized references and decisions through GAIT. Retain no separate raw telemetry store. A skill may suggest the next observation without starting an active test.

## Phase 1 · Qualify and deliver fabric health

1. **Discovery.** Evaluate a supported provider release using C1–C4. Record how the operator installs it, its declared transport, privilege boundaries, schema and manifest cost. Demonstrate typed failures and tenant isolation against a controlled double.
2. **Decision.** Use the provider directly if it passes. Consider a small MCP adapter only when a measured exposure, size or normalization gap can be fixed and retested. Defer for missing evidence or access controls. Never silently switch to shell, direct REST or a broader credential.
3. **Implementation after review.** Add the fabric skill, offline tests and all applicable registration surfaces in the same feature PR. Run AC-01 through AC-09, check the installed skill routing and compare against a populated, authorized read-only lab. Record supported versions and coverage.
4. **Exit.** Require SC-01, SC-02 and SC-04. Report missing live access as an unverified boundary. Keep any incomplete provider mapping in review.

## Phase 2 · Qualify path comparison

Extend the reviewed provider mapping with C5–C6. Validate resolution, units and gaps against AC-10 through AC-12. Confirm SC-03 and repeat SC-04 for this capability. Run the P0 regression cases before enabling the second skill. Broader R6 coverage, routing investigations and change operations remain outside this plan.

## Constitution and integration checks

Under the [constitution](../../.specify/memory/constitution.md), Phase 0 is a specification review. Implementation requires separate scope agreement. Audit every future observation, use least privilege, and preserve other vendors' workflows. No operation in this design changes a managed system.

Follow the [integration guide](../../docs/ADDING-AN-MCP.md) and the [recent component example](../229-solarwinds-readonly-mcp/plan.md). Recheck the current repository before implementation.

- **External provider.** Document the installation method, permissions and supported distribution. Record the external integration in `scripts/verify-inventory-counts.py` where applicable. Avoid duplicate registration.
- **Bundled component, if justified.** Include the server README, isolated bounded dependencies, relative launcher, `config/openclaw.json`, installer access and environment declarations. Use the project's current supported SDK and launcher contracts.
- **Both paths.** Update the component catalog source and generated outputs, applicable installer steps and effects, skill metadata, HUD, README, SOUL, TOOLS, settings examples and derived inventory counts. Declare the offline suite in `tests/contract-suites.json`. Run repository reconciliation, contract, installation and HUD checks on the affected surfaces. Verify other vendors still route correctly.

## Release and rollback

The [release process](../../docs/RELEASING.md) applies when a spec is completed. This draft leaves version 2.1.11 unchanged. Coordinate a minor release for the first completed capability against the then-current base. Recheck the spec number before any upstream submission. A documentation revert removes this proposal. A future runtime rollback must disable the component, remove its registration and revoke its dedicated credentials without touching unrelated integrations.
