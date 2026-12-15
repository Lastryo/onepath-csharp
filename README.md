# OnePath

[Website](https://recursiveai.org/onepath/) · [Docs](https://recursiveai.org/onepath/docs/) · [Cookbook](https://recursiveai.org/onepath/cookbook/)

**Pathfinding and navigation for .NET: grids, graphs, navigation meshes and
crowds in one pure C# package, faster than the native C++ references (Recast,
Detour, Warthog) on most benchmarks, with results that are bit-identical on every
platform.** The same inputs give the same path, mesh and crowd step on x64,
arm64 and WebAssembly, and across every 1.x release, so it is safe inside a
lockstep or rollback multiplayer simulation.

[![NuGet](https://img.shields.io/nuget/v/RecursiveAI.OnePath)](https://www.nuget.org/packages/RecursiveAI.OnePath)
[![CI](https://github.com/recursive-ai-oss/onepath-csharp/actions/workflows/ci.yml/badge.svg)](https://github.com/recursive-ai-oss/onepath-csharp/actions/workflows/ci.yml)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4)](#install)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

## Install

```sh
dotnet add package RecursiveAI.OnePath
```

`net10.0` on Windows, Linux and macOS (x64 and arm64), NativeAOT, trimming
and browser WebAssembly. Its one dependency is
[RecursiveAI.OneMath](https://www.nuget.org/packages/RecursiveAI.OneMath),
installed automatically.

## Quick start

```csharp
using RecursiveAI.OneMath;
using RecursiveAI.OnePath;

// A tile map: '.' is open, '#' is a wall.
var grid = Grid.FromText("""
    ........
    .#####..
    .#...#..
    .#.#.#..
    ...#....
    """);
GridPath path = grid.FindPath(new Cell(0, 0), new Cell(4, 3));
Console.WriteLine($"grid: {path.Cells.Length} cells, cost {path.Cost:F3}");   // grid: 12 cells, cost 11.000

// A navigation mesh from level triangles (Y up), here a 40 x 40 floor.
var floor = new[]
{
    new Triangle3D(new Vector3D(0, 0, 0), new Vector3D(0, 0, 40), new Vector3D(40, 0, 0)),
    new Triangle3D(new Vector3D(40, 0, 0), new Vector3D(0, 0, 40), new Vector3D(40, 0, 40)),
};
NavMesh level = NavMesh.Build(floor, NavSettings.Humanoid);
PathResult route = level.FindPath(new Vector3D(3, 0, 3), new Vector3D(36, 0, 36));
Console.WriteLine($"navmesh: {route.Length:F2} units");          // navmesh: 46.67 units

// A crowd walking it, avoiding each other, stepped at a fixed rate.
Crowd crowd = level.CreateCrowd();
Agent walker = crowd.Add(new Vector3D(3, 0, 3), Agent.Humanoid);
walker.SetDestination(new Vector3D(36, 0, 36));
for (int i = 0; i < 20; i++)
{
    crowd.Step(0.05);
}
Console.WriteLine($"walker at {walker.Position}");               // one second in: about (5.05, 0, 4.93)
```

Hex and voxel grids, JPS+, Theta\*, HPA\*, replanning, flow fields, graphs and
2D navmeshes from tile maps are in the [quick start](docs/quickstart.md).

## Speed

Time against the native C++ references, on the same inputs and settings (below
1.00 is faster). x64 is a Ryzen 9 7950X3D, arm64 an Apple M2.

| Task | Reference | x64 | arm64 |
|---|---|---:|---:|
| Grid search, JPS (9 Moving AI maps) | Warthog | 0.49-0.79 | 0.46-0.70 |
| Navmesh path queries (6 scenes) | Detour | 0.14-1.04 | 0.13-0.94 |
| 3D navmesh build (8 levels) | Recast | 0.23-0.89 | 0.24-1.06 |
| Crowd, 100 to 5000 agents | DetourCrowd | 0.47-0.72 | 0.48-0.66 |
| Obstacle add and remove | DetourTileCache | 0.78-0.93 | 0.68-0.91 |
| ORCA avoidance, one thread | RVO2 | 0.71-1.11 | 0.69-1.01 |

It uses more memory than the native libraries (35-49 MB against 5-24 MB on
the grid rows). [Every row, memory, mesh quality and the method →](docs/performance.md)

## Why OnePath

- **Deterministic by construction.** Results never depend on the operating
  system, CPU, SIMD width, thread count, JIT or WebAssembly, and no 1.x
  release changes an existing result. Searches, meshes and crowds save to
  bytes and restore to the same state; nothing reads a clock
  ([determinism](docs/determinism.md)).
- **Everything in one place.** Square, hex and voxel grids (A\*, JPS, JPS+,
  Theta\*, HPA\*, D\* Lite, flow fields); weighted and point graphs with
  landmarks; an exact 2D navmesh builder and a Recast-class 3D builder into
  one tiled format, with run-time obstacles and streaming; crowds with
  navmesh-aware ORCA avoidance.
- **Managed and portable.** Pure C# with no native code, so it runs wherever
  .NET runs, including NativeAOT and the browser. It never touches files or
  the network: glTF levels, saved meshes and snapshots come in as bytes.
- **Easy first, open underneath.** Options objects with presets
  (`NavSettings.Humanoid`, `Agent.Humanoid`) for the common case; every build
  stage, query filter and solver is public for when you need to change it.

It does not draw anything or move your game objects, and it has no steering
beyond ORCA avoidance.

## Where to go

- **Using it:** the [quick start](docs/quickstart.md), then the
  [documentation index](docs/README.md) (grids, graphs, navmesh building and
  queries, crowds, replay, saved state). The API reference is the XML
  documentation your IDE shows.
- **Moving over:** [from Recast, Detour, DotRecast or Unity](docs/migrating.md).
- **Evidence:** [speed and memory against the references](docs/performance.md),
  [the cross-platform hash matrix](docs/hash-matrix.md).
- **Watching it work:** `RecursiveAI.OnePath.Scope` plays crowd replays,
  navmesh build stages and grid searches in the OneScope viewer
  ([its README](src/OnePath.Scope/README.md)).
- **Building from source:** [building](docs/building.md).
- **What changed:** [CHANGELOG.md](CHANGELOG.md).

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE)
at your option. Third-party material (benchmark maps and the reference
implementations used for comparison) is listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Copyright (c) Recursive AI, LLC.
