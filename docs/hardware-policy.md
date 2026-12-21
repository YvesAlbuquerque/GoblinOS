# Modern hardware and compatibility policy

Accepted direction: contemporary and future devices, not very old hardware or technologies. Lightweight means low overhead for gaming, creation and AI, not a promise of legacy support.

## Proposed baseline
Windows 11 and future supported versions; current Linux Wayland sessions; recent Android, iOS/iPadOS and TV platforms; modern browsers. x86-64 and ARM64 candidates. D3D12, Vulkan, Metal and WebGPU candidates as appropriate. Dedicated X11, 32-bit, obsolete OS/browser and legacy graphics backend support are not priorities. Exact versions, API feature levels and exceptions remain pending M0 evidence and owner approval. Incidental compatibility is acceptable if it does not impose material cost.

## Capability tiers
Modern does not mean high-end. Include contemporary integrated GPUs, mainstream mobile and constrained TVs. Detect features at runtime; distinguish baseline from optional HDR, VRR, ray tracing, advanced compute, NPU and other accelerators. No mandatory dedicated GPU/NPU or AI inference. Use CPU/GPU/NPU according to measured latency, energy and contention; preserve deterministic offline operation. Accessibility and graceful degradation remain requirements on supported devices.

## Lifecycle
M0 records dated OS/API/architecture matrix, representative device fixtures, vendor support status, distribution constraints and explicit exclusions. Prefer maintained dependencies; avoid legacy-only shims without evidence and approval. Review baseline at release gates; publish tested versions and deprecation notices before dropping previously supported targets. No arbitrary annual cutoff or exact minimum hardware selected. No support or performance claim until validated on owning platform.
