# M0 research backlog

Proposed tasks; no GitHub issues or research execution implied. P0 blocks architecture selection; P1 informs later scope. All tasks record pinned sources, versions, licenses, reproducible commands, environment, results, limitations and recommendation. Research may run in parallel; no private source publication.

| ID | Priority | Task | Acceptance evidence |
|---|---|---|---|
| R01 | P0 | Windows shell audit | Seelen UI, WinRust, Winlestia: verified upstream, integration boundaries, recovery and license matrix |
| R02 | P0 | Linux shell audit | COSMIC, Quickshell and alternatives; compositor capability matrix and reference-session proposal |
| R03 | P0 | UI competition | Same widget/dock workload in Slint, Iced, Qt Quick, Tauri; startup, idle, memory, accessibility and native surface evidence |
| R04 | P0 | Platform portability | Android/iOS/tablet/TV/web constraints, lifecycle, input, packaging and SDK matrix; candidate real-device test plan |
| R05 | P0 | Multi-display spike | Two physical displays, mixed DPI, hot-plug, independent update policies and recovery |
| R06 | P0 | AI contracts | Typed schema, discovery, state, events, results, MCP adapter alternatives; mock-agent design and denial cases |
| R07 | P0 | Security model | Threat model for IPC, remote pairing, untrusted media/plugins, prompt injection, approvals and rollback |
| R08 | P0 | Performance baseline | Reproducible hardware/workload protocol, full process-tree accounting, gaming A/B and budget proposal |
| R09 | P0 | License and reuse | SPDX/transitive review, public build independence, asset rights, owner license decision request |
| R10 | P1 | Media/3D research | F3D, glTF, Assimp, image/audio/video candidates; fixtures, cancellation, memory and malformed input tests |
| R11 | P1 | Gaming and hardware | Native metrics, gamepad, game library integrations, anti-cheat-safe boundaries |
| R12 | P1 | Distributed experience | Pairing, local rendering/state sync, mobile/TV focus and touch prototypes; no streaming assumption |
| R13 | P1 | AI development workflow | Agent task contracts, review gates, reproducible benchmark artifacts and CI strategy; no autonomous release |
| R14 | P0 | Decision synthesis | Depends on R01–R09; compare evidence, unresolved risks, ADRs and owner approval before M1 |

## Modern hardware refinement
R01–R04: compare current OS/API support and maintenance costs; exclude legacy-only requirements unless justified. R05/R08: test contemporary representative hardware tiers, including integrated graphics and mixed displays. R06: assess optional CPU/GPU/NPU acceleration. R09: audit dependencies that impose legacy backends. R14: require dated support matrix, minimum OS/API/architecture proposals, optional feature tiers, exclusions and owner approval. No exact minimum versions selected yet.

Technology Forward acceptance evidence: R03/R04/R08/R09/R14 must distinguish contemporary low-end from obsolete platforms, assess candidate maturity and expected delivery horizon, quantify legacy-only burden where feasible, and propose baseline plus optional tiers and reassessment triggers. No fixed generation cutoff without evidence.

| R15 | P1 | Cross-project technology convergence | Compare concrete shell needs, compatible reuse candidates, interfaces, alternatives, measured benefit, ownership, rights and exclusions; no speculative dependencies. Feed R14 where relevant. |

## R15 scope refinement
Owner-approved direction (2026-12-21): compare concrete shell requirements with existing 2D/3D creative workflows and reusable application foundations, including canvas, viewport, comparison, inspector, timeline, media, GPU compute and semantic operations. Investigate interoperability and independently versioned modules; no forced stack, mass refactor or private dependency. Require two compatible concrete uses and rights clearance before extraction. Preserve specialist ownership and existing validation gates. R15 remains P1 research, not implementation.
