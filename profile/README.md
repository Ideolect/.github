<!-- Ideolect · Securenetes | .github | SPDX-License-Identifier: Apache-2.0 | (c) 2026 Mahammadali Palsaniya (Ideolect) -->
<div align="center">

# Ideolect

**Software built in India, for the whole world.**

[![Securenetes](https://img.shields.io/badge/Securenetes-open_core-0b7a65?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ideolect/Securenetes)
[![Licence: Apache-2.0](https://img.shields.io/badge/licence-Apache--2.0-5fd0b4?style=for-the-badge&labelColor=07090a)](https://github.com/Ideolect/Securenetes/blob/main/LICENSE)
[![Website](https://img.shields.io/badge/securenetes.storive.in-website-7aa7ff?style=for-the-badge&labelColor=07090a)](https://securenetes.storive.in)

</div>

## 🛡️ Securenetes

**One product for the whole fight.** Securenetes finds how an attacker gets in and proves it on an isolated copy of
your systems, heals it with evidence, locks it, fights back live, checks that every defence fires, and watches where
sensitive data lives. Red, blue and purple teams in one static Go binary, with the strongest open-source tools plugged
in as adapters. Kubernetes, CI/CD, code and dependencies, containers, Linux and Windows hosts and their network, AWS
and web apps. Nothing in production changes until you approve it.

```mermaid
flowchart LR
  D["🔍 Discover"] --> V["🧪 Prove on an isolated mirror"] --> R["🩹 Verified fix + signed evidence"]
  R --> E["🔒 Enforce"] --> L["🛡️ Defend live"]
  L -. every new change .-> D
```

**Try it:** `securenetes on ./your-infra` runs the whole loop on your own machine. Only fixes that passed on the
mirror are applied, and only when you add `--apply`.

| Repository | What it is |
|---|---|
| [**Securenetes**](https://github.com/Ideolect/Securenetes) | The open core: one Go binary, Apache-2.0. Start here. |
| [securenetes-packs](https://github.com/Ideolect/securenetes-packs) | Attack tools, techniques, heals and scanner adapters as YAML, checked by the core's own gates |
| [securenetes-bench](https://github.com/Ideolect/securenetes-bench) | Real targets with proven bugs and answer keys: the scoreboard Securenetes is measured on |
| [securenetes-siem](https://github.com/Ideolect/securenetes-siem) | Detections and dashboards for Sentinel, Splunk and Elastic, reading Securenetes' OCSF events |
| [securenetes-guard](https://github.com/Ideolect/securenetes-guard) | A browser guard that keeps Aadhaar, PAN, keys and customer data out of AI tools; the text never leaves the browser |
| [securenetes-sigma-cli](https://github.com/Ideolect/securenetes-sigma-cli) | Sigma rules converted to Splunk, Elastic and Sentinel queries, in one pinned container |
| [securenetes-mobile-adapters](https://github.com/mzpworkspace/securenetes-mobile-adapters) | Pinned apktool, JADX and APKiD containers that unpack mobile apps for scanning |

## 🧭 How we build

- **Solution first.** Every finding, message and page leads with the fix.
- **Proof, not claims.** A finding counts only when an attack worked on an isolated duplicate; a fix ships only when
  the re-attack fails and the service stays healthy.
- **One static Go binary.** Kernel probes are eBPF in C, open-source tools and attack frameworks run only in isolated
  containers, packs are YAML, and the browser parts are TypeScript and type-checked JavaScript with no framework.
- **Open core.** The Securenetes core is Apache-2.0 and built in the open.

## 🌱 Also at Ideolect

| Project | What it is |
|---|---|
| **Clotser** | A new Ideolect project |
| **HMOS** | A public AI, built in the open |
| **Renva** | A design app for everyone |
| **Ideolect Browser** | A fast, private web browser |

Website: [securenetes.storive.in](https://securenetes.storive.in) · Security reports: [SECURITY.md](https://github.com/Ideolect/.github/blob/main/SECURITY.md) · Contributing: [CONTRIBUTING.md](https://github.com/Ideolect/.github/blob/main/CONTRIBUTING.md)

---
<sub>Ideolect · Securenetes</sub>
