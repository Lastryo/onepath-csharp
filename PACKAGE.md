# RecursiveAI.OnePath

**Pathfinding and navigation for .NET: grids, graphs, navigation meshes and crowds in one pure C# package, faster than the native C++ references (Recast, Detour, Warthog) on most benchmarks, with results that are bit-identical on every platform.** The same inputs give the same path, mesh and crowd step on x64, arm64 and WebAssembly, and across every 1.x release, so it is safe inside a lockstep or rollback multiplayer simulation.

```sh
dotnet add package RecursiveAI.OnePath
```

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

The quick start, the speed table, the documentation and the source: <https://github.com/recursive-ai-oss/onepath-csharp>. Release notes: <https://github.com/recursive-ai-oss/onepath-csharp/blob/main/CHANGELOG.md>.

Licensed under either of MIT or Apache-2.0 at your option. © Recursive AI, LLC.
