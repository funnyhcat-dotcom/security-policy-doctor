# security-policy-doctor

[![CI](https://github.com/funnyhcat-dotcom/security-policy-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/funnyhcat-dotcom/security-policy-doctor/actions/workflows/ci.yml)
[![runtime](https://img.shields.io/badge/runtime-node%2018%2B-brightgreen)](https://nodejs.org/)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

`security-policy-doctor` is a zero-dependency CLI that audits `SECURITY.md` files for responsible disclosure readiness.

It checks for:

- supported versions / releases
- private vulnerability reporting path
- clear “do not open public issues” guidance
- response expectations / timeline / SLA
- in-scope and out-of-scope guidance
- safe harbor / good-faith language
- credit/disclosure language
- valid security contact hints
- strict-mode PGP/encrypted reporting, CVE/GHSA handling, severity triage, and bounty clarity

## Quick start

```bash
npx security-policy-doctor SECURITY.md --profile strict --fail-on-warning
```

## CLI

```text
security-policy-doctor <SECURITY.md> [options]

Options:
  --profile <basic|strict>       Audit profile (default: basic)
  --format <text|json|markdown>  Output format (default: text)
  --fail-on-error                Exit non-zero when errors are found
  --fail-on-warning              Exit non-zero on warnings or errors
```

## Why people use it

A clear security policy tells researchers how to report vulnerabilities safely. A weak policy can accidentally push sensitive reports into public issues or leave reporters guessing about scope and response timelines.

## Exit codes

- `0`: audit completed and passed selected failure mode
- `1`: audit completed but failed `--fail-on-error` or `--fail-on-warning`
- `2`: invalid CLI usage or unreadable file
