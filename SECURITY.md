# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for security vulnerabilities.

Report privately via one of:

- GitHub's [private vulnerability reporting](https://github.com/loopdoop/skl/security/advisories/new) on this repository, or
- email **security@useskl.com**

Include the affected version (`skl --version`), your OS/arch, and steps to
reproduce. We aim to acknowledge reports within a few business days.

## Supported versions

Only the **latest** released version receives security fixes. Always install the
most recent release before reporting.

## Verifying releases

Every release includes a `checksums.txt` (sha256) covering all assets. The
`curl | sh` installer verifies the checksum automatically; for manual downloads,
verify with `shasum -a 256 -c checksums.txt --ignore-missing`.
