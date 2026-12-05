# Market Stall Layout Planner

Phase 1 of [the program](https://github.com/jortega0033/market-stall-layout-planner/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Fit stalls without closing the walk paths | Choose legal stall placements with access from the entrance | The tiny site keeps the exit open and scores 15 |
| Explain why a stall cannot go in one spot | Show the occupied or disconnected cell and a checked route for accepted stalls | The verifier catches a false path and a blocked exit |
| Hand over the same site layout | Save and export stall coordinates and walk paths | The plan opens offline with the same score and routes |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite saves immutable source revisions and checked results with a versioned export.

Phase 1 uses a locally entered rectangular site grid up to 16 by 16 cells, with up to 14 stalls. Each stall has rectangular footprints in one or two permitted orientations and a designated service edge. The site uses one declared grid cell size. Aisle checks use the entered layout and constraints.

### Core method

1. Use integer cell coordinates with origin at the top left. The site declares walls, protected tiles, eligible placement pads and entry and exit cells. Generate each permitted footprint and its orthogonally adjacent service tiles. A customer can enter a stall from any reachable service tile on its designated edge.
2. Encode footprints as bitsets over the fixed grid. Choose at most one footprint per stall. Reject cell overlap and any placement on a protected tile. A flood-fill from the entrance checks required exits and service edges through open cells. Allow aisle candidates to become occupied if they are declared placeable and connectivity survives.
3. Order branching by the fewest eligible positions. Prune by the sum of remaining positive stall scores and the current score. Prune a partial occupancy only if exits or already placed service edges have no route since further placements only remove open tiles. Maximize points, then chosen stall count, then lexicographically earliest stable placement IDs.
4. Rebuild footprints and walkability from original site data in a separate reference. Enumerate tiny layout choices without pruning and use a queue-based route checker. Return shortest reproducible paths with stable cell ordering. A search cap reports an unfinished result.

### Data contracts

- A site has indexed cells, a scale, walls, placement pads, protected cells, entrance and required exits. A stall has a stable key, eligible footprints, service side and nonnegative priority points.
- A checked result carries placements, paths by stall, score, input hash and completion status. A rejected candidate can report footprint overlap, a blocked exit or an unreachable service edge in the selected partial or complete layout.
- Use only orthogonal neighbors. An entrance and required exits must stay empty. A blocked route claim includes which required target loses access.

### Local workflow and failure boundaries

Open the courtyard example, see which stall blocks the exit and export the checked grid. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. MS-Tiny uses a 6 by 3 grid. Row y=1 is an open corridor from entrance (0,1) to exit (5,1). All other cells are walls except (1,0) and (3,0), where A scores eight and B scores seven. Their service tiles are below. C scores six and can only occupy (2,1), which disconnects the exit. Choose A and B for 15.
2. In the tiny site, make (2,1) a protected tile and the C candidate fails placement before search. An independent verifier must also reject a witness that jumps diagonally across a blocked tile.
3. MS-Large uses a 16 by 5 grid with a corridor on y=2, entrance (0,2), exit (15,2) and walls elsewhere except eight one-cell pads on y=1 at x=2 through x=9. Six pairs share the first six pads and score seven and five respectively. The two remaining stalls only fit their own pads and score eight and nine. Give each high-score member one additional candidate on a different internal corridor cell. The upper bound from noncolliding pad choices is 59 points when corridor candidates are excluded for blocking the exit. The witness occupies all eight pads and leaves every route open.

Match exact scores, stable placement ties and path validity on 250 exhaustive small sites. The worked plan chooses two stalls for 15 points.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/market-stall-layout-planner/issues/1) lists the finish line. Estimated effort is 83 engineer hours.

1. Match exact scores, stable placement ties and path validity on 250 exhaustive small sites. The worked plan chooses two stalls for 15 points.
2. Finish the pinned 14-stall site at 59 points with eight stalls within 60 seconds on recorded hardware. Reject a path that crosses a wall, jumps diagonally or uses an occupied cell.
3. Save the worked layout in offline Chrome and export the same stall and route coordinates after restart.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 MS-01 Define the site grid and stall footprints | The current scaffold | 13 |
| 2 | #3 MS-02 Build placements and exact walk routes | #2 MS-01 | 14 |
| 3 | #4 MS-03 Find the best reachable layout | #3 MS-02 | 16 |
| 4 | #5 MS-04 Compare with exhaustive market sites | #2 MS-01 | 14 |
| 5 | #6 MS-05 Build site entry and route inspection | #4 MS-03, #5 MS-04 | 13 |
| 6 | #7 MS-06 Save and export checked layouts | #5 MS-04, #6 MS-05 | 13 |

MS-02 and MS-04 can start independently after MS-01. MS-03 uses availability and path checks from MS-02. MS-04 compares its output before the browser work.
