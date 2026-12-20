# Contributing to Boylenet Labs

Start in the project repository that owns the code. Follow its build, quick-start (`docs/QUICKSTART.md`), and testing instructions. For a new interface, shared template change, or change to default behavior, open an issue to discuss the tradeoffs first.

## Workflow

1. Make a focused change on a descriptive branch (`feat/...`, `fix/...`, `docs/...`, `chore/...`). Keep unrelated cleanup separate.
2. Include a test or validation check covering the changed behavior. For a fix, explain how to reproduce the original failure (RED) before the fix (GREEN).
3. Run local verification before opening a pull request:
   - `python3 scripts/verify_benchmarks.py --check-yaml`
   - `python3 scripts/verify_benchmarks.py --self-test`
4. List exact commands, results, and any skipped checks in your pull request description.
5. For performance work, follow [`BENCHMARK_METHODOLOGY.md`](BENCHMARK_METHODOLOGY.md). Use binary `GiB`/`MiB` units, separate on-package power telemetry from wall-meter watts, preserve negative/skipped results, and label untested hardware explicitly.

## OPSEC & Commit Hygiene

- Commit using a GitHub noreply email address.
- Never commit credentials, API tokens, RFC 1918 private IPv4 addresses, internal hostnames, MAC addresses, personal home directory paths, or absolute symlinks.
- Verify YAML forms (`.github/ISSUE_TEMPLATE/*.yml`, `.github/workflows/*.yml`) parse cleanly with `yaml.safe_load`.

## Transparent AI-Assisted Development

Contributors are responsible for every line, claim, and test result they submit. Clearly disclose material AI assistance in the pull request template, distinguish automated test runs from human review or hardware verification, and follow upstream project rules when submitting external patches. See [`AI_ASSISTED_DEVELOPMENT.md`](AI_ASSISTED_DEVELOPMENT.md) and [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).
