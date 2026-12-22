# Security

## Reporting a vulnerability

Report it privately to contact@digitalprojects.dev <!-- guard:allow -->. Please include the steps to reproduce, the affected commit and the impact you see. Do not open a public issue first. Reports are answered in good faith. There is no bug bounty program.

## Supported versions

Only the latest commit on `main` is maintained. There are no tagged releases.

## Scope

In scope: The scanner in `guard/scanner.py` and its rules. A rule that misses a case it documents (for example a supported key format, a CPF with valid check digits, an unsafe CSP meta tag) is a valid report.

Out of scope (documented limits, not vulnerabilities):

- Patterns outside the documented rules, server-side headers, and binary or UTF-16 files: the README lists these as limits.
- The scanner is pattern-based. It reduces risk and does not prove a build safe.

## Design

The scanner only reads files. It never modifies them and never prints a matched value, only the rule name, file and line. It has no third-party dependencies.
