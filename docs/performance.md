# Speed against the references

Every row is **OnePath's time divided by the reference's** (below 1.00 is faster than the reference), warm, in-process, best of
three, on the same inputs and settings, with grid costs checked against the optimal costs. The bar is 1.15 for navmesh parts and 1.00 for grids. Grid, build and tile-cache rows are from one locked run; the path-query rows ("later run") are from a short locked run after the partial-path fix; the crowd rows are from the locked run before, because crowd stepping has not changed since. Rows refreshed after each
run. Millisecond-scale rows (queries, tile cache) warm up for at least two seconds before timing. Method: [benchmarking.md](benchmarking.md).

- **x64:** AMD Ryzen 9 7950X3D (16 cores, 32 threads), Linux, .NET 10.0.13.
- **arm64:** Apple M2 (8 cores), macOS, .NET 10.0.11.
- **References:** Recast and Detour v1.6.0 (with DetourCrowd, DetourTileCache), RVO2 v2.0.2 (C++), RVO2-CS v2.0.1, DotRecast 2026.3.1, Warthog v0.6.2 (warthog-core and warthog-jps). All are used as black boxes through their documented APIs; none of their code is in this repository or package.

| Part | Scenario | Reference | x64 | arm64 | Notes |
|---|---|---|---:|---:|---|
| Grid A\* | 9 Moving AI maps | Warthog | 0.83-0.98 | 0.86-1.00 | optimal costs match on every instance |
| Grid JPS | 9 Moving AI maps | Warthog | 0.49-0.79 | 0.46-0.70 | |
| Grid JPS+ | 9 Moving AI maps | Warthog | 0.64-0.85 | 0.45-0.82 | |
| Grid JPS, improved pruning | 9 Moving AI maps | Warthog | 0.71-0.88 | 0.57-0.88 | |
| Grid JPS+, improved pruning | 9 Moving AI maps | Warthog | 0.80-1.00 | 0.58-0.95 | |
| Path query | city, tiled | Detour | 0.53 | 0.45 | later run |
| Path query | terraces, tiled | Detour | 0.50 | 0.40 | later run |
| Path query | terraces, single tile | Detour | 0.73 | 0.57 | later run |
| Path query | overlapping floors, single tile | Detour | 0.14 | 0.13 | later run |
| Path query | city, single tile | Detour | 0.92 | 0.91 | later run |
| Path query | tile map, tiled | Detour | 1.04 | 0.94 | later run (1.40 / 1.26 before the partial-path fix) |
| 3D build | 8 levels, solo and tiled | Recast | 0.23-0.89 | 0.24-1.06 | same settings; walkable coverage within 0.35% of Recast's on every level |
| 2D build | tile map, solo and tiled, radius 0.5 / 0.75 / 1.0 | Recast | 0.42-0.89 | 0.43-0.95 | see the coverage note below |
| Crowd | 100-5000 agents on a city mesh | DetourCrowd | 0.47-0.72 | 0.48-0.66 | earlier run (crowd code unchanged) |
| Crowd, ORCA only | circles of 250, 1000, 5000 agents, one thread | RVO2 (C++) | 0.71-1.11 | 0.69-1.01 | earlier run |
| Crowd, ORCA only | circles of 250, 1000, 5000 agents, all cores | RVO2-CS | 0.05-0.25 | 0.08-0.35 | earlier run |
| Tile cache | obstacle add and remove, city and terraces, tiled | DetourTileCache | 0.78-0.93 | 0.68-0.91 | |
| Tile cache | obstacle add and remove, city and terraces, tiled | DotRecast | 0.33-0.45 | 0.31-0.43 | |

DotRecast is faster than OnePath on none of the build, query, crowd and tile-cache rows above.

**2D coverage.** The 2D builder is checked against the exact eroded area of the input (walkable coverage within 1%): OnePath's is
within 0.01% of it on every tile-map row. Recast's coverage on the same settings is 31-44% below that area (DotRecast 31-51%),
because its walkable area ends at the agent radius plus one cell (ledge filtering and minimum region size); it is reported
as information, not as a target.

**Memory.** Peak resident memory is higher than the native references': 35-49 MB against 5-24 MB on the grid rows, 61-1060 MB
against 5-85 MB on the build rows (Recast).

**WASM** speed is measured and reported, not gated. Every other row of the full run (including DotRecast on each build,
query and crowd row) is in the bar runner's CSV output (`bench/Bar`).

The maps and scenarios are the Moving AI Lab benchmarks, used under the Open Data Commons Attribution License; see
[THIRD-PARTY-NOTICES.md](../THIRD-PARTY-NOTICES.md) and cite N. Sturtevant, *Benchmarks for Grid-Based Pathfinding*, IEEE TCIAIG
4(2), 2012, for any result computed from them.
