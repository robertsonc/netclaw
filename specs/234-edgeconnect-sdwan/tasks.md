# Work breakdown

Paths in Phase 0 are relative to this spec. Later paths are repository-relative. Checked items describe proposal work only. Keep qualifications open until evidence exists.

## Phase 0 · Proposal

- [x] T001 Record R6 boundaries, alternatives and assumptions in `research.md` and `spec.md`.
- [x] T002 Define scoped evidence, unknown values and gating in `data-model.md` and `contracts/provider.md`.
- [x] T003 Produce `examples/coast.json`, `quickstart.md` and `acceptance.md` for US1–US3.
- [x] T004 Cross-check requirements and cases in `checklists/requirements.md` and record offline checks in `verification.md`.
- [ ] T005 Record the review decision on minimum scope, independent P1 qualification and release boundaries in `spec.md`.

## Phase 1 · Shared prerequisites

- [ ] T006 After T005, map a versioned candidate to C1–C4 and record actual tool names, permissions, limits, cost and adoption decision in `specs/234-edgeconnect-sdwan/contracts/provider.md`.
- [ ] T007 Add an isolated offline suite in `tests/edgeconnect/` and declare it in `tests/contract-suites.json`. Capture provider calls without network access. Cover AC-01, AC-08 and AC-09 first.
- [ ] T008 Prove the selected integration's scope, redaction, read-only and audit boundaries in `tests/edgeconnect/`. Stop if enforcement fails.

## US1 · Fabric triage (P0)

- [ ] T009 [P] [US1] Exercise AC-02 through AC-04 in `tests/edgeconnect/test_fabric.py`, including inconsistent summary and detail responses.
- [ ] T010 [US1] Add the scoped morning workflow, vendor routing, partial reports and failure behavior in `workspace/skills/edgeconnect-fabric-health/SKILL.md` after T009.

## US2 · Tunnel relationships (P0)

- [ ] T011 [P] [US2] Exercise AC-05 through AC-07 in `tests/edgeconnect/test_tunnels.py`. T009 and T011 can run independently after T008.
- [ ] T012 [US2] Extend `workspace/skills/edgeconnect-fabric-health/SKILL.md` with supported joins, explicit stale buckets and peer drill-down after T010 and T011.

## P0 delivery gate

- [ ] T013 Complete the selected registration path and shared surfaces from [the plan](plan.md), starting with `config/components/catalog.json` and `scripts/lib/install-steps.sh`. Verify fresh installation, routing, counts, HUD and CI.
- [ ] T014 Compare scope, alarm counts, reachability and tunnel membership against the same lab interval. Record versions, discrepancies, AC-01–AC-09 and SC-01/02/04 in `specs/234-edgeconnect-sdwan/verification.md`. Coordinate release metadata per `docs/RELEASING.md`.

## Phase 2 · US3 path comparison (P1)

- [ ] T015 [US3] After P0 qualification, map C5–C6 in `specs/234-edgeconnect-sdwan/contracts/provider.md` and implement AC-10 through AC-12 in `tests/edgeconnect/test_paths.py`.
- [ ] T016 [US3] If qualified, add `workspace/skills/edgeconnect-path-health/SKILL.md`, update the same integration surfaces, rerun P0 and record SC-03/04 evidence in `specs/234-edgeconnect-sdwan/verification.md`. Keep this skill unavailable if the provider cannot supply comparable measurements.
