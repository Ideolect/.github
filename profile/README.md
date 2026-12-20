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
| **Horizon 0 — Foundation (done)** | The plane foundation, clean architecture, own security, measurement seeds and independent confirm, merged on main. | 11 | ✅ 41 · 🟡 1 · ⬜ 0 |
| **Horizon 1 — MVP** | A stranger installs Securenetes, points it at their own infrastructure, and watches it prove a real multi-step attack, heal it with signed evidence, and catch and contain a live attack on a real cluster; a 14-day Shadow Mode pilot shows a CISO what it caught and proved. | 21 | ✅ 2 · 🟡 48 · ⬜ 55 |
| **Horizon 2 — Product for paying companies** | Every common infrastructure a startup to a large company runs is covered with proof; the hosted plane is production-grade; data security reaches the depth of the leading data-security platforms, with exposures proven on the mirror instead of only listed. | 37 | ✅ 0 · 🟡 37 · ⬜ 123 |
| **Horizon 3 — Frontier: the autonomous containment plane** | Securenetes becomes the execution layer of the SOC: it reads the kernel and runtime directly, investigates autonomously, replays every conclusion on an isolated duplicate (microVM tier), contains the exact process, socket or session without cutting legitimate traffic, and heals the cause. | 22 | ✅ 0 · 🟡 35 · ⬜ 67 |
| **Horizon 4 — Category leader** | The platform large enterprises standardise on: one console for red, blue and purple; findings lifecycle and reports for every reader; enterprise identity and data governance; compliance evidence from signed attestations; ecosystem integrations; new domains (mobile, IoT, people and physical) with honest scope. | 18 | ✅ 0 · 🟡 45 · ⬜ 27 |

## 🧭 How we build

- **Solution first.** Every finding, message and page leads with the fix.
- **Proof, not claims.** A finding counts only when an attack worked on an isolated duplicate; a fix ships only when
  the re-attack fails and the service stays healthy.
- **One static Go binary**, and around it the language each job needs: YAML for packs, each SIEM's own query
  language, TypeScript for the browser guard.
- **Open core.** The Securenetes core is Apache-2.0 and built in the open.

### Languages: Go is the binary

| Language | Where | Never |
|---|---|---|
| **Go** | the binary, the `/v1` server, Enterprise, CI gates, the microVM tier | — |
| **C** | eBPF kernel programs only | anywhere else |
| **Rust** | a separate sidecar only, and only once a benchmark proves it | none today |
| **Ruby / Python** | Metasploit / Caldera, only inside mirror containers | never in the binary |
| **SQL** | SQLite / PostgreSQL | — |
| **TypeScript** | the browser guard | — |
| **JavaScript (type-checked)** | the console and website | no framework |
| **YAML / KQL / SPL / EQL** | rules, packs, SIEM content | — |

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
