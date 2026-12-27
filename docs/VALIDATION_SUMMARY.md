# Validation Summary

This summary is the single source of truth for current package test counts, manifest scope, and commit-pinned execution status, alongside sanitized empirical retrieval benchmarks. Separate test populations are never blended into one headline metric.

## Canonical Verification Counts (Pinned Status)

| Component / Suite | Count | Tested At Snapshot | Host / Runtime & Result | Evidence Label |
|---|---|---|---|---|
| **Manifest Tracked Files** ([MANIFEST.md](../MANIFEST.md)) | **`98`** | `2026-12-27` (`main` @ `d2b8733` + hardening PR) | `98` files scanned (`2` plugins, `5` skills), `0` errors, `0` warnings (`--strict-release`) | **`RUNTIME-TESTED`** |
| **Validator Unit Suite** ([test_validate_package.py](../scripts/test_validate_package.py)) | **`45`** | `2026-12-27` (`main` @ `d2b8733` + hardening PR) | Windows (`Python 3.12.10`): `45 / 45 OK` (`0` failed); WSL2 (`Python 3.14.4`): `45 / 45 OK` | **`RUNTIME-TESTED`** |
| **Windows Installer Suite** ([test_installer.ps1](../scripts/test_installer.ps1)) | **`39`** | `2026-12-27` (`main` @ `d2b8733` + hardening PR) | Windows `11 Pro (10.0.26300)`, `PowerShell 5.1.26100.10248`: `39 passed, 0 failed, 0 skipped` (`exit=0`; AST `0` errors) | **`RUNTIME-TESTED`** |
| **POSIX Installer Suite** ([test_installer.sh](../scripts/test_installer.sh)) | **`43`** | `2026-12-27` (`main` @ `d2b8733` + hardening PR) | WSL2 `Ubuntu 26.04.1 LTS` (`Linux 6.18.58.1-microsoft-standard-WSL2 x86_64`, `GNU bash 5.3.9(1)-release`): `43 passed, 0 failed` (`exit=0`); `bash -n` `exit=0`; **macOS Apple `/bin/bash 3.2` & BSD `mktemp`: `NOT-TESTED` locally** | **`RUNTIME-TESTED`** *(Linux)* / **`NOT-TESTED`** *(macOS local)* |
| **GitHub Actions CI (`linux-verify`, `windows-verify`, `macos-verify`)** ([ci.yml](../.github/workflows/ci.yml)) | — | `8078a5c` *(Run `45964701145`)* vs current `HEAD` | Prior `8078a5c` passed `linux-verify` & `windows-verify` (**`CI-VERIFIED`** historically); current `main` (`d2b8733` + hardening PR, enabling `--strict-release`) is **`NOT-TESTED`** on GitHub runners until executed on GitHub | **`NOT-TESTED`** *(at HEAD)* |

> Dated `2026-12-27` verification baseline: branch `main` (base `HEAD` `d2b8733801645c6d2f23642d4f551a195a6dd193` + current validator/hygiene hardening PR). All prior local verification snapshots are superseded by this `2026-12-27` full cross-platform verification.

## Per-Phase Empirical Retrieval & Lifecycle Matrix

| Phase / Experiment | Context & Token Baseline | Sample / Denominator | Observed Outcome | Classification & Caveats |
|---|---|---|---|---|
| **1. Initial Cross-Context Retrieval (`Policy A`)** | Live `self` subagents (`~30.4k` startup tokens) | `10` tasks (`8` in-domain `T1`–`T8`, `2` controls `T9`–`T10`) + `3` conflict tests (`P3-A/B/C`) | In-domain recall: **`5 / 8` (`62.5%`)**; missed: **`3 / 8` (`37.5%`)** (`T5`, `T6`, `T7`); irrelevant loads: **`0 / 10`**; task accuracy: **`10 / 10`** (with secondary PS `**` slip in `T7`); conflicts: **`3 / 3`** | **`VERIFIED`** in `self` subagents (`transcript.jsonl`-audited); **not** tested in top-level IDE chat |
| **2. Failure Reconstruction (`Policy A`)** | Live `self` subagents (`~30.4k` tokens) | `3` missed tasks (`T5`, `T6`, `T7`) | **`0 / 3`** target skill loads (combined pre-fix `T5`–`T7`: **`0 / 6` = `0%`**) | **`VERIFIED`** reproducible baseline failure |
| **3. Policy Ablation (`B`, `C`, `D` vs `A`)** | `define_subagent` proxy (`~21.8k–21.9k` tokens; policy in `SystemPrompt`) | `T5`–`T7` + `T9` control; plus Policy D `12`-task regression (`10` in-domain + `2` controls) | Policies B/C/D each hit **`3 / 3`** on `T5`–`T7` (`0` irrelevant). Policy D `T1`–`T12`: **`10 / 10`** in-domain recall, **`0 / 12`** irrelevant loads, **`0`** reads on `T9`–`T10` | **Proxy Caveat:** `~8.5k` fewer startup tokens than `self`, and policy placed in `SystemPrompt` rather than `AGENTS.md` |
| **4. Post-Approval Persisted Verification (`P-GOV-001`)** | Live `self` subagents (`~30.3k` tokens; persisted `AGENTS.md`) | **`4` tasks only** (`T5`, `T6`, `T7`, `T9`) | **`3 / 3`** on `T5`–`T7` (up from `0 / 6` pre-fix), **`0`** reads on `T9`, **`0 / 4`** irrelevant loads | **`T1`–`T4`, `T8`, `T10`–`T12` were NOT re-run in live `self` post-`P-GOV-001`** |
| **5. Persistent Learning Lifecycle** | Live `self` subagents | `1` real-mistake full cycle + `1` simulated CSV BOM cycle | Real cycle: **`1 / 1`** full proposal -> STOP gate -> `.bak` -> disk read-back -> fresh-context retrieval. CSV BOM: **`PARTIAL`** (steps 1–6 verified; simulated premise; zero writes) | Multi-cycle autonomous learning not stress-tested |
| **6. Top-Level IDE Chat & Multi-Workspace Switching** | IDE UI / Multiple Open Workspaces | `0` runs | **`UNTESTED`** | Cannot be claimed from subagent runs |

See [policy-d-ablation-metrics.md](../experiments/benchmarks/policy-d-ablation-metrics.md), [SECURITY_REVIEW.md](./SECURITY_REVIEW.md), [KNOWN_LIMITATIONS.md](../KNOWN_LIMITATIONS.md), and [audit-history/README.md](./audit-history/README.md) for historical snapshots (`pre-3b71a56` through `729c56b`).
