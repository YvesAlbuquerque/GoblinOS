# Roadmap (proposed)
M0 Research: audit Windows/Linux shells, compare UI frameworks on identical workload, license audit, native surface and multi-monitor spikes, baseline performance, reuse review, threat model. Gate: evidence-backed stack ADRs, known risks, owner approval.
M1 Native foundation: minimal workspace, daemon lifecycle, authenticated IPC, typed commands, config, logging, CLI, platform detection, CI. Gate: runnable minimal Windows and Linux reference without shell replacement.
M2 Multi-display/UI: desktop, dock, palette, tokens, widgets, profiles, hot-plug, render-on-demand. Gate: independent two-screen mixed-DPI test and measured resources.
M3 Universal preview: image/audio/GLB/text, handler API, bounded thumbnail cache, cancellation, cross-display routing. Gate: rapid asset navigation without UI blocking, malformed input recovery.
M4 Extensibility: widget manager/layout editor, manifests, permissions, themes, profile export, SDK/examples. Gate: external contributor installs widget without modifying core.
M5 Gaming/performance: resource policies, hardware monitoring, basic game library, gamepad, profiling/soak. Gate: reproducible A/B gaming and creator workloads.
M6 Public alpha: installers, docs, release notes, rollback/uninstall, feedback. Gate: install/use/remove without private dependencies or desktop damage. Repository public from M0.
M7 AI/distributed: optional voice/providers, remote authentication, sync, web, remote displays. Gate: authorized cross-device actions and offline baseline.
M8 Native shell replacement: reversible Windows integration and supported Linux session. Gate: VM login/logout/suspend/recovery/rollback tests. Optional, not prerequisite for project value.
MVP candidate M1-M5: native core, Windows/Linux reference, multi-monitor, Polite Goblin skin, widgets, dock, launcher, profiles, image/3D/audio, hardware monitor, gaming mode, basic SDK. Full AI, web, marketplace and full replacement later. First vertical slice: two displays, dock, widget, launcher, image/GLB/audio preview; dogfood before expansion.
