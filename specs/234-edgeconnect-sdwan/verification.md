# Phase 0 verification

**Review scope** · Spec 234 on base `9e916aa`. Results apply to the proposal and synthetic example only. See [acceptance criteria](acceptance.md) for tests required of a working integration.

## Author checks

| Check | Result | Boundary |
|---|---|---|
| `python3 scripts/verify-spec-artifacts.py --specs-dir specs` | PASS | Isolated review directory with the new spec only, using the base revision's checker. Full tree checks belong to PR CI. |
| `git diff --cached --check` | PASS | Staged proposal files only. |
| `python3 -m json.tool specs/234-edgeconnect-sdwan/examples/coast.json` | PASS | JSON syntax. |
| Fixture arithmetic and identity review | PASS | Recomputed alarm totals, owner-scoped joins, stale buckets, common minutes and measurements from the synthetic input. |
| Traceability and link review | PASS | Nine requirements map to twelve cases. All three stories have tasks. Relative paths and in-document anchors resolve. |

## Reproduce the example

From the repository root, review [the expected answer](quickstart.md) and run the following standard-library check. It exercises example arithmetic only.

```python
import json
from collections import Counter
from pathlib import Path

data = json.loads(Path("specs/234-edgeconnect-sdwan/examples/coast.json").read_text())
owners = {row["id"]: row for row in data["appliances"]}
assert len(owners) == 5 and sum(a["reachable"] for a in owners.values()) == 4
assert len({a["site"] for a in owners.values()}) == 4
assert Counter(a["severity"] for a in data["active_alarms"]) == Counter(data["active_alarm_summary"])

def state(row):
    if not owners[row["owner"]]["reachable"]:
        return "stale"
    return {"Up": "up", "Up - Idle": "up", "Down": "down"}.get(row.get("status"), "unknown")

assert Counter(map(state, data["bonds"])) == {"up": 2, "down": 1, "stale": 1}
assert Counter(map(state, data["physical"])) == {"up": 3, "down": 2, "stale": 2}
keys = [(p["owner"], p["peer"], p["id"]) for p in data["physical"]]
for bond in data["bonds"]:
    for child in bond["children"]:
        assert keys.count((bond["owner"], bond["peer"], child)) == 1

fiber, cable = (data["quality"][key] for key in ("p1", "p2"))
paired = {r[0] for r in fiber} & {r[0] for r in cable}
assert paired == {"11:00", "11:01", "11:02", "11:04"}

def summary(rows):
    return (sum(r[3] for r in rows), max(r[1] for r in rows), max(r[2] for r in rows),
            sum(r[4] for r in rows), sum(r[5] for r in rows))

assert summary(fiber) == (4000, 96, 9, 25, 0)
assert summary([r for r in cable if r[0] in paired]) == (4000, 25, 3, 0, 0)
assert summary(cable) == (5000, 140, 8, 3, 1)
```

## Remaining evidence

Scope agreement is pending. No MCP discovery, callable tools, provider configuration, runtime skills, GAIT session, live traffic, lab access, installer or HUD change was involved. AC-01 through AC-12 remain unexecuted against an integration. The PR checks report repository-wide CI separately.

At qualification, record provider, Orchestrator and ECOS versions, authorized scope, timestamps, observed versus expected values, discrepancies and sanitized audit references. Separate offline evidence from live results and report unmet dependencies explicitly.
