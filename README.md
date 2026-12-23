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

## How it works

| File | Where GitHub shows it |
|---|---|
| [`profile/README.md`](profile/README.md) | the public page at [github.com/Ideolect](https://github.com/Ideolect) |
| [`SECURITY.md`](SECURITY.md) | "Report a vulnerability" on every repository: private reporting, never a public issue |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | the "Contributing" link on issues and pull requests |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | the "Code of conduct" link in every repository |
| [`SUPPORT.md`](SUPPORT.md) | the "Support" link: where to ask for help |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | the bug and feature forms |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | the body every new pull request starts with |

`ideolect-all.code-workspace` and `.devcontainer/` open the Ideolect repositories side by side, in VS Code or a
Codespace.

## Check before a pull request

```sh
bash tools/check-mark.sh       # every file carries the Ideolect mark (CI)
```

## Contributing

- A change here reaches every repository that has no file of its own, so keep each file short, general and true for
  all of them. Anything specific to one product belongs in that product's repository.
- Every file carries the Ideolect · Securenetes header. No secrets, keys or personal data, ever.
- Read the core's [`CLAUDE.md`](https://github.com/Ideolect/Securenetes/blob/main/CLAUDE.md) and
  [`docs/REPOS.md`](https://github.com/Ideolect/Securenetes/blob/main/docs/REPOS.md) before changing the profile.

## Licence and contact

Apache License 2.0, see [LICENSE](LICENSE). [Ideolect](https://github.com/Ideolect) ·
[mhdali@storive.in](mailto:mhdali@storive.in)

---
<sub>Ideolect · Securenetes</sub>
