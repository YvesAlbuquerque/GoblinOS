# Decision register
2026-12-21 owner accepted direction: GoblinOS name, public repo, gamer/creator focus, extreme performance/lightness, beauty, widgets, easy customization/extensibility, cross-platform shell, multi-monitor extended functionality, instant 3D/image/audio previews. Prior conversation establishes AI/voice and web companion vision. One official Polite Goblin MVP skin, skin-ready architecture.
Proposed: Rust-first, native-first, process split, platform contracts, M0–M8 roadmap, performance budgets, candidate libraries, optional integrations, MIT/Apache-2.0. Pending: license, UI framework, Linux reference compositor, IPC protocol, plugin sandbox, benchmark thresholds, distribution, trademark/asset rights. No implementation or validation implied.
ADR template: context; options; evidence (pinned versions and measured results); decision/status; consequences; rollback; owner approval where required.

2026-12-21 owner refinement (Accepted direction): AI-native shell from inception, not AI added as an afterthought. Optional inference does not mean optional architectural support. Proposed: semantic interaction layer, capability registry, context broker, agent gateway, model routing, workflows, approval journal, early mock-agent validation and real optional provider at alpha. Specific protocols/providers remain pending.

2026-12-21 owner refinement (Accepted direction): mobile and TV are explicit platform adapter targets. Specific OS coverage, native versus web implementation, release order and parity remain proposed/pending validation.

2026-12-21 roadmap consolidation (Proposed): retain M0–M6 and optional M8, split M7 into distributed/web (A), mobile/tablet (B), TV (C), advanced AI (D). Desktop-first delivery priority remains proposed; no dates, SDKs or milestone completion claimed.

2026-12-21 owner refinement (Accepted direction): target contemporary and future devices, not very old hardware or technology; legacy compatibility is not a priority. Proposed modern OS/API/64-bit baseline and explicit support matrix; exact minimum versions, device tiers and exceptions pending M0 validation and owner approval.

2026-12-21 owner confirmation (Accepted direction): Technology Forward is a foundational pillar. GoblinOS is intended as a future-facing solution over a long development horizon; use the best technology for its goals without being constrained by obsolete technology. Contemporary low-end, mainstream and high-end are in scope. Exact baseline, APIs and delivery timing remain pending evidence. Pillar name is a documentation label.

2026-12-21 (Accepted direction): investigate cross-project technology convergence, sharing contracts first and extracting implementation only after compatible concrete uses and rights review. No mandatory external runtime or speculative dependency. See technology-convergence.md.
