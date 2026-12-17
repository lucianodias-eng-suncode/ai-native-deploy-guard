# AI-Native Deploy Guard

[![CI](https://github.com/lucianodias-eng-suncode/ai-native-deploy-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/lucianodias-eng-suncode/ai-native-deploy-guard/actions/workflows/ci.yml)

Part of the [engineering portfolio index](https://github.com/lucianodias-eng-suncode/suncode-portfolio). This repository is self-contained.

A dependency-free **pre-deployment gate** for fast, AI-assisted delivery: it blocks the build when it finds secrets, personal data or weak web-security settings.

Tested in CI on Linux, macOS and Windows.

## Verify in two minutes

```bash
git clone https://github.com/lucianodias-eng-suncode/ai-native-deploy-guard && cd ai-native-deploy-guard
python3 -m unittest discover -s tests -t . && python3 -m guard.scanner samples
```

No API keys or cloud account needed.

| Claim | Evidence |
|---|---|
| Secrets are caught in dotfiles | [`tests/test_scanner.py`](tests/test_scanner.py): `test_secret_in_dotenv` |
| CPF is checksum-validated | same file: `test_cpf_checksum` |
| The gate checks its own repository | [`.github/workflows/ci.yml`](.github/workflows/ci.yml): last step |

```mermaid
flowchart LR
  P["Push or pull request"] --> G["GitHub Actions"]
  G --> S["guard/scanner.py"]
  S -->|findings| X["Build fails"]
  S -->|clean| D["Deploy may proceed"]
```

## Run it

```bash
python3 -m guard.scanner path/to/build
python3 -m unittest discover -s tests -t .
```

## Rules

| Area | Checks |
|---|---|
| Secrets | Google, OpenAI, Anthropic, GitHub and AWS key formats, private keys (all text files, including `.env`) |
| Personal data (LGPD/GDPR) | e-mail addresses, Brazilian CPF with check-digit validation |
| Code | dynamic `eval` |
| Web | missing or unsafe CSP meta tag, external scripts without Subresource Integrity |

Reviewed false positives are accepted with `guard:allow` on the same line, or `--allow-email`.

## Limits

Pattern-based: it reduces risk and does not prove a build safe. Binary and UTF-16 files are skipped. The CSP check reads the `<meta>` tag, not server headers. Requires Python 3.11+. It does not rewrite files, strip metadata or set HTTP headers (see `samples/_headers` for headers to deploy). Keep GitHub secret scanning enabled as a second layer.

## Contact

contact@digitalprojects.dev <!-- guard:allow -->
