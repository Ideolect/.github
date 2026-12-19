<!-- Ideolect · Securenetes | .github | SPDX-License-Identifier: Apache-2.0 | (c) 2026 Mahammadali Palsaniya (Ideolect) -->
<div align="center">

# Ideolect

**Open-source software built in Gujarat, India, for the whole world.**

</div>

## Securenetes

**Every hole found. Every fix proven. Then locked.** Securenetes maps a company's infrastructure, builds a mirror of
it, attacks only the mirror, proves each fix there, applies the same fix to the real systems, locks it so the hole
never comes back, and fights live attacks beside them: Kubernetes, CI/CD, code and dependencies, Linux hosts and
their network, AWS, web apps and more, in one static Go binary.

```mermaid
flowchart LR
  M["🗺️ Map"] --> T["🪞 Mirror"] --> A["⚔️ Attack the mirror"] --> H["🩹 Heal, proven"]
  H --> P["✅ Apply"] --> L["🔒 Lock"] --> F["🛡️ Fight back live"]
  F -. every new change .-> M
```

| Repository | What it is |
|---|---|
| [**Securenetes**](https://github.com/Ideolect/Securenetes) | The open core: one Go binary, Apache-2.0. Start here. |
| [securenetes-packs](https://github.com/Ideolect/securenetes-packs) | New attack tools, techniques, heals and scanner adapters as YAML, checked by the core's own gate |
| [securenetes-bench](https://github.com/Ideolect/securenetes-bench) | Real targets with proven bugs and public answer keys: the scoreboard Securenetes is measured on |
| [securenetes-siem](https://github.com/Ideolect/securenetes-siem) | Detections and dashboards for Sentinel, Splunk and Elastic, reading Securenetes' OCSF events |
| [securenetes-guard](https://github.com/Ideolect/securenetes-guard) | A browser guard that keeps Aadhaar, PAN, keys and customer data out of AI tools; text never leaves the browser |

**Try it:** `securenetes on ./your-infra` runs the whole loop on your own machine; nothing real changes until you
add `--apply`, and only after the mirror passed.

Website: [securenetes.storive.in](https://securenetes.storive.in) · Security reports: [SECURITY.md](https://github.com/Ideolect/.github/blob/main/SECURITY.md) · Contributing: [CONTRIBUTING.md](https://github.com/Ideolect/.github/blob/main/CONTRIBUTING.md)

---
<sub>Ideolect · Securenetes</sub>
