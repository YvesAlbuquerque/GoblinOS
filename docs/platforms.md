# Platform strategy
Owner-accepted direction: desktop, mobile and TV platform adapters. Specific OS targets and delivery stages below are proposals, not implemented support.

Desktop: Windows/Linux full workspace and optional reversible shell integration. Mobile: Android/iOS, touch-first assistant, widgets, previews, approvals and remote control; Android launcher candidate subject to platform constraints, no iOS shell replacement assumption. Tablet: Android/iPadOS, auxiliary workspace, asset inspection and dashboards. TV: Android TV/Google TV, tvOS, Tizen and webOS candidates; ten-foot UI, D-pad/remote/gamepad, media, game launching or streaming integrations where supported, ambient dashboards. Web: complementary client. Embedded Linux/Raspberry Pi: optional dedicated panels.

Separate OS adapters from device-class presentation profiles. Share versioned capabilities, commands, events, configuration schemas and AI context contracts, not necessarily UI code. Discover capabilities at runtime; unavailable operations fail explicitly. Remote devices render locally where possible; authenticated state sync is distinct from virtual displays or video streaming. Pair devices explicitly, scope permissions, revoke access, handle disconnects and stale state. No default ambient microphone/screen capture.

Mobile: battery, thermal limits, lifecycle suspension, touch, orientation, safe areas, permissions and store restrictions. TV: focus navigation, readable ten-foot layouts, overscan/safe areas, remote input, HDR/media capabilities and constrained hardware. No assumed background execution or unrestricted filesystem/window access. Validate on real devices; emulators alone insufficient.

M0 investigate portability and restrictions; M1 design capability contracts; M2 responsive input/layout contracts; M7 proposed companion vertical slices. Desktop MVP unchanged pending owner review. Candidate technologies in technology.md; no SDK selected.

Modern-first target policy: Windows 11+, current Linux Wayland sessions, recent Android/iOS/iPadOS and TV platforms, modern browsers; x86-64/ARM64 candidates. Dedicated X11, 32-bit and obsolete OS support are not priorities. Exact minimum versions and exceptions require M0 evidence and approval. See [hardware policy](hardware-policy.md).

Technology Forward applies across all device classes: contemporary low-end is a target, not a legacy exception. Reassess platform baselines against expected delivery horizon and vendor lifecycle; publish validated support, not aspirational parity.
