Security-driven systems work—rooted in an early interest in hacking and how machines actually execute under the hood, long before the pop-culture wave. Focused on Windows internals and core architecture rather than wrapper tools. Once the system model is clear, driving CLI/GUI tooling (including via LLMs) is straightforward.

### Focus & Active Work
- **Red team & offensive dev:** Primary focus on red team operations, offensive tooling, and understanding how vulnerabilities and Windows internals behave under the hood.
- **Implants & C2 (C++/Rust):** Core coding focus around C++/Rust implants, C2 mechanics, and surrounding components.
- **Playbooks & vault:** Active Directory playbooks (more mature) and privilege escalation playbooks (less hands-on practice so far), alongside broader private notes.

Project 1 — AceLdrAdx / AdaptixC2 v2

Position-independent x64 reflective loader for Windows 10/11, used as an AdaptixC2 v2 Agent Extender (agent + listener) in stageless mode: a 7,451-byte AceLdrAdx loader maps an 88,576-byte Adaptix beacon DLL in memory (PEB walk, IAT, relocations, per-section protections), then calls its DllMain; the beacon (adaptix_default) connects to the TCP listener and opens an Adaptix session. Derived from Kyle Avery's AceLdr (MIT),  for x64 Win10/11 and wired into AdaptixC2 v2.

Project 2 — Noxy (FFI-focused, shorter)

AdaptixC2 v2 experiment stack: a Go agent plugin with a Rust agent scaffold (noxy_agent), an external Go listener plugin (noxy_listener), and noxygen — a minimal Rust host embedding the Oxigen VM to run .oxi scripts with restricted FFI capabilities (Capability::Ffi), registering native functions and invoking on_update. Dynamic scripting is the goal: scripts call only the FFI operations the host explicitly exposes, with Windows x64 cross-compilation and a MessageBox FFI test. Includes wasm-sandbox-lab for WebAssembly execution/sandbox experiments.

Project 3 — Rust stealer

Rust stealer (WIP): Unfinished Cloudflare-to-Telegram exfiltration flow in Rust, built as a learning exercise by implementing its parts incrementally.

Project 5 — Active Directory & Privesc Playbook, need grind HTB machine AD. 

### Repositories
- **Public:** [`Nyx`](https://github.com/SynAck-rm-f/Nyx)
- **Private:** Most commits go into a private research vault, WIP experiments, and playbooks.
