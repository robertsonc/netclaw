# Review the proposal offline

Use [coast.json](examples/coast.json) as an operator exercise. It contains invented data, with timestamps in UTC. No server, credentials or network are required. Read the [counting rules](data-model.md) before checking the answers below.

## Which sites need attention?

At 11:05 UTC on 4 March 2026, Coast shows five appliances across four sites. Four appliances are reachable. Three active alarms affect two sites.

| Priority | Appliance | Evidence and next check |
|---|---|---|
| Critical | Mesa-1 | The Business bond to Harbor is down. Its only listed physical child, Fiber, is down. Check that path and the remote endpoint before assigning a cause. |
| Critical | Grove-2 | The loss-of-contact alarm was raised at 10:37 UTC. The last observation at 10:36 showed the bond and both paths up. Confirm management reachability before evaluating forwarding. |
| Major | Grove-1 | Fiber is down. Cable is up and idle, and the Business bond remains up. Confirm which path is carrying traffic before concluding that flows moved. |

Only branch-originated tunnels toward Harbor are in scope. Four owners supply tunnel rows. Harbor is the peer, so it has no originating rows in this view.

| Kind | Listed | Current up | Current down | Last known | Unknown |
|---|---:|---:|---:|---:|---:|
| Bonded | 4 | 2 | 1 | 1 | 0 |
| Physical | 7 | 3 | 2 | 2 | 0 |

## Was Bay's Fiber path worse than Cable?

The request covers five one-minute intervals starting at 11:00 UTC and ending just before 11:05 UTC, from Bay to Harbor. Fiber has four samples and Cable has five. Pair only 11:00, 11:01, 11:02 and 11:04.

| Path and interval set | Packets | Peak latency | Highest one-minute mean jitter | Lost before FEC | Lost after FEC |
|---|---:|---:|---:|---:|---:|
| Fiber, paired | 4,000 | 96 ms | 9 ms | 25 | 0 |
| Cable, paired | 4,000 | 25 ms | 3 ms | 0 | 0 |
| Cable, all observed | 5,000 | 140 ms | 8 ms | 3 | 1 |

Fiber had the higher latency peak in the paired samples. Cable's worst minute was 11:03, when Fiber had no sample. Reporting only the paired values would hide Cable's one post-FEC loss. Reporting only the full-window peaks would compare different coverage. Neither view identifies the path used by a specific call.

Try the [negative cases](acceptance.md) by changing one observation at a time in a disposable copy. The fixture does not represent a vendor wire format.
