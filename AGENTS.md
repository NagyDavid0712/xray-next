# AGENTS.md — X-Ray Next

## Project mission

X-Ray Next is a modernization fork of OpenXRay/xray-16. Improve engine performance, graphics, maintainability and portability while preserving compatibility with game data and mods supported by upstream. This is an engine, not a redistribution of the original games.

- Repository: NagyDavid0712/xray-next; upstream: OpenXRay/xray-16.
- Development branch: dev. Read ROADMAP.md for the planned milestones.
- Starting point: roadmap commit 12ddd3b84. The owner reported a successful local build; game launches and performance baselines still need verification.
- Communicate with the owner in Hungarian. Use English for source identifiers, comments, commits and public technical documentation.

## Working rules

1. Inspect the present checkout, git status, relevant source and any more specific AGENTS.md before changing code. Verify paths and APIs.
2. Preserve user changes and upstream compatibility. Keep changes focused, reviewable and consistent with existing conventions. Avoid unrelated refactoring or dependency updates.
3. Never reset, clean, force-push, change remotes, delete build outputs or publish releases without explicit authorization. Do not push commits unless requested.
4. Keep existing working renderers functional. New graphics features must be optional, capability-checked and have a working fallback. Do not advertise a renderer in the menu before it actually works.
5. Do not commit credentials, game assets, personal paths, intermediate build files or proprietary SDK binaries without redistribution permission.
6. Report files changed, reasons, tests and build results, risks and remaining limitations. Never claim a build, benchmark or visual test succeeded unless it actually ran.

## Local development and builds

- Primary environment: Windows 11, Visual Studio 2022 Community, MSVC v143, Windows SDK, C++ desktop workload and Git.
- Verify upstream build prerequisites, including submodules and required packages. Use git submodule update --init --recursive where needed.
- Inspect src/engine.sln and current project configurations. Use xr_3da as startup project where applicable. Mixed x64 is a useful development configuration; use Release x64 for performance comparisons when available.
- Example from a Visual Studio Developer Command Prompt (verify configuration exists):

~~~powershell
msbuild src\engine.sln /m /p:Configuration=Mixed /p:Platform=x64
~~~

- Check actual output paths (normally bin/x64/Mixed or Release). Intermediate build directories are not release artifacts. Do not delete them automatically.
- Test with legally obtained compatible game data, correct fsgame.ltx and game selection arguments where applicable. Back up original binaries. Do not overwrite an existing game installation without approval.
- A Linux or cloud build is not proof of a successful Windows MSVC build. Document platform limitations.

## Initial source map

Verify paths and symbols against the current checkout. These are investigation starting points, not guaranteed APIs:

- src/xrEngine/EngineAPI.cpp — renderer discovery and initialization.
- src/xrEngine/xr_ioc_cmd.cpp — console renderer settings; separately trace UI bindings and game configuration.
- src/Layers/xrRender/ — shared rendering code, render backend, visual objects and draw graph.
- src/Layers/xrRenderPC_R4/ — existing Direct3D 11 renderer.
- src/Layers/xrRenderPC_GL/ — existing OpenGL renderer.
- src/xrEngine/device.cpp and xr_object_list.cpp — frame loop and object update investigation.
- src/xrCore/ — platform, allocation, threading and foundational services.
- res/gamedata/ — engine-provided resources and configuration; distinguish these from original copyrighted game assets.
- Externals/, sdk/, cmake/, .github/workflows/ and misc/windows/ — dependencies, build infrastructure, CI and packaging; verify their contents.

## Modernization milestones

Follow ROADMAP.md and adapt each milestone after inspecting the implementation. Do not start every subsystem at once.

### v0.1 — Reproducible baseline

- Document the exact build toolchain, dependencies, supported targets and launch procedure.
- Smoke-test existing renderer modes, main menu, game loading, saving/loading, resize and shutdown.
- Establish repeatable CPU/GPU frame time, FPS, 1% lows, RAM/VRAM usage and loading-time measurements with hardware, resolution, settings and scene recorded.

### v0.2 — CPU, memory and multithreading

- Profile first (for example Tracy, Visual Studio Profiler or platform-appropriate tools).
- Investigate allocation churn, cache locality, visibility collection, culling, streaming and render submission.
- Introduce task-based scheduling incrementally, with thread-local results and explicit synchronization. Preserve deterministic update order where required.
- Do not blindly parallelize Lua, AI, physics or object updates; audit shared state, lifetime and dependencies first. Avoid data races, deadlocks and unnecessary locks.

### v0.3–v0.4 — Direct3D 12

- Define a minimal shared rendering abstraction based on existing renderers; preserve DX11 and OpenGL.
- A possible new backend directory is src/Layers/xrRenderPC_DX12/ (proposed, not presumed to exist).
- Implement adapter/device, swapchain, resize, frame resources, descriptor allocation, resource states, fences and command submission. Validate a triangle, then real geometry, textures, materials, lighting, shadows, post-processing and UI.
- Use PSOs/root signatures, explicit lifetime tracking and the debug layer; investigate PIX captures and device-loss handling. Optimize batching and instancing only after measurement.
- Integrate renderer selection and capability detection only after a working backend exists.

### v0.5 — Shaders, materials and temporal rendering

- Improve lighting, shadow filtering, ambient occlusion, tone mapping and material handling. Keep legacy materials compatible; PBR maps are optional and must have sensible fallback values.
- Separate internal rendering resolution from output resolution. Provide correct camera/object motion vectors, previous transforms, jitter, depth, HDR/exposure, history resets on cuts/resizes and appropriate UI handling.
- Research NVIDIA Streamline/NGX, AMD FSR and Intel XeSS APIs using official SDK documentation. Distinguish super resolution, frame generation, ray reconstruction and neural rendering; do not assume DLSS 5 SDK access or unsupported GPU compatibility.
- Use runtime capability queries, graceful fallbacks and SDK-version-specific integration. Do not bypass hardware restrictions or include SDK binaries without redistribution permission.
- Original game texture replacement is not required for initial rendering work. Use original or properly licensed test assets for new material maps.

### v0.6 — Vulkan

- Inspect current upstream Vulkan work before introducing a backend. Reuse shared abstractions where appropriate.
- Validate device extensions, descriptors, SPIR-V, pipeline caches, synchronization, barriers and resource lifetimes. Use validation layers and establish feature parity before optimizing.

### v0.7 — Android and WebAssembly research

- Investigate existing upstream platform support before porting. Android: native C++ via NDK, ARM64, SDL/native platform layer and Vulkan; Java/Kotlin only for platform integration as needed.
- Web: evaluate Emscripten, WebAssembly and WebGPU/WebGL with a minimal engine prototype first. Address asset loading, memory limits, browser threading restrictions, input, audio and graphics capability differences. Do not promise full game compatibility prematurely.

### v1.0 — Stable releases

- Promote only verified, documented builds; ensure regression checks and compatibility notes are complete.

## Testing and review

- Build affected targets and run relevant existing tests. Check all affected renderer paths when feasible.
- Smoke-test startup, scene rendering, UI, save/load, resize and shutdown. For temporal rendering inspect motion, foliage, water, camera cuts and artifacts.
- Compare performance on identical hardware, drivers, resolution, settings and scenes. Repeat runs and record raw results; do not invent improvements.
- For every task list the checks actually performed and any checks that could not be run, with recommended local verification commands.

## Git, CI and releases

- origin points to the X-Ray Next fork; upstream points to OpenXRay/xray-16. dev is the integration branch; main may be established as a stable branch later, subject to owner approval.
- Prefer feature/*, fix/* and perf/* branches for substantial changes. Use concise English commit messages and describe testing in pull requests.
- Preserve existing CI. Add targeted build/test jobs and reproducible packaging when justified; protect secrets, avoid publishing unverified releases and do not alter repository settings without authorization.
- Release archives should contain only necessary engine executables, DLLs, permitted shaders/configuration/patch files, instructions, licensing notices and checksums. Debug symbols can be distributed separately. Never package original copyrighted game data or unlicensed third-party binaries.
- Respect the upstream license and third-party SDK requirements; check current terms before redistribution.

## Useful upstream references

- https://github.com/OpenXRay/xray-16
- https://github.com/OpenXRay/xray-16/wiki
- https://learn.microsoft.com/windows/win32/direct3d12/direct3d-12-graphics
- https://github.com/NVIDIA-RTX/Streamline
- https://docs.vulkan.org/
