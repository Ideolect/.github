<!-- Ideolect · Pencore | .github | SPDX-License-Identifier: Apache-2.0 | (c) 2026 Mahammadali Palsaniya (Ideolect) -->
<div align="center">

# Ideolect

**Software built in India, for the whole world.**

[![Pencore](https://img.shields.io/badge/Pencore-one_platform_against_every_attack-0b7a65?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ideolect/Pencore)
[![Licence: Pencore Licence](https://img.shields.io/badge/licence-Pencore_Licence-5fd0b4?style=for-the-badge&labelColor=07090a)](https://github.com/Ideolect/Pencore/blob/main/LICENSE)
[![Website](https://img.shields.io/badge/website-visit-7aa7ff?style=for-the-badge&labelColor=07090a)](https://securenetes.storive.in)

</div>

## 🛡️ Pencore

**One cyber security platform for everything a company runs.** Pencore reads code, cloud, servers, networks,
containers, pipelines and databases, finds the bugs, and attacks them in an isolated sandbox away from production.
You get the attack that worked, its evidence, and how a real attacker would use it, live in Prometheus, Grafana and your
SIEM. It never changes your files or your systems.

```mermaid
flowchart LR
  D["🔍 Find"] --> V["🧪 Prove in the sandbox"] --> R["💬 Explain it like an attacker"]
  R --> L["📡 Watch"]
  L -. every new change .-> D
```

**Try it:** `pencore on ./your-infra` runs all of it on your own machine.

| Repository | What it is |
|---|---|
| [**Pencore**](https://github.com/Ideolect/Pencore) | The platform: one Go binary, source visible, all rights reserved. Start here. |
| [Pencore-packs](https://github.com/Ideolect/Pencore-packs) | Attack tools, techniques and scanner adapters as YAML, checked by the platform's own gates |
| [Pencore-bench](https://github.com/Ideolect/Pencore-bench) | Real targets with proven bugs and answer keys: the scoreboard Pencore is measured on |
| [Pencore-siem](https://github.com/Ideolect/Pencore-siem) | Content for Sentinel, Splunk and Elastic that reads Pencore's OCSF events |
| [Pencore-guard](https://github.com/Ideolect/Pencore-guard) | The design of a browser guard that keeps Aadhaar, PAN, keys and customer data out of AI tools |
| [Pencore-sigma-cli](https://github.com/Ideolect/Pencore-sigma-cli) | Sigma rules converted to Splunk, Elastic and Sentinel queries, in one pinned container |

## 🧭 How we build

- **Solution first.** Every message and page leads with the answer.
- **Proof, not claims.** A bug is called proven only when our own attack worked on an isolated copy and its own marker
  came back.
- **One static Go binary.** Kernel probes are eBPF in C, open-source tools and attack frameworks run only in isolated
  containers, packs are YAML, and the browser parts are TypeScript and type-checked JavaScript with no framework.
- **Source visible.** Anyone can read what Pencore does. Copying, changing or selling it needs written permission.

## 🌱 Also at Ideolect

| Project | What it is |
|---|---|
| **Clotser** | A new Ideolect project |
| **HMOS** | A public AI, built in the open |
| **Renva** | A design app for everyone |
| **Ideolect Browser** | A fast, private web browser |

Website: [securenetes.storive.in](https://securenetes.storive.in) · Security reports: [SECURITY.md](https://github.com/Ideolect/.github/blob/main/SECURITY.md) · Contributing: [CONTRIBUTING.md](https://github.com/Ideolect/.github/blob/main/CONTRIBUTING.md)

---
<sub>Ideolect · Pencore</sub>
