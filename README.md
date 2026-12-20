<!-- Ideolect · Securenetes | .github | SPDX-License-Identifier: Apache-2.0 | (c) 2026 Mahammadali Palsaniya (Ideolect) -->
<div align="center">

# Ideolect/.github

**The defaults every Ideolect repository inherits: the organisation's profile page, its security policy, how to contribute, how to get help, and the issue and pull request forms.**

[![check](https://github.com/Ideolect/.github/actions/workflows/check.yml/badge.svg)](https://github.com/Ideolect/.github/actions/workflows/check.yml)
[![Licence: Apache-2.0](https://img.shields.io/badge/licence-Apache--2.0-5fd0b4)](LICENSE)
[![Organisation: Ideolect](https://img.shields.io/badge/org-Ideolect-07090a?logo=github)](https://github.com/Ideolect)

</div>

> [!TIP]
> **SOLUTION:** GitHub uses a file from this repository for any Ideolect repository that has no file of its own with
> the same name. Change a default here once, and every repository without its own copy follows.

## 📦 What GitHub takes from here

| File | Where GitHub shows it |
|---|---|
| [`profile/README.md`](profile/README.md) | the public page at [github.com/Ideolect](https://github.com/Ideolect) |
| [`SECURITY.md`](SECURITY.md) | "Report a vulnerability" on every repository: private vulnerability reporting, never a public issue |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | the "Contributing" link on issues and pull requests |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | the "Code of conduct" link in every repository |
| [`SUPPORT.md`](SUPPORT.md) | the "Support" link: where to ask for help |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | the bug and feature forms (`bug.yml`, `feature.yml`, `config.yml`) |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | the body every new pull request starts with |

## 🌐 Where it sits in the nine repositories

```mermaid
flowchart LR
  subgraph pub["Public"]
    CORE["<b>Securenetes</b> (core)<br/>one static Go binary · Apache-2.0"]
    PACKS["securenetes-packs<br/>YAML adapters + intel"]
    BENCH["securenetes-bench<br/>targets + answer keys"]
    SIEM["securenetes-siem<br/>KQL · SPL · EQL content"]
    GUARD["securenetes-guard<br/>browser data guard"]
    GH[".github<br/>org profile + policies"]
  end
  subgraph int["Internal"]
    ENT["securenetes-enterprise<br/>hosted server · Go"]
    OPS["securenetes-ops<br/>deploy config + runbooks"]
    STRAT["Ideolect-Starategy<br/>roadmap + handoff"]
  end
  PACKS -->|"loaded through the core's gates in CI"| CORE
  CORE -->|"CI pins a bench commit · N3 scores it"| BENCH
  CORE -->|"OCSF events · T46"| SIEM
  CORE -->|"recognisers as Wasm · policy over /v1"| GUARD
  ENT -->|"imports pkg/ at a pinned commit"| CORE
  OPS -->|"installs released binaries by checksum"| ENT
  STRAT -.->|"tasks · ADR proposals"| CORE
  GH -.->|"defaults for every repository"| CORE
  style GH stroke-width:4px
```

| Repository | What it is |
|---|---|
| [**Securenetes**](https://github.com/Ideolect/Securenetes) | the open core: one static Go binary, Apache-2.0. Start here |
| [securenetes-packs](https://github.com/Ideolect/securenetes-packs) | new attack tools, techniques, heals and scanner adapters as YAML, checked by the core's own gates |
| [securenetes-bench](https://github.com/Ideolect/securenetes-bench) | real targets with proven bugs and answer keys: the scoreboard Securenetes is measured on |
| [securenetes-siem](https://github.com/Ideolect/securenetes-siem) | content for Sentinel, Splunk and Elastic, reading Securenetes' OCSF events |
| [securenetes-guard](https://github.com/Ideolect/securenetes-guard) | a browser guard that keeps sensitive data out of AI tools; the text never leaves the browser |
| **.github** (this) | organisation defaults for every repository |
| securenetes-enterprise · securenetes-ops · Ideolect-Starategy | internal: the hosted server, deploy config, and strategy |

## 🧪 Build and check

```sh
bash tools/check-mark.sh       # every file carries the Ideolect mark (the only CI job; exits 0 on main)
```

## 🤖 For AI agents and contributors

- A change here reaches every repository that has no file of its own, so keep each file short, general and true for
  all of them; anything specific to one product belongs in that product's repository.
- Every file carries the Ideolect · Securenetes header; no secrets, keys or personal data, ever.
- Read the core's [`CLAUDE.md`](https://github.com/Ideolect/Securenetes/blob/main/CLAUDE.md) and
  [`docs/REPOS.md`](https://github.com/Ideolect/Securenetes/blob/main/docs/REPOS.md) before changing the profile.

---
<sub>Ideolect · Securenetes</sub>
