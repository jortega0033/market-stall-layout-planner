# Market Stall Layout Planner

Grid layout planning for small market operators. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8880/ in Chrome.

    python -m market_stall_layout_planner serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build a checked market layout planner, then extend it to irregular stall shapes, connected sites, recurring layouts and printable handover plans.

**Score.** Count wrong stall scores, unverified paths and incorrect conflict cells against independent reference layouts. Target zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Find the best stall layout with connected customer routes. Match exact scores, stable placement ties and path validity on 250 exhaustive small sites. The worked plan chooses two stalls for 15 points. | 83 | [#1](https://github.com/jortega0033/market-stall-layout-planner/issues/1) |
| 2 | Irregular stall footprints. Sixty hand-checked shapes retain their service edges under rotation. | 89 | [#9](https://github.com/jortega0033/market-stall-layout-planner/issues/9) |
| 3 | Multiple connected areas. Eighty small site graphs match the exact reachability reference. | 91 | [#10](https://github.com/jortega0033/market-stall-layout-planner/issues/10) |
| 4 | Recurring site changes. Seventy revisions keep locked stall choices and explain all moves. | 86 | [#11](https://github.com/jortega0033/market-stall-layout-planner/issues/11) |
| 5 | Larger bounded searches. Fifty accepted incumbent reports agree with the independent verifier. | 92 | [#12](https://github.com/jortega0033/market-stall-layout-planner/issues/12) |
| 6 | Portable market handovers. Thirty original layout bundles replay checked stalls and routes locally. | 87 | [#13](https://github.com/jortega0033/market-stall-layout-planner/issues/13) |

Phase 1 is estimated at 83 engineer hours. The full program is estimated at 528 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/market-stall-layout-planner/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
