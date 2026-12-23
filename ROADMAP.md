# X-Ray Next – development roadmap

A modernization fork of OpenXRay, preserving upstream attribution, license notices and compatibility. All milestones are planned, not shipped. Baseline: upstream dev commit 2a8e514; runtime validation remains pending.

## v0.1 – Build and baseline
- Reproduce x64 Mixed and Release builds; record toolchain and commit.
- Verify game launch, save/load and renderer selection using legitimately obtained original assets.
- Validate inherited CI and packaging; record CPU/GPU frame times, 1% lows, memory and screenshots.

## v0.2 – CPU and memory
- Profile before optimizing; improve visibility lists and render sorting.
- Parallelize independent tasks with thread-local storage; audit resource caching and streaming.
- Test AI, physics and save compatibility.

## v0.3 – Rendering infrastructure
- Keep DX11 and OpenGL operating while introducing API-neutral resources and command abstractions.
- Add motion vectors, projection jitter, HDR and temporal history; separate internal and display resolutions.

## v0.4 – Direct3D 12
- Device, swap chain, descriptors, PSO cache, command lists, fences and barriers.
- Validate triangle, geometry, full scene and UI before optimizations.
- Explore instancing, parallel command recording and indirect drawing.

## v0.5 – Image quality
- DLSS Super Resolution, FSR, XeSS, optional frame generation and Reflex on supported hardware.
- PBR materials, lighting, shadows, tone mapping and post-processing with legacy material compatibility.
- Evaluate DLSS 5 neural rendering when authorized SDK access is available.

## v0.6 – Vulkan
- Device, swap chain, SPIR-V, descriptors, resource lifetime and pipeline management.
- Compare behavior and performance with the reference renderer.

## v0.7 – Platform research
- Assess existing upstream Android/ARM64 and WASM work before extending it.
- Android NDK, thin platform UI/input layer and Vulkan; WebAssembly/WebGPU prototype subject to platform limitations.

## v1.0 – Stable release
- Regression tests, benchmarks, documented requirements, migration and known issues.
- Release only permitted engine binaries, configuration and resources. Keep original game assets separate; respect SDK redistribution terms.

## Workflow
- dev: integration branch (upstream default).
- main: planned stable release branch after baseline validation.
- feature/*, perf/*, fix/*: focused changes, review and passing CI before merge.
- Preserve existing CI and license notices. Publish versioned binaries and separate debug symbols only after validation.

## References
- [OpenXRay upstream](https://github.com/OpenXRay/xray-16)
- [Windows build instructions](https://github.com/OpenXRay/xray-16/wiki/%5BEN%5D-How-to-build-and-setup-on-Windows)
- [Streamline SDK](https://github.com/NVIDIA-RTX/Streamline)
