<!-- Ideolect · Securenetes | .github | SPDX-License-Identifier: Apache-2.0 | (c) 2026 Mahammadali Palsaniya (Ideolect) -->
<div align="center">

# Ideolect

**Open-source software built in Gujarat, India, for the whole world.**

</div>

## Securenetes

**Proof-driven security for the whole infrastructure stack.** Scanners report what *might* be wrong; Securenetes
proves what *is* exploitable, ships each fix with the evidence that it works, and enforces it so the exposure cannot
return: Kubernetes, CI/CD, code and dependencies, Linux hosts and their network, AWS, web apps and more, in one
static Go binary. Every check runs in short-lived isolated sandboxes; nothing in production changes until you
approve it.

```mermaid
flowchart LR
  D["🔍 Discover"] --> V["🧪 Validate in an isolated sandbox"] --> R["🩹 Verified fix + signed evidence"]
  R --> E["🔒 Enforce"] --> L["🛡️ Defend live"]
  L -. every new change .-> D
```

| Repository | What it is |
|---|---|
| [**Securenetes**](https://github.com/Ideolect/Securenetes) | The open core: one Go binary, Apache-2.0. Start here. |
| [securenetes-packs](https://github.com/Ideolect/securenetes-packs) | New attack tools, techniques, heals and scanner adapters as YAML, checked by the core's own gate |
| [securenetes-bench](https://github.com/Ideolect/securenetes-bench) | Real targets with proven bugs and public answer keys: the scoreboard Securenetes is measured on |
| [securenetes-siem](https://github.com/Ideolect/securenetes-siem) | Detections and dashboards for Sentinel, Splunk and Elastic, reading Securenetes' OCSF events |
| [securenetes-guard](https://github.com/Ideolect/securenetes-guard) | A browser guard that keeps Aadhaar, PAN, keys and customer data out of AI tools; text never leaves the browser |

**Try it:** `securenetes on ./your-infra` runs on your own machine; nothing in production changes until you add
`--apply`, and only fixes that passed validation are applied.

Website: [securenetes.storive.in](https://securenetes.storive.in) · Security reports: [SECURITY.md](https://github.com/Ideolect/.github/blob/main/SECURITY.md) · Contributing: [CONTRIBUTING.md](https://github.com/Ideolect/.github/blob/main/CONTRIBUTING.md)

---
<sub>Ideolect · Securenetes</sub>
