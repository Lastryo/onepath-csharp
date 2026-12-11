# Building, layout and releasing

Requires the .NET 10 SDK (`global.json` pins 10.0.100 and rolls forward to later 10.0 feature bands).

```sh
ci/build.sh            # Release and Checked builds of the core projects
ci/test.sh             # unit tests, Release and Checked
ci/aot-smoke.sh        # NativeAOT + trimmed publish of the smoke app, then runs it
ci/wasm-smoke.sh       # browser-wasm build, run headless under Node (installs the wasm-tools workload if missing)
```

Each script takes configurations as arguments (`ci/test.sh Debug`). `dotnet build OnePath.slnx -c Release`
builds everything, including the WASM smoke app, which needs the `wasm-tools` workload.

- **Configurations:** `Debug`, `Release`, and `Checked` (optimized, defines `CHECKED`; the internal
  unchecked-access helpers become bounds-checked, and tests and fuzzing run in it).
- **Output location:** `bin/` and `obj/` never appear in the tree. They go to `$ONEPATH_ARTIFACTS`
  if set, else `<temp>/onepath-artifacts/<checkout folder name>`.
- **Package ID:** `$(PackagePrefix).OnePath`, with `PackagePrefix` defined once in `Directory.Build.props`.
- **Warnings are errors**, analyzers run at `latest-recommended`, and `BannedSymbols.txt` forbids in
  `src/` the calls that could make results machine-dependent (platform maths functions, fused
  multiply-add, `Vector<T>`, clocks, `Random`, processor count).
- **Math package:** `src/OnePath` depends on `RecursiveAI.OneMath` (version in `Directory.Packages.props`),
  its only runtime dependency, restored from nuget.org. To use another build, set `ONEMATH_FEED` to a folder containing the
  `.nupkg` and restore picks it up; the `ci/` scripts default it to `~/onepath/feed` when that exists.
  On a machine that cannot see the folder, `tools/install-feed.sh <folder-with-nupkg>` copies the package
  into `~/onepath/feed`. (For a remote job runner that only syncs the git tree, ship the package with the
  runner's per-file include option and run that script on the remote machine.)
- `ONEPATH_DOTNET_ROOT`: scripts put this user-local SDK folder first on `PATH`.

## Layout

| Path | What |
|---|---|
| `src/OnePath/` | the package (`RecursiveAI.OnePath`, target `net10.0`) |
| `tests/OnePath.Tests/` | unit tests (xUnit v3) |
| `tests/AotSmoke/` | NativeAOT + full-trim smoke app |
| `tests/WasmSmoke/` | browser-wasm smoke app, run headless under Node |
| `bench/Bar/` | the bar runner: time, memory and quality rows as CSV |
| `bench/Micro/` | BenchmarkDotNet micro-benchmarks |
| `fuzz/OnePath.Fuzz/` | SharpFuzz / libFuzzer targets |
| `tools/HashMatrix/` | hash-matrix runner and `tools/hash-matrix.sh` (see `docs/hash-matrix.md`) |
| `ci/` | the build, test and smoke scripts CI runs; run them locally the same way |

## Releasing

Releases are tag-driven (`.github/workflows/release.yml`); the checks it runs are in `tools/release-checks.sh` and can be run by hand (`tag-form`, `changelog`, `version`, `notes`).

- `v<version>` (for example `v1.1.0`) publishes `RecursiveAI.OnePath` at the version in `Directory.Build.props`; the notes come from `CHANGELOG.md`.
- `scope-v<version>` (for example `scope-v1.0.0` or `scope-v0.1.0-preview.3`) publishes `RecursiveAI.OnePath.Scope` alone, at the `Version` in `src/OnePath.Scope/OnePath.Scope.csproj`; the notes come from `src/OnePath.Scope/CHANGELOG.md`. It never packs the library, and a `v` tag never packs the module. The module restores only from nuget.org, so the OneScope SDK it references and the `RecursiveAI.OnePath` version its package names as a floor must be published before the tag.

Either tag must be on main with a green CI run, have a `## [<version>]` section in its changelog, and equal the version its project builds as. The module's tests run in the release job, not in CI.
