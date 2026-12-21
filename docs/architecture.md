# Architecture proposal
Rust-first/native-first candidate; no permanent browser runtime requirement. Separate presentation, core, capabilities and platform adapters. Start with minimal vertical slice; split processes/crates only where evidence supports it.
## Process model
goblin-daemon: per-user lifecycle, commands, events, config, IPC. goblin-shell: UI, dock, widgets, surfaces. goblin-worker: cancellable preview/codecs/indexing/extensions, fault containment. goblin-connect: optional remote/AI. goblinctl: CLI. Authenticate local IPC (named pipes / Unix sockets); version contracts, bound queues, avoid blocking UI; process isolation alone is not sandboxing. Recover shell without losing daemon; preserve original desktop.
## Platform contracts
Display, Window, Workspace, Application, File, Search, Notification, Hardware, Audio, Input, Power, Shell, Credential providers. Windows Win32/COM/DWM/DXGI/PDH/WASAPI/DPAPI; Linux Wayland compositor protocols, D-Bus, XDG, PipeWire, sysfs/procfs, Secret Service; X11 candidate. Capability detection, not false parity: Wayland window control and layer-shell depend on compositor. Windows 11 and one Linux Wayland reference session proposed.
## Displays
Registry, surface lifecycle, layout, per-surface scheduler, profiles, routing, topology recovery. Render on demand; static/animated/interactive/media/gaming/hidden/remote policies. Share fonts/textures/pipelines only across compatible devices. Stable monitor identity with fallback; mixed DPI, refresh, HDR/SDR, orientation, hot-plug, multi-GPU. Remote displays later: authenticated state/event sync, local rendering; distinct from virtual monitors.
## Preview
Selection -> signature/MIME detection -> handler -> cache -> asynchronous decode -> progressive presentation -> release. Cancel stale requests, bound file sizes/decode resources, isolate risky parsers. Audio service independent of preview UI. 3D inspector not editor. Cross-monitor comparison and synchronized cameras.
## Extensions
Declarative widgets, data providers, scripted typed actions, preview workers, native out-of-process extensions, optional WASM, remote integrations, theme packages. Versioned manifests with permissions, resource limits, update cadence and lifecycle. No unstable Rust ABI as public plugin contract. TOML/GUI/CLI share schema; profiles exportable. Semantic tokens/components/layout/motion/assets/accessibility separate; one official skin at MVP.
## AI
Input -> deterministic or optional AI intent resolution -> typed command router -> validation/permission/confirmation -> local action/plugin/remote provider. No privileged AI bypass. Optional local STT/TTS/LLM and provider-neutral adapters. No mandatory network or private services.
## Target layout (not scaffolded)
Cargo workspace apps/daemon,shell,worker,ctl; crates/core,protocol,platform,platform-windows,platform-linux,display,render,preview,media,widgets,plugin-sdk,config,search as justified; extensions/, themes/, tests/fixtures, benchmarks/, docs/, tools/xtask, optional web app. Do not create empty crates. Shared UI contracts do not imply identical native/web implementation.

## AI-native foundation refinement
Semantic interaction is cross-cutting: human UI, CLI, automation and agents use shared capability contracts and governed commands. Capability registry, context broker, agent gateway, model routing, workflow composition, semantic search, approval and activity journal are candidate responsibilities, not mandatory processes. See [AI-native architecture](ai-native.md). M1 must establish minimal machine-facing contracts; M7 expands intelligence rather than retrofitting them.

## Mobile and TV adapters
Extend platform abstraction to Android, iOS/iPadOS and TV families (Android/Google TV, tvOS, Tizen, webOS candidates). Separate device class, OS capabilities and presentation/input profiles. Shared semantic contracts, local rendering and authenticated remote capabilities; no assumption of desktop-equivalent privileges. See [platform strategy](platforms.md).

Delivery sequencing is consolidated in [roadmap](roadmap.md): shared device-aware and AI-native contracts in M1, desktop surfaces in M2, distributed foundation in M7A, mobile/tablet in M7B, TV in M7C, advanced AI in M7D. These are proposed delivery gates, not implemented modules.

## Modern hardware policy
Prefer modern OS APIs, 64-bit targets and contemporary GPU/AI acceleration where measured beneficial. Capability discovery separates required baseline from optional features (HDR, ray tracing, NPU, etc.). Avoid legacy-only backends; no mandatory dedicated GPU or NPU without evidence. See [hardware policy](hardware-policy.md).

Technology Forward is a cross-cutting architectural pillar: isolate replaceable backends and versioned contracts, choose modern APIs by demonstrated benefit, scale workloads to modern low-end through high-end capability tiers, and avoid legacy-only complexity. Revisit baseline at delivery gates; preserve configuration/data migration independently of hardware policy.

Cross-project convergence: investigate reusable graphics, compute, media, semantic operations and device capabilities behind replaceable contracts; no mandatory shared runtime. See technology-convergence.md.
