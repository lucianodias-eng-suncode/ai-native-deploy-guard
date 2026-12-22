# Contributing

Thank you for looking at this project. It is small on purpose, so changes are reviewed against the existing tests and the limits written in the README.

## Run the tests locally

Requires Python 3.11 or newer (CI runs 3.13 and 3.14).

```bash
python3 -m unittest discover -s tests -t .
python3 -m guard.scanner .         # the repository gates itself
python3 -m guard.scanner samples   # the sample build must pass
```

CI runs the tests and both scans on Linux, macOS and Windows.

## Commits

- One logical change per commit, in English.
- A short imperative subject, no prefixes, as in the history (for example "Add contact address to README").
- Never commit secrets, personal data or generated binaries other than the documented ones.

## Pull requests

- Target `main`. CI must be green on all operating systems.
- Behaviour changes come with a test; a changed limit comes with a README change.
- The scanner uses the Python standard library only; do not add third-party packages.
- Security issues: do not open a PR or an issue; follow [SECURITY.md](SECURITY.md).
- The maintainer merges with a signed commit, so contributors do not need to sign theirs.

## Conduct

By taking part you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## Findings that are intentional here

This repository gates itself in CI (`python -m guard.scanner .`), so every accepted finding must be explicit:

- The public contact address `contact@digitalprojects.dev` appears on lines marked with `guard:allow` (the mark is an HTML comment in Markdown files).
- Test data lives in `tests/` and in `samples/`. Use `example.com` addresses and never real personal data. A line that must contain a flagged pattern gets `guard:allow`, with a reason in the PR.
- A compressed binary without NUL bytes (some PDFs) can give a coincidental match, and `guard:allow` cannot be written inside it. Keep such files out of the gated tree or review the match by hand.
