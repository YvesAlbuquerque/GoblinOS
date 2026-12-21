# GoblinOS

**Built for people who create and play.**

A Polite Goblin project: a proposed AI-native, performance-first, beautiful and extensible computing environment for gamers, game developers and digital creators. Desktop, mobile, tablet and TV are architectural targets, with web companion surfaces; Windows and Linux are the proposed first delivery targets. GoblinOS is not a kernel or a Linux distribution.

## Status

Owner-approved concept and public repository; research and architecture planning only. No runnable shell, supported platform, benchmark, release or integration is claimed. License selection is pending; public visibility alone does not grant an open-source license.

## Start here

- [Requirements](docs/requirements.md)
- [Architecture](docs/architecture.md)
- [Technology and reuse research](docs/technology.md)
- [Roadmap and acceptance gates](docs/roadmap.md)
- [M0 research backlog](docs/m0-backlog.md)
- [AI-native architecture](docs/ai-native.md)
- [Platform strategy](docs/platforms.md)
- [Performance and validation](docs/performance.md)
- [Decision register](docs/decisions.md)
- [Contribution guide](CONTRIBUTING.md)
- [Agent instructions](AGENTS.md)
- [Security](SECURITY.md)

The core must work offline without private repositories, AI providers or commercial services. Native shell replacement is optional and must be reversible. Do not install experimental shell replacements on a daily-driver machine.

AI-native is a foundational design requirement, not a late chatbot feature. See [AI-native architecture](docs/ai-native.md).

Mobile (Android/iOS and tablets) and TV are explicit architectural targets alongside desktop and web. See [platform strategy](docs/platforms.md).

Modern-hardware-first: target contemporary and future devices; low overhead preserves resources for creation, gaming and AI rather than promising legacy compatibility. See [hardware and compatibility policy](docs/hardware-policy.md).
