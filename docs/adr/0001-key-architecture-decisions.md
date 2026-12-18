# ADR 0001: Key architecture decisions

- Status: Accepted
- Date: 18 December 2026
- Scope: records decisions that are already present in the code, the tests and the CI of this repository on this date. It does not propose anything new.

## Context

Fast, AI-assisted delivery can ship secrets, personal data or weak web-security settings. A gate must run in CI, stay simple to review and never leak what it finds.

## Decisions

1. **One standard-library Python file.** `guard/scanner.py` has no third-party dependencies, so it can run in any CI job.
2. **Report only.** The scanner never modifies files and never prints a matched value, only the rule, file and line. It exits 1 on findings, 2 when the target does not exist, and 0 otherwise.
3. **Rules.** Secret formats (Google, Anthropic, OpenAI, GitHub, AWS keys and private-key headers); e-mail addresses outside `example.com`, `example.org` and `users.noreply.github.com`; Brazilian CPF numbers; dynamic code evaluation in `.js`, `.jsx`, `.mjs`, `.cjs`, `.ts`, `.tsx`, `.py`, `.html` and `.htm` files; and for HTML, a missing or unsafe CSP meta tag and external scripts without Subresource Integrity.
4. **Validate CPF by check digits.** A matching pattern alone is not enough, and numbers made of one repeated digit are rejected. This reduces false positives (`test_cpf_checksum`).
5. **Accept reviewed findings explicitly.** `guard:allow` on the same line accepts one finding, and `--allow-email` accepts a named address. Nothing is ignored silently.
6. **Bound the scan.** It skips `.git`, `__pycache__`, `node_modules`, `.venv`, `.wrangler` and `dist`, `package-lock.json`, symlinks and files containing a NUL byte (binary and UTF-16). Files over 2,000,000 bytes are reported as `FILE_TOO_LARGE_TO_SCAN`.
7. **The tool gates itself.** CI scans the repository and `samples/` after the unit tests, on Linux, macOS and Windows with Python 3.13 and 3.14.
8. **CSP is read from the meta tag only.** Server headers are outside the scanner. `samples/_headers` shows headers to deploy.

## Consequences

- Fast and auditable, but pattern-based: it reduces risk and does not prove a build safe.
- A compressed binary without NUL bytes (some PDFs) can give a coincidental match that cannot be accepted inline.
