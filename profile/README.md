# Boylenet Labs

**Reproducible systems engineering for heterogeneous compute, power-aware scheduling, and honest measurement.**

*How much useful, verifiable computation can we extract from hardware people already own?*

![Boylenet-Labs Ecosystem Architecture](../assets/boylenet_ecosystem_architecture.svg)

> **Public Release Note (25 Dec 2026):** `Boylenet-Labs` publishes **18 live public repositories**, anchored by a **13-repository core & Quad-`BOARD` ecosystem catalog** — **7 core standalone repositories** exposing the live `boylenet.ecosystem.v1` contract plus **6 newly published 25 Dec 2026 releases** (`boylenet-ecosystem`, `flight-recorder`, `thermal-digital-twin`, `showcase-kit`, `frontier-50`, and `silicon-research`) — alongside **5 supporting research, security, and organization repositories**. Every repository runs standalone with zero mandatory sibling installs. Only `observatory` remains forthcoming / planned and is not yet a live GitHub repository. For the zero-network interactive architecture and Draft 2020-12 schema tour, see [`Boylenet-Labs/showcase-kit`](https://github.com/Boylenet-Labs/showcase-kit).

---

## Architectural Principles

1. **Standalone-First, Optionally Composable** — Every tool installs, tests, and executes independently with zero mandatory sibling repositories and zero circular dependencies. Cross-project integration runs through [`Boylenet-Labs/boylenet-ecosystem`](https://github.com/Boylenet-Labs/boylenet-ecosystem) via optional `importlib.metadata` entry points in group `boylenet.ecosystem.v1` or local JSON manifest directories (`ecosystem/capability.v1.json`). Missing peers resolve cleanly to `COULD_NOT_LOOK` without crashing or inventing data.
2. **Simulation-Only Safety Boundaries** — Control-plane, electrical-graph, thermal modeling, and analytical catalog tooling enforce offline safety boundaries at schema/contract validation time: [`Boylenet-Labs/grid`](https://github.com/Boylenet-Labs/grid) enforces `execution_mode = "simulation_only"` (blocking `network_egress`, `live_hardware_mutation`, `subprocess_execution`, live broker integration, and enforced relay hooks); [`Boylenet-Labs/thermal-digital-twin`](https://github.com/Boylenet-Labs/thermal-digital-twin) labels all simulated outputs `SIMULATED_OFFLINE_NO_LIVE_CLEARANCE` with an immutable `85.0 °C` stop ceiling; [`Boylenet-Labs/frontier-50`](https://github.com/Boylenet-Labs/frontier-50) executes strictly deterministic `OFFLINE_ANALYTICAL` / `SIMULATION_ONLY` models over synthetic fixtures.
3. **Reproducible, Strict Receipts** — Measurements and audit artifacts serialize as strict RFC 8259 JSON (rejecting duplicate keys, `NaN`, `Infinity`, and excess nesting) with canonical SHA-256 digests compatible with RFC 8785 float normalization. Current `v1` and legacy `v0` formats remain distinguishable via explicit `legacy_adapted` markers.
4. **Zero-Mock Telemetry & Honest Disconfirmations** — Silicon counters (`rapl_pkg`, `rapl_psys`, `nvml_board`) always carry `includes_wall_overhead: false`; wall meters (`wall_ups`, `pdu_outlet`, `redfish_psu`, `external_wall_meter`) carry `includes_wall_overhead: true`. Contract validators fail closed on mismatches, stale timestamps, thermal throttling masked as `ok`, or IEC binary (`MiB / 1024`) vs. decimal slips — and non-confirmed or disconfirmed outcomes stay published intact alongside positive results.
5. **Fail-Closed OPSEC by Construction** — Sanitization gates run both before emission and on verification: zero RFC 1918 / RFC 6598 / loopback / link-local addresses, zero user home paths, zero MACs or serial/service tags, zero secrets, and zero live telemetry exposure in public artifacts.

---

## Project Portfolio

### Core 7 Ecosystem Repositories (`boylenet.ecosystem.v1` Contract Live)

All 7 core repositories ship live `boylenet.ecosystem.v1` discovery metadata — 5 via `importlib.metadata` entry points in `pyproject.toml` and 2 via `ecosystem/capability.v1.json` manifests — while remaining 100% standalone.

| Repository | Package / ID | Discovery | Role | License | Scope & Verified Artifacts |
| --- | --- | --- | --- | --- | --- |
| [`Boylenet-Labs/atlas`](https://github.com/Boylenet-Labs/atlas) | `boylenet-atlas` | `entry_point` | Topology & capability manifests | Apache-2.0 | Read-only hardware probing (`cpu_numa`, `accelerators`, `fabric_links`), `atlas.v1` validation, 5-tier SHA-256 fingerprinting (`hardware_fp`, `firmware_fp`, `software_fp`, `topology_fp`, `roofline_fp` + `cluster_topology_fp`), `atlas diff` drift detection, NFD/DRA preview export, and mandatory OPSEC sanitization. |
| [`Boylenet-Labs/bench`](https://github.com/Boylenet-Labs/bench) | `boylenet-bench` | `entry_point` | Reproducibility & stats verifier | Apache-2.0 | Zero-dependency Python 3.12+ library and CLI (`boylenet-bench/v1`). Strict receipt validation, IEC binary unit checks, paired Wilcoxon signed-rank / Mann-Whitney U, seeded bootstrap 95% CIs, Holm-Bonferroni `p_holm`, 4-state operating-region verdicts, README-vs-receipt drift checks, Replay v0.1, 13-class OPSEC gate, leaf adapters, and BMF export. |
| [`Boylenet-Labs/grid`](https://github.com/Boylenet-Labs/grid) | `boylenet-grid` | `entry_point` | Power-aware admission simulator | Apache-2.0 | Strictly `simulation_only` electrical-graph DAG solver (`grid_policy.schema.json`, `schema_version: "1.0.0"`). Models NEC 80% continuous branch limits (`1,440 W` / `1,920 W` / `2,880 W` at `120 V` single-phase), provenance safety multipliers (`1.00x` wall UPS to `1.30x` RAPL package), freshness/stale-storm/frozen-gauge guards, `ALLOW`/`DEFER`/`DENY` admission, and `P0`-protected deterministic shedding. |
| [`Boylenet-Labs/fabric`](https://github.com/Boylenet-Labs/fabric) | `boylenet-fabric` | `entry_point` | Disaggregated KV-cache serving | Apache-2.0 | Dual Tesla T4 codec A/B and operating-region study (`fabric.dual_t4_gpu_codec_ab.v1`): locked pre-registered primary hypothesis family (`m = 4`, cap `<= 8`, power-cliff guard), `256 MiB` wire cap, and `15 + 15 min` `1 Hz` sustained-load replay template. *V2.1 article bundle stays fail-closed until merged receipts populate all placeholders.* |
| [`Boylenet-Labs/multipath`](https://github.com/Boylenet-Labs/multipath) | `boylenet-multipath` | `ecosystem/capability.v1.json` | Debug-port & MPTCP networking | `GPL-2.0-only` | Companion to `Boylenet-Labs/usbc-net`: in-kernel USB-C `xhci_dbc` networking reaching `4.4 Gbps` bidirectional, heterogeneous MPTCP reaching `4.322 Gbps` combined, and the preserved immutable `0.002 Gbps` BLEST stall negative control receipt (`boylenet.multipath.physical_active_active.v1`). |
| [`Boylenet-Labs/triad`](https://github.com/Boylenet-Labs/triad) | `boylenet-triad` | `entry_point` | Single-package heterogeneous concurrency | Apache-2.0 | Intel Core Ultra 5 235T (`35 W` TDP class) concurrent CPU + integrated Arc Vulkan GPU + NPU 3720 study: `3 × 32.0 s` NTP-aligned 3-node counterbalanced runs, on-package RAPL (`pkg`/`psys`, explicitly non-wall), and two reproduced OpenVINO numerical correctness findings (FP32 `cos_min >= 0.999996` vs. QDQ INT8 `cos_vs_cpu_fp32_pooled = 0.987687`). |
| [`Boylenet-Labs/turing`](https://github.com/Boylenet-Labs/turing) | `boylenet-turing` | `ecosystem/capability.v1.json` | Legacy GPU (`sm_75`) acceleration | Apache-2.0 | Turing `sm_75` ceiling and kernel study across 52 strict JSON receipts + 1 PCIe offload text receipt (53 total, 9 charts): FlashAttention-Turing attribution, 72-shape `ExLlamaV3` `hgemm_f16acc` crossover, Humming precision ladder, static SageAttention `NO-GO` roofline, 4-engine serving matrix, and codec trade-offs. |

### Newly Published Quad-`BOARD` Releases (25 Dec 2026 — 6 Live Public Repositories)

| Repository | Package | Role | License | Scope & Key Guarantees |
| --- | --- | --- | --- | --- |
| [`Boylenet-Labs/boylenet-ecosystem`](https://github.com/Boylenet-Labs/boylenet-ecosystem) | `boylenet-ecosystem` | Unified contracts & conformance | MIT | Pure-stdlib Python 3.11+ contract and discovery layer bundling Draft 2020-12 schemas (`boylenet.ecosystem.capability.v1`, `boylenet.ecosystem.receipt.v1`), strict RFC 8259 JSON + RFC 8785 digesting, `simulation_only` safety enforcement, `v0`/`v1` adapters (`legacy_adapted = true`), optional `boylenet.ecosystem.v1` discovery (`COULD_NOT_LOOK` on missing peers), and CLI (`discover`, `validate`, `demo-pipeline`). |
| [`Boylenet-Labs/flight-recorder`](https://github.com/Boylenet-Labs/flight-recorder) | `bd-flight-recorder` | Telemetry timeline & replay | Apache-2.0 | Pure-stdlib Python 3.11+ forensic flight recorder that aligns irregular multi-track telemetry (thermals, fan PWM/RPM, RAPL, UPS, job spans, guard trips) onto a 1-second grid with explicit provenance (`measured` / `estimated` / `inferred` / `interpolated` / `missing` / `quarantined`), anomaly detectors (`MANUAL_PWM_FAN_LOCK`, `FROZEN_TELEMETRY_SENSOR`, `UPS_METER_LAG`, `KILL_SLA_BREACH`), terminal sparklines, diff CLI, and zero-network CSP-locked HTML scrubber. |
| [`Boylenet-Labs/thermal-digital-twin`](https://github.com/Boylenet-Labs/thermal-digital-twin) | `qbm-thermal-twin` | RC thermal digital twin | Apache-2.0 | Pure-stdlib 1-node & 2-node (CPU die + chassis heat-soak) lumped-capacitance RC thermal model calibrated via leak-free 8-fold LONO CV on sanitized QBM-1250 fleet telemetry (2-node RMSE `4.044 °C` vs. 1-node `7.512 °C`, `-46.2%`, `n = 267`). Strictly `SIMULATED_OFFLINE_NO_LIVE_CLEARANCE` (`live_mutations = 0`, immutable `85.0 °C` hardware stop ceiling), emitting strict JSON, engineering memo, and zero-network SVG HTML report. |
| [`Boylenet-Labs/showcase-kit`](https://github.com/Boylenet-Labs/showcase-kit) | *(static kit + gate)* | Interactive ecosystem showcase | Apache-2.0 | Zero-network ecosystem showcase featuring the dark/light SVG architecture diagram, interactive Draft 2020-12 schema walkthrough (`walkthrough/ecosystem_interactive_tour.html`), verbatim `grid_policy.schema.json` conformance tests, fail-closed OPSEC/XML/HTML/link verifier (`scripts/verify_opsec_gate.py`), and `SHA256SUMS.txt`. |
| [`Boylenet-Labs/frontier-50`](https://github.com/Boylenet-Labs/frontier-50) | `boylenet-frontier` | 50 deterministic prototypes | Apache-2.0 | 50 pure-stdlib offline-verifiable systems research modules (`f01`-`f50`) across 5 suites (silicon, power, net/storage, fleet/CI, observability) plus core integrator. RFC 6962 SHA-256 Merkle sealing, AST pure-stdlib audit, 2-pass determinism gate, optional `boylenet.ecosystem.v1` bridge, CLI, and CSP-locked HTML explorer (`OFFLINE_ANALYTICAL` / `SIMULATION_ONLY` over synthetic fixtures). |
| [`Boylenet-Labs/silicon-research`](https://github.com/Boylenet-Labs/silicon-research) | *(research bundles)* | Hardware & SM75 research | Apache-2.0 | 6 reproducible, OPSEC-scrubbed hardware/systems bundles: Turing `sm_75` FlashAttention 4-arm attribution & thermal forensics; Arrow Lake-S Triad + OpenVINO `2026.4.1` silent numerical bugs; `usbc_blest_v2` / MPTCP backlog livelock; **non-confirmed/disconfirmed 30-min Triad soak `H_D5_1`** (with Erratum R1); cloud Tesla T4 roofline/KV/specdec (`gamma = 5`); and fused Triton INT8/INT4 + Split-K 8-head MHA FlashDecoding (`7.57×–7.80×`, `-80.72%` board energy per attention-layer call). SHA-256 manifests and stdlib test suite included. |

### Supporting Research, Security & Organization Repositories (5 Live Public Repositories)

| Repository | Role | License | Scope |
| --- | --- | --- | --- |
| [`Boylenet-Labs/usbc-net`](https://github.com/Boylenet-Labs/usbc-net) | Direct host-to-host USB-C networking | `GPL-2.0-only` (microbench `MIT`) | In-kernel Linux `xhci_dbc` debug-port networking driver, XDP/socket tooling, CRC32C microbenchmarks, and 24-hour soak harnesses. |
| [`Boylenet-Labs/publications`](https://github.com/Boylenet-Labs/publications) | Research archive & receipts | Apache-2.0 | Reproducible systems research articles, immutable benchmark receipts, and verification suites. |
| [`Boylenet-Labs/security-showcase`](https://github.com/Boylenet-Labs/security-showcase) | Security controls & kernel RCA | MIT | Curated security controls, CI supply-chain provenance gates, and Linux kernel `xhci_dbc` transfer-ring root-cause analysis. |
| [`Boylenet-Labs/Boylenet-Labs.github.io`](https://github.com/Boylenet-Labs/Boylenet-Labs.github.io) | Benchmark explorer & site | Apache-2.0 | Static GitHub Pages site ([`boylenet-labs.github.io`](https://boylenet-labs.github.io/)) and interactive benchmark explorer for Boylenet Labs research. |
| [`Boylenet-Labs/.github`](https://github.com/Boylenet-Labs/.github) | Organization profile & methodology | Apache-2.0 | Organization landing profile, contribution guidelines, benchmark methodology, and security policy. |

### Forthcoming / Planned Module (Not Live Today)

> **Status:** The module below is a planned ecosystem component and is **not yet published as a live repository** under `Boylenet-Labs/`. All 18 live repositories above run standalone without it.

| Planned Module | Status | Planned License | Planned Role & Key Guarantees |
| --- | --- | --- | --- |
| `observatory` | Forthcoming / planned | Apache-2.0 | Offline, fail-closed delayed aggregate snapshot publisher (`boylenet.observatory.public_snapshot.v1`). Strict 14-field allowlist (`additionalProperties: false`), `>= 60 s` UTC bucket delay buffer (`max_depth=1442`), coarse bucketing (`5%` power, `250 W` envelope, `0.1 Gbps` fabric), explicit `SIMULATED` vs. `DELAYED_AGGREGATE` mode, entropy/base64 OPSEC screening, and fail-closed consumer verifier. |

---

## Quickstart Matrix

Every live repository runs locally in read-only, offline, or simulation-only mode with no external cluster required.

| Repository | Setup | Primary Check / Demo Command (from repo root) | Default Safety Posture |
| --- | --- | --- | --- |
| `atlas` | `python3 -m pip install -e ".[dev]"` | `atlas probe --local --sanitize --out local_node.json` | Read-only local inspection, fail-closed OPSEC sanitizer |
| `bench` | `python3 -m pip install -e ".[dev]"` | `boylenet-bench opsec-check --self-test && boylenet-bench drift-check --self-test` | Offline verifier, fail-closed on NaN / drift / leaks |
| `grid` | `python3 -m pip install -e .` | `grid admit --policy examples/policy_dual_circuit.json --telemetry examples/telemetry_normal.json --job examples/job_rust_compile.json --now-epoch 1766260800.0` | Strictly `simulation_only`, exit `0`/`75`/`1`/`2` |
| `fabric` | Template verification | `make crc32c && pytest -v && ruff check --no-cache .` | Fail-closed unpopulated placeholder gate |
| `multipath` | Bundle checksum check | `sha256sum -c benchmarks/receipts/SHA256SUMS && pytest -v` | Immutable negative control preserved |
| `triad` | Bundle checksum check | `sha256sum -c benchmarks/receipts/SHA256SUMS` | Pinned receipts + RAPL non-wall disclosure |
| `turing` | Bundle checksum check | `sha256sum -c benchmarks/receipts/SHA256SUMS && pytest -v` | 53 pinned receipts, standalone OPSEC test |
| `boylenet-ecosystem` | `python3 -m pip install -e .` | `boylenet-ecosystem demo-pipeline --json` | Pure stdlib, zero runtime deps, missing peers -> `COULD_NOT_LOOK` |
| `flight-recorder` | Pure stdlib (`PYTHONPATH=src`) | `PYTHONPATH=src python3 -m bd_flight_recorder validate --check-opsec fixtures/q74_20261225T0522Z_replay.json && sha256sum -c SHA256SUMS.txt` | Zero-network CSP-locked HTML, explicit provenance tags |
| `thermal-digital-twin` | Pure stdlib (`PYTHONPATH=src`) | `sha256sum -c SHA256SUMS.txt && PYTHONPATH=src python3 -m qbm_thermal_twin report --output-dir out/` | `SIMULATED_OFFLINE_NO_LIVE_CLEARANCE`, `85.0 °C` stop ceiling |
| `showcase-kit` | Pure stdlib verifier | `python3 scripts/verify_opsec_gate.py --strict . && pytest -p no:cacheprovider -q && sha256sum -c SHA256SUMS.txt` | Zero-network HTML/SVG, Draft 2020-12 schema checks |
| `frontier-50` | `python3 -m pip install -e .` | `boylenet-frontier verify-all --json && sha256sum -c SHA256SUMS.txt` | `OFFLINE_ANALYTICAL` / `SIMULATION_ONLY`, RFC 6962 Merkle |
| `silicon-research` | Pure stdlib verifier | `sha256sum -c SHA256SUMS.txt && PYTHONDONTWRITEBYTECODE=1 pytest -p no:cacheprovider -q` | Scrubbed receipts + preserved disconfirmations |

---

## Power & Measurement Conventions

| Meter Source | `provenance_class` | `includes_wall_overhead` | Grid Default Multiplier |
| --- | --- | --- | ---: |
| `wall_ups` | `wall` | `true` | `1.00x` |
| `pdu_outlet` / `redfish_psu` | `wall` | `true` | `1.02x` |
| `external_wall_meter` | `wall` | `true` | `1.00x` |
| `rapl_psys` | `silicon` | `false` | `1.15x` |
| `nvml_board` | `silicon` | `false` | `1.25x` |
| `rapl_pkg` | `silicon` | `false` | `1.30x` |
| `tdp_fallback` (grid only) | fallback | n/a | `1.00x` of declared TDP |

> Silicon counters (`rapl_pkg`, `rapl_psys`, `nvml_board`) exclude external AC/PSU losses and must never be reported as wall power. Memory capacities use exact IEC binary units (`1 GiB = 1,024 MiB`).

---

## Explore & Governance

- **Interactive showcase & schema tour:** [`Boylenet-Labs/showcase-kit`](https://github.com/Boylenet-Labs/showcase-kit) (`walkthrough/ecosystem_interactive_tour.html`, `scripts/verify_opsec_gate.py`)
- **Architecture diagram (this repo):** [`assets/boylenet_ecosystem_architecture.svg`](../assets/boylenet_ecosystem_architecture.svg)
- **Live benchmark explorer:** [`boylenet-labs.github.io`](https://boylenet-labs.github.io/)
- **Methodology & community docs:** [`BENCHMARK_METHODOLOGY.md`](../BENCHMARK_METHODOLOGY.md) · [`CONTRIBUTING.md`](../CONTRIBUTING.md) · [`SECURITY.md`](../SECURITY.md) · [`docs/QUICKSTART.md`](../docs/QUICKSTART.md)
