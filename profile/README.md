<!-- Ideolect · Securenetes | .github | SPDX-License-Identifier: Apache-2.0 | (c) 2026 Mahammadali Palsaniya (Ideolect) -->
<div align="center">

# Ideolect

**software is built in India, for the whole world.**

[![Securenetes](https://img.shields.io/badge/Securenetes-open_core-0b7a65?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ideolect/Securenetes)
[![Licence: Apache-2.0](https://img.shields.io/badge/licence-Apache--2.0-5fd0b4?style=for-the-badge&labelColor=07090a)](https://github.com/Ideolect/Securenetes/blob/main/LICENSE)
[![Go](https://img.shields.io/badge/one_static-Go_binary-00ADD8?style=for-the-badge&logo=go&logoColor=white&labelColor=07090a)](https://github.com/Ideolect/Securenetes)
[![Website](https://img.shields.io/badge/securenetes.storive.in-website-7aa7ff?style=for-the-badge&labelColor=07090a)](https://securenetes.storive.in)

</div>

## 🛡️ Securenetes

**Proof-driven security for the whole infrastructure stack.** Scanners report what *might* be wrong; Securenetes
proves what *is* exploitable, ships each fix with the evidence that it works, and enforces it so the exposure cannot
return: Kubernetes, CI/CD, code and dependencies, Linux hosts and their network, AWS, web apps and more, in one
static Go binary. Every check runs in short-lived isolated sandboxes; nothing in production changes until you
approve it.

```mermaid
flowchart LR
  D["🔍 Discover"] --> V["🧪 Prove in an isolated sandbox"] --> R["🩹 Verified fix + signed evidence"]
  R --> E["🔒 Enforce"] --> L["🛡️ Defend live"]
  L -. every new change .-> D
```

| Repository | What it is |
|---|---|
| [**Securenetes**](https://github.com/Ideolect/Securenetes) | The open core: one Go binary, Apache-2.0. Start here. |
| [securenetes-packs](https://github.com/Ideolect/securenetes-packs) | New attack tools, techniques, heals and scanner adapters as YAML, checked by the core's own gates |
| [securenetes-bench](https://github.com/Ideolect/securenetes-bench) | Real targets with proven bugs and answer keys: the scoreboard Securenetes is measured on |
| [securenetes-siem](https://github.com/Ideolect/securenetes-siem) | Detections and dashboards for Sentinel, Splunk and Elastic, reading Securenetes' OCSF events |
| [securenetes-guard](https://github.com/Ideolect/securenetes-guard) | A browser guard that keeps Aadhaar, PAN, keys and customer data out of AI tools; text never leaves the browser |

**Try it:** `securenetes on ./your-infra` runs the whole loop on your own machine; nothing in production changes
until you add `--apply`, and only fixes that passed validation are applied.

**Honest status:** live enforcement on a real cluster and public recall and precision numbers are **NOT RUN** yet;
until they run, every Securenetes page says so.

## 📍 The master plan

Securenetes is built to one master roadmap, horizon by horizon. ✅ done on `main` · 🟡 partly built · ⬜ planned.
Nothing below ✅ is claimed as shipped, and versioned releases follow these tasks.

| Horizon | Goal | Task groups | Steps |
|---|---|---|---|
| **Horizon 0 — Foundation (done)** | the plane, clean architecture, own security, measurement seeds | 11 | ✅ 41 · 🟡 1 · ⬜ 0 |
| **Horizon 1 — MVP** | a stranger proves a real multi-step attack on their own infrastructure, heals it with signed evidence and contains a live attack on a real cluster | 21 | ✅ 2 · 🟡 48 · ⬜ 55 |
| **Horizon 2 — Product for paying companies** | every common infrastructure covered with proof; a production-grade hosted plane; data security proven, not only listed | 37 | ✅ 0 · 🟡 37 · ⬜ 123 |
| **Horizon 3 — Frontier: the autonomous containment plane** | the execution layer of the SOC: kernel and runtime read directly, every conclusion replayed in a microVM, exact containment | 22 | ✅ 0 · 🟡 35 · ⬜ 67 |
| **Horizon 4 — Category leader** | one console for red, blue and purple; enterprise identity, governance and compliance evidence | 18 | ✅ 0 · 🟡 45 · ⬜ 27 |

## 🧭 How we build

- **Solution first.** Every finding, message and page leads with the fix.
- **Proof, not claims.** A finding counts only when an attack worked on an isolated duplicate; a fix ships only when
  the re-attack fails and the service stays healthy.
- **One static Go binary.** C is kept for the planned eBPF kernel probes, attack frameworks and open-source tools run
  only in isolated containers, packs are YAML, and the browser parts are TypeScript and type-checked JavaScript with
  no framework.
- **Open core.** The Securenetes core is Apache-2.0 and built in the open.

## 🚧 Also at Ideolect

| Project | What it is | Status |
|---|---|---|
| **Clotser** | A new Ideolect project | Starting |
| **HMOS** | A public AI, built in the open | Planned |
| **Renva** | A design app for everyone | Planned |
| **Ideolect Browser** | A fast, private web browser | Planned |

Website: [securenetes.storive.in](https://securenetes.storive.in) · Security reports: [SECURITY.md](https://github.com/Ideolect/.github/blob/main/SECURITY.md) · Contributing: [CONTRIBUTING.md](https://github.com/Ideolect/.github/blob/main/CONTRIBUTING.md)

---
<sub>Ideolect · Securenetes</sub>
