# AI-native architecture
Status: owner-accepted direction; technical design proposed, not implemented.
GoblinOS is a shell designed for collaboration between humans, AI and deterministic automation. It must remain fast and useful offline with all inference disabled. Human UI, CLI and agents share governed capability contracts rather than relying on screenshot/click automation.
## Contracts
Discover capabilities with versioned schemas; observe authorized state; execute typed actions; subscribe to scoped events; compose actions; return structured outcomes, errors and evidence. Use stable IDs, cancellation, deadlines, correlation IDs and bounded queues. Expose only supported platform capabilities. Prefer deterministic execution and explicit confirmation for sensitive or irreversible actions. Undo where feasible, never promise universal rollback.
## Candidate responsibilities
Capability registry, context broker, agent gateway, model router, workflow composition, semantic/multimodal search, voice, AI widgets, approval center, activity journal and resource policy. Keep minimal contracts in core; optional providers/workers out of resident path. MCP is an adapter candidate, not a mandatory internal protocol. External agent identity, memory and organizational governance remain with owning systems; GoblinOS owns local shell interaction and permissions.
## Use cases
Natural-language workspace layout across monitors; preview and compare 3D assets using measured geometry; search images/audio/files semantically; inspect logs/builds/hardware; generate declarative widgets/themes/workflows subject to validation; voice control and accessibility; agent task monitoring and approvals. No claims of implemented capabilities.
## Model strategy
Small LLMs for intent, larger models for reasoning, specialist vision/embedding/audio/OCR/STT/TTS/code models where useful. Provider-neutral local/remote adapters; deterministic fallback; no mandatory inference or network. User controls context sharing, model residency, cost and resource limits.
## Safety
Untrusted content is not authority. Scope context and commands per actor/resource, authenticate IPC and remote sessions, validate schemas, handle stale state, require approval for sensitive actions, audit outcomes with redaction, support revocation and cancellation. No ambient screen/mic capture by default. No private dependency or unrestricted shell execution.
## Early validation
M0 compare protocols and threat models. M1 mock agent discovers and invokes a harmless command through same router as CLI, receives structured result, denied action stays denied, offline path works. M2 route authorized display/widget actions. M3 expose preview metadata. M4 validate generated declarative configuration before applying. M5 benchmark disabled and active AI, gaming suspension and resource release. M6 proposed real optional provider vertical slice. M7 expands voice/multimodal/remote capabilities.
