# v0.1 Windows baseline

This document describes how to collect a reproducible baseline. A completed build
or compatibility test applies only to the exact commit, configuration, toolchain,
game data, and machine recorded with that result.

## Build

The Visual Studio solution is `src/engine.sln`. The checked-in project settings
select the MSVC v143 toolset by default and Windows SDK 10.0. Install the C++
desktop workload, MSVC v143, a Windows 10/11 SDK, Git, and NuGet. The solution
contains `Mixed|x64` and `Release|x64` configurations. The CI workflow restores
NuGet packages and initializes submodules recursively before building.

From a Visual Studio Developer PowerShell, at the repository root:

```powershell
git submodule update --init --recursive
git submodule status --recursive
nuget restore src\engine.sln
msbuild src\engine.sln /m /p:Configuration=Mixed /p:Platform=x64
msbuild src\engine.sln /m /p:Configuration=Release /p:Platform=x64
```

Record `git rev-parse HEAD`, submodule status, Visual Studio and MSBuild versions,
the actual MSVC tools and Windows SDK versions, commands, warnings and results.
Build executables and DLLs normally go to `bin/x64/<configuration>`; libraries
and intermediate files go under `build/`. The project files use `$(SolutionDir)`:
build through the solution rather than invoking a project without setting it.
Do not delete existing build outputs to obtain a baseline.

### Observed local build

- Source commit: `ae5a850e0` (merge of PR #1); 2026-12-28.
- Visual Studio Community 18, MSBuild 18.13.2; evaluated toolset v143,
  MSVC tools 14.44.35207, Windows SDK 10.0 (10.0.26100.0 installed).
- Recursive submodule status matched the recorded revisions.
- Mixed x64 solution build succeeded with warnings, including `LNK4098` and
  missing third-party PDBs (`LNK4099`). This was an incremental build using
  existing local dependencies; a clean machine and NuGet restore were not tested.
- The first Release x64 attempt with unrestricted `/m` failed with compiler
  virtual-memory errors (`C3859`, `C1076`, `C1060`). Limit both project and
  compiler parallelism if this occurs; do not treat partial output as a build.
- A subsequent incremental Release x64 build succeeded with warnings using
  `/m:1` and `_CL_=/MP2`; the environment variable applied to that process only.
- Runtime compatibility and performance remain unverified by this build.

## Launch and compatibility checks

Use legally obtained, compatible game data and an isolated test installation.
Do not overwrite an existing installation without permission. Follow the upstream
[Windows setup guide](https://github.com/OpenXRay/xray-16/wiki/%5BEN%5D-How-to-build-and-setup-on-Windows)
and verify `fsgame.ltx`, paths, engine resources and any necessary runtime DLLs
for the chosen game. The repository's `res/fsgame.ltx` is a starting point, not
proof that a particular installation is configured correctly. `-cop` and `-cs`
select game modes in the source; the README identifies the supported game versions
and notes limitations for other games. Record the exact launch command and game
version rather than assuming mode selection proves compatibility.

For each available renderer, record whether it is supported and selected, then
check startup, main menu, inventory, scene loading and rendering, saving and
loading, window resize, and clean shutdown. Record failures, logs and reproduction
steps. Renderer availability and successful operation must be verified at runtime.

### Owner-reported smoke test (2026-12-28)

- Game: Call of Pripyat; owner reports the latest version, exact version not recorded.
- Startup, main menu, loading a save, opening and closing inventory, creating and
  reloading a save, and normal shutdown: reported working by the owner.
- Exact engine build, renderer and test configuration were not recorded for this
  run. An earlier crash stack identified R4, but does not establish this run's renderer.
- Window resizing, other renderers and performance measurements remain unverified.

## Performance measurements

The engine has an FPS counter: enter `rs_fps on` in its console to show it and
`rs_fps off` to hide it. `rs_fps_graph on` enables the FPS graph; use `off` to
disable it. The on-screen counter is useful for a quick check, but does not by
itself provide a raw frame-time capture or a reliable 1% low measurement.

Use the same Release x64 commit/build, hardware, driver, game version, save,
scene, camera route, resolution, display mode, graphics settings, renderer and
background workload for comparisons. Record warm-up and capture durations and
repeat each run at least three times. Retain raw frame-time captures, not just
averages; report CPU and GPU frame times, average FPS, 1% low FPS, RAM and VRAM
usage, and loading time, including the tool and method used for each measurement.
If a metric is unavailable, mark it as not measured. Record changes in weather,
simulation or other conditions that affect repeatability.

Suggested record for each run:

| Field | Value |
| --- | --- |
| Commit, build configuration, toolchain | Not recorded |
| CPU, GPU, RAM, OS, GPU driver | Not recorded |
| Game/version, mods, save and scene | Not recorded |
| Renderer, resolution, display and graphics settings | Not recorded |
| Route, warm-up, capture duration, tool | Not recorded |
| FPS, 1% low, CPU/GPU frame time | Not measured |
| RAM, VRAM and loading time | Not measured |
| Raw capture location, notes | Not recorded |

## CI and packaging observations

`.github/workflows/cibuild.yml` defines Windows Debug, Mixed, Release and Release
Master Gold builds for x64 and x86, plus non-Windows CMake jobs. Its Windows job
also runs `misc/windows/xr_pack_build.cmd`. The `dev` workflow includes steps to
update the `latest-nightly` tag and upload a release; inspect actual workflow
permissions, results and artifacts before relying on or changing that behavior.
The packaging script copies files into `res/bin`, removes MFC DLLs there, and
creates archives; do not run it against existing output without reviewing its
effects. Repository configuration alone does not establish that CI, packaging,
artifact contents, redistribution rights or release publication are valid.
