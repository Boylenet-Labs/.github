# Quick Start — Boylenet Labs `.github`

This repository holds the Boylenet Labs organization profile (`profile/README.md`), engineering charter, methodology documents, and shared GitHub community health templates.

## Prerequisites

- Python `>= 3.10` with `PyYAML` (required for `scripts/verify_benchmarks.py`, since `CHECK_YAML_DEFAULT=True`).

## Local Validation

```bash
git clone https://github.com/Boylenet-Labs/.github.git
cd .github

# Verify self-tests, YAML forms, CITATION.cff metadata, binary unit hygiene, and OPSEC scan
python3 scripts/verify_benchmarks.py --self-test
python3 scripts/verify_benchmarks.py --check-yaml
```

## Key Documents

- [`profile/README.md`](../profile/README.md) — Organization profile, flagship portfolio table, systems stack diagram, and upstream contributions.
- [`BENCHMARK_METHODOLOGY.md`](../BENCHMARK_METHODOLOGY.md) — Required design, binary unit, power-meter labeling, and receipt standards.
- [`AI_ASSISTED_DEVELOPMENT.md`](../AI_ASSISTED_DEVELOPMENT.md) — Transparent AI-assistance disclosure expectations.
- [`CONTRIBUTING.md`](../CONTRIBUTING.md) & [`SECURITY.md`](../SECURITY.md) — Contribution workflow and private vulnerability reporting.
