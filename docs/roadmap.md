# GoblinOS development roadmap

Status: Proposed delivery plan; project Documented. No milestone is claimed complete. Owner-approved direction: AI-native, performance-first, configurable, extensible, multi-monitor, desktop/mobile/TV architecture, creator/gamer focus. Windows/Linux desktop MVP first is a proposed delivery priority, not a restriction on architecture. No calendar commitments.

## Delivery rules
M0 is the next work. Dependencies are gates, not dates; parallel research is encouraged. AI contracts, Technology Forward, platform portability, security, accessibility and performance are cross-cutting from M0. Every gate requires reproducible evidence and recorded limitations; no implementation status inferred from documentation. Do not create empty crates or select dependencies before evidence. Release and shell replacement require owner approval.

## M0 — Research & decisions

- Status: Planned (proposed sequencing; not started or verified).
- Dependencies: None.
- Deliverables: Audit shell/UI/media candidates and licenses; compare identical native UI workloads; investigate desktop/mobile/TV restrictions, semantic protocols, reuse and threat model; define benchmark fixtures.
- Exit gate: Pinned evidence, comparative measurements, platform matrix, owner-approved stack/license ADRs.

## M1 — AI-native foundation

- Status: Planned (proposed sequencing; not started or verified).
- Dependencies: M0.
- Deliverables: Minimal workspace, lifecycle, authenticated IPC, config, CLI, capability registry, typed commands, scoped state/events, structured results, platform capability discovery and CI.
- Exit gate: Windows/Linux reference builds; mock agent and CLI use same harmless command; denial, cancellation and offline tests pass.

## M2 — Desktop & multi-display

- Status: Planned (proposed sequencing; not started or verified).
- Dependencies: M1.
- Deliverables: Dock, launcher, widgets, Polite Goblin skin, independent surfaces, profiles, mixed DPI, hot-plug, render-on-demand; touch and D-pad layout contracts.
- Exit gate: Two physical displays independently configurable; topology recovery, accessibility and resource measurements; agent can invoke authorized layout action.

## M3 — Universal preview

- Status: Planned (proposed sequencing; not started or verified).
- Dependencies: M1; M2 for integrated UI.
- Deliverables: Image, GLB/glTF, audio and text handlers; progressive decode, bounded cache, cancellation, worker recovery, structured metadata and cross-display routing.
- Exit gate: Rapid selection without UI blocking; malformed input and memory recovery tests; audio continues according to policy; 3D counts checked against fixtures.

## M4 — Widgets & extension SDK

- Status: Planned (proposed sequencing; not started or verified).
- Dependencies: M2; M3 handler contract.
- Deliverables: Declarative widgets, layout editor, manifests, permissions, themes, profile export, SDK examples; AI-generated config validation.
- Exit gate: Independent contributor installs widget without core change; invalid/unauthorized config rejected; extension failure contained.

## M5 — Gaming & creator performance

- Status: Planned (proposed sequencing; not started or verified).
- Dependencies: M2–M4.
- Deliverables: Hardware metrics, gamepad, game library integration, resource policy, inference suspension, profiling and dogfooding.
- Exit gate: Reproducible baseline A/B gaming and creator workloads, agreed budgets, long-session and resource-release evidence.

## M6 — Public desktop alpha

- Status: Planned (proposed sequencing; not started or verified).
- Dependencies: M1–M5.
- Deliverables: Installers, uninstall/recovery, docs, feedback, one optional real AI provider vertical slice, offline fallback.
- Exit gate: Clean install/use/remove on supported reference systems; real provider and disabled mode validated; owner approves release.

## M7A — Distributed foundation & web

- Status: Planned (proposed sequencing; not started or verified).
- Dependencies: M1; release after M6 proposed.
- Deliverables: Authenticated pairing, scoped remote commands, revocation, state sync, reconnect, web client.
- Exit gate: Two devices exchange authorized state/actions; replay, stale state, revocation and disconnect tests; local operation unaffected.

## M7B — Mobile & tablet

- Status: Planned (proposed sequencing; not started or verified).
- Dependencies: M7A.
- Deliverables: Touch-first companion, assistant, approvals, widgets, asset previews, orientation/lifecycle; Android and iOS/iPadOS candidates.
- Exit gate: Real-device validation per selected OS; battery/lifecycle, permissions and accessibility checks; unsupported actions explicit.

## M7C — TV & living room

- Status: Planned (proposed sequencing; not started or verified).
- Dependencies: M7A.
- Deliverables: Ten-foot UI, D-pad/gamepad, media, dashboards, gaming/streaming integrations where supported; Android/Google TV, tvOS, Tizen, webOS candidates.
- Exit gate: Real TV/device validation per selected OS; focus navigation, media capability and resource tests.

## M7D — Advanced AI & workflows

- Status: Planned (proposed sequencing; not started or verified).
- Dependencies: M6; M7A for remote features.
- Deliverables: Voice, specialist models, multimodal search, contextual workflows, agent monitoring, optional provider integrations.
- Exit gate: Measured quality/latency/cost; scoped context, prompt-injection and approval tests; deterministic fallback.

## M8 — Optional native shell integration

- Status: Planned (proposed sequencing; not started or verified).
- Dependencies: M6; separate owner approval.
- Deliverables: Reversible Windows shell integration and supported Linux session; no custom compositor by default.
- Exit gate: Disposable VM login/logout/suspend/crash/rollback tests; explicit approval before real installation.

## MVP and expansion boundaries
Desktop MVP candidate M1–M5; M6 public alpha adds one optional real AI integration. M7A–D are independently scoped expansion tracks; mobile and TV are architectural requirements from M0, not mandatory desktop alpha deliverables. M8 optional. First vertical slice: two displays, dock, widget, launcher, image/GLB/audio preview and mock-agent command. No marketplace, kernel, distribution, full 3D editor or own compositor required.

## Work breakdown
See [M0 research backlog](m0-backlog.md). Later milestones should be decomposed after preceding evidence gates. Track implementation in issues/PRs when created; this document is the roadmap, not proof of execution.

## Modern hardware delivery policy
M0 must establish a dated minimum-support matrix, representative modern low-end/mainstream/high-end device tiers, expected delivery horizon and modern API baseline; no legacy-only backend commitment. M1 implements capability detection and explicit unsupported-feature behavior. M2–M5 validate modern integrated/discrete GPU and resource tiers; M7 validates contemporary mobile/TV devices and lifecycle. M6 release notes declare tested versions and exclusions. M8 remains optional. See [hardware policy](hardware-policy.md).

Reassess technology baselines at M1 architecture decisions, M6 alpha and each M7 platform release; validate modern low-end separately from legacy exclusions. No milestone dates or future hardware assumptions are implied.

M0 includes cross-project technology convergence research (R15); evidence informs M0 decision synthesis without requiring speculative external technology or delaying independent shell delivery.
