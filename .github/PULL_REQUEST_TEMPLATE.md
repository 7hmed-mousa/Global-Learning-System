## Summary

<!-- Describe what this PR changes and why. -->

## Type of Change

- [ ] Bug fix
- [ ] Security / validator / installer hardening
- [ ] New or updated skill, template, or prompt
- [ ] Documentation / repository hygiene

## Verification Checklist

- [ ] `python -B scripts/validate_package.py --root . --strict-release` passes with `errors=0, warnings=0`
- [ ] `python -B scripts/test_validate_package.py` passes with `exit=0`
- [ ] Applicable installer tests pass (`scripts/test_installer.ps1` and/or `scripts/test_installer.sh`)
- [ ] Zero PII, personal paths, secrets, `.env`, `.bak.*`, or `.gls-pii-patterns.json` files included
- [ ] Layer 1 (`plugins/*/rules/AGENTS.md`) combined size stays `< 5,000 B`
- [ ] All added or removed tracked files are registered in [MANIFEST.md](../MANIFEST.md)
- [ ] Any `*.sh` changes preserve LF-only line endings (no CR `0x0D` bytes)

## Evidence / Test Output

<!-- Paste exact commands, pass/fail/skip counts, and exit codes. -->
