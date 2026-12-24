# AI-Native Deploy Guard

**Documents, English · Português · Français:** [Project brief](ai-native-deploy-guard-dec-2026.pdf) · [User manual](docs/ai-native-deploy-guard-manual-dec-2026.pdf) · [Quick guide](docs/ai-native-deploy-guard-quick-guide-dec-2026.pdf)

**A dependency-free pre-deployment gate that fails the build when it finds secrets, personal data or weak web-security settings. Python, GitHub Actions.**

[![CI](https://github.com/lucianodias-eng-suncode/ai-native-deploy-guard/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/lucianodias-eng-suncode/ai-native-deploy-guard/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) ![python](https://img.shields.io/badge/python-%E2%89%A53.11-3776ab) ![dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)

Part of the [engineering portfolio index](https://github.com/lucianodias-eng-suncode/suncode-portfolio). This repository is self-contained. Tested in CI on Linux, macOS and Windows, on Python 3.13 and 3.14.

> Quick guide: [Markdown](docs/ai-native-deploy-guard-overview.md)

**User guide:** [English](docs/USER-GUIDE.md)

## Overview

- **Problem:** fast, automated delivery makes it easy to ship an API key, an e-mail address or a Brazilian CPF in a build, or to deploy a page without a Content Security Policy.
- **Solution:** a scanner that runs in CI and exits with an error when a rule matches, so the deploy does not proceed.
- **Evidence, not claims:** the gate scans its own repository in CI, and a `samples/` build shows the web-hardening checks. CPF numbers are validated by check digit, not only by pattern.

## Architecture and stack

Pure Python standard library: `guard/scanner.py` walks text files, applies line rules (secrets, e-mail, CPF, dynamic `eval`) and HTML rules (CSP meta tag, external scripts without Subresource Integrity).

```mermaid
flowchart LR
  P["Push or pull request"] --> G["GitHub Actions"]
  G --> S["guard/scanner.py"]
  S -->|findings| X["Build fails"]
  S -->|clean| D["Deploy may proceed"]
```

## Local Quick Demo

**Project type:** a command-line tool (no website, no server). One command scans the bundled sample build, which is already hardened:

```bash
python3 -m guard.scanner samples
```

Expected output, with exit code 0:

```text
PASS: no findings from the enabled rules.
```

When a rule matches, the output lists `[RULE] file:line` for each finding (never the matched value), ends with `BLOCKED: N finding(s).` and the exit code is 1, which fails a CI job. Requires Python 3.11+.

## Run and verify locally

Requires Python 3.11+. No API keys or cloud account needed.

```bash
git clone https://github.com/lucianodias-eng-suncode/ai-native-deploy-guard && cd ai-native-deploy-guard
python3 -m unittest discover -s tests -t .
python3 -m guard.scanner samples            # the sample build
python3 -m guard.scanner path/to/build      # your own build
```

| Claim | Evidence |
|---|---|
| Secrets are caught in dotfiles | [`tests/test_scanner.py`](tests/test_scanner.py): `test_secret_in_dotenv` |
| CPF is checksum-validated | same file: `test_cpf_checksum` |
| The gate checks its own repository | [`.github/workflows/ci.yml`](.github/workflows/ci.yml): last steps |

## Rules

| Area | Checks |
|---|---|
| Secrets | Cloud, model-provider, GitHub and AWS key formats, private keys (all text files, including `.env`) |
| Personal data (LGPD/GDPR) | e-mail addresses, Brazilian CPF with check-digit validation |
| Code | dynamic `eval` |
| Web | missing or unsafe CSP meta tag, external scripts without Subresource Integrity |

Reviewed false positives are accepted with `guard:allow` on the same line, or `--allow-email`.

Reviewed false positives are accepted with `guard:allow` on the same line, or `--allow-email`.

## Security and governance

The scanner only reads files: it does not rewrite them, strip metadata or set HTTP headers (see `samples/_headers` for headers to deploy). Keep GitHub secret scanning enabled as a second layer.

## Limits

Pattern-based: it reduces risk and does not prove a build safe. Binary and UTF-16 files are skipped. The CSP check reads the `<meta>` tag, not server headers. Requires Python 3.11+. It does not rewrite files, strip metadata or set HTTP headers (see `samples/_headers` for headers to deploy).

## Demo and next steps

- **Live demo:** none. It is a command-line tool; `python3 -m guard.scanner samples` is the demonstration.
- **Not implemented yet:** reading HTTP security headers from a deployed site (today only the `<meta>` CSP tag is checked), scanning binary and UTF-16 files.

## Project documentation

- [Architecture decisions](docs/adr/0001-key-architecture-decisions.md)
- [Contributing](CONTRIBUTING.md) and [Code of Conduct](CODE_OF_CONDUCT.md)
- [Security policy](SECURITY.md)

## Contact

contact@digitalprojects.dev <!-- guard:allow -->
