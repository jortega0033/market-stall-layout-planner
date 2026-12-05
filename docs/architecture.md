# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `market_stall_layout_planner/server.py` | MS-01 | Loopback entry point and static resource allowlist. |
| `market_stall_layout_planner/contracts.py` | MS-01 | Define the site grid and stall footprints. |
| `market_stall_layout_planner/routes.py` | MS-02 | Build placements and exact walk routes. |
| `market_stall_layout_planner/search.py` | MS-03 | Find the best reachable layout. |
| `market_stall_layout_planner/reference.py` | MS-04 | Compare with exhaustive market sites. |
| `market_stall_layout_planner/browser.py` | MS-05 | Build site entry and route inspection. |
| `market_stall_layout_planner/verification.py` | MS-06 | Save and export checked layouts. |

The path verifier uses coordinate sets and can check exported paths directly. The search uses masks internally and returns plain coordinates.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
