# Agent instructions
Read README, docs/decisions.md, requirements, architecture, roadmap and nearest instructions before work. Public repository is self-contained; never require private Polite Goblin sources. Do not disclose private data, credentials or internal assets. Accepted owner requirements outrank proposals. Do not select framework, license or shell replacement without evidence and owner approval. Prefer small reviewable vertical slices, reuse before invention, minimal dependencies, explicit ownership, cancellation, bounded queues and caches, least privilege, accessibility and reversible changes. Record commands actually run, environment, results, failures and remaining unknowns; never claim unrun tests. Do not install or replace a real shell, publish releases, or perform irreversible actions without explicit approval. No speculative empty crates. Start with M0; use ADRs for decisions and evidence links for claims. Public docs in English. Status: Proposed, Accepted direction, Documented, Planned, Scaffolded, Prototyped, Validated, MVP-ready, Released, Production-ready; never conflate them.

Every new capability must consider machine discovery, authorized observation, typed actions, events, structured results and deterministic alternatives. Do not defer these contracts to M7. Treat AI outputs and retrieved content as untrusted; never grant agents implicit privileges. See docs/ai-native.md.

Platform contracts must account for mobile and TV from inception; do not assume desktop input, unrestricted OS access or permanent background execution. See docs/platforms.md.

Use docs/roadmap.md as the consolidated delivery sequence and docs/m0-backlog.md for initial research tasks. M7A–D are separate distributed, mobile, TV and advanced AI tracks; do not defer foundational contracts. Record evidence before changing milestone status.

Follow docs/hardware-policy.md. Do not add legacy-only backends or compatibility shims without evidence and owner approval. Preserve capability detection, accessibility and graceful degradation on supported modern devices.

Technology Forward is a foundational owner-approved pillar, not an optional optimization. Evaluate technologies against expected delivery and maintenance horizons, not only today's installed base. Distinguish modern low-end from legacy; do not exclude affordable contemporary devices merely for limited compute. Prefer demonstrated benefits over novelty; record maturity, migration and maintenance tradeoffs. Do not freeze M0 candidates as permanent requirements.

Follow docs/technology-convergence.md: share contracts first, extract only after compatible concrete uses and rights review; never add speculative external dependencies or disclose private research.
