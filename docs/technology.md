# Technology and reuse candidates
No library selected or audited. Verify current upstream code, maintenance, license, transitive dependencies, API support, packaging and benchmarks before adoption. Prefer embed small libraries, integrate external tools, extract only with compatible rights, reference without copying. No large fork by default.
## Stack
Rust core; Slint DSL vs Iced vs Qt Quick vs Tauri/Svelte (compare same native surface workload, accessibility, IME, drag/drop, multi-monitor, idle, startup, license). egui for technical inspectors candidate; wgpu/WGSL for 3D not entire UI rewrite. TypeScript/Svelte web; TOML/Serde/schemars/JSON Schema; SQLite/rusqlite; tokio only as needed; tracing, thiserror/anyhow, clap, notify, rayon, interprocess, glam, uuid, windows-rs, zbus, wayland-client, smithay-client-toolkit, x11rb, winit, wasmtime optional. C/C++ bindings when justified.
## Upstream inventory
- Shell: https://github.com/eythaann/Seelen-UI ; https://github.com/Lemxy/WinRust ; https://github.com/lilidoxdev/winlestia ; https://github.com/pop-os/cosmic-epoch ; https://quickshell.org/ ; https://github.com/caelestia-dots/shell ; Smithay (later compositor research). Reference/extraction candidates; verify URLs and licenses.
- 3D: F3D (initial external integration), gltf-rs, Assimp, wgpu, Bevy reference. Images: image-rs, resvg, OpenImageIO. Audio: Symphonia, CPAL, Rodio. Video: mpv, FFmpeg (codec/distribution audit). QuickLook and PowerToys Peek reference.
- Search/files: Everything optional Windows integration, Yazi reference, Flow Launcher, Kando, Tantivy, nucleo. Gaming: Playnite, Heroic, MangoHud, PresentMon, LibreHardwareMonitor, sysinfo, gilrs, GameMode. No invasive game hooks.
- AI: whisper.cpp, sherpa-onnx, Silero VAD, openWakeWord, Piper, llama.cpp, Ollama, MCP, optional external agent/workflow providers.
## Research gates
For each candidate record upstream URL, pinned commit/version, SPDX and transitive licenses, supported OS, architecture, integration strategy, build/runtime costs, benchmark results, security and replacement path. Private reusable modules may be considered only after explicit publication clearance; public build must never depend on them. MIT/Apache-2.0 candidate, not selected. GPL/LGPL, codecs, assets and trademark need separate review.

AI-native research: evaluate MCP as optional adapter over internal typed contracts, not as mandatory core transport; JSON Schema, local/remote provider adapters, embeddings/vector search only after measured need, vision/audio/OCR specialists, model routing and deterministic fallback. Evaluate interoperability with existing agent systems without requiring private services. No model or protocol selected.

Mobile/TV candidates: Android SDK/Kotlin, iOS/iPadOS/tvOS SDK/Swift, Rust FFI, Slint/Iced/Qt/Tauri platform support to be verified, web/PWA where supported, Tizen/webOS web SDKs. Audit store policies, lifecycle, input, media codecs, GPU and distribution before selecting. No framework parity assumed.

Modern-first selection: prefer maintained contemporary APIs and native 64-bit toolchains. Vulkan/D3D12/Metal/WebGPU are candidates by platform; do not require legacy-only graphics backends. Evaluate framework transitive backends, actual device coverage, power and performance before adoption. X11 is not a dedicated support priority; any incidental compatibility must not impose material maintenance burden.

Technology Forward selection gate: compare candidates against expected delivery horizon, maturity, ecosystem trajectory, measured goal fit, modern low-end coverage, maintenance burden and migration path. Neither novelty nor broad legacy coverage is sufficient justification. Re-evaluate dated decisions when evidence changes; no speculative future hardware dependency.

Evaluate cross-project reuse alongside upstream alternatives using docs/technology-convergence.md; public rights and independent build/runtime are hard gates.
