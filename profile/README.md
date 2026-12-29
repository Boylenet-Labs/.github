# Boylenet Labs

**Reproducible systems engineering for heterogeneous compute, power-aware scheduling, and honest measurement.**

*How much useful, verifiable computation can we extract from hardware people already own?*

![Boylenet-Labs Ecosystem Architecture](../assets/boylenet_ecosystem_architecture.svg)

**[Engineering portfolio](https://boylenet-labs.github.io/portfolio.html)** · [Benchmark explorer](https://boylenet-labs.github.io/) · [Upstream contributions](#upstream-contributions) · [Repository catalog](#project-portfolio)

> **As of 29 December 2026:** `Boylenet-Labs` has **18 public repositories** — **7 core repositories** exposing the `boylenet.ecosystem.v1` contract, **6 releases from 25 December 2026** (including `silicon-research`, now at **20/20 merged research bundles**), and **5 supporting research, security, site, and organization repositories**. No project needs a sibling install. `observatory` is planned and is not yet a repository.

---

## Engineering Pillars

| Pillar | Repositories |
| --- | --- |
| Systems | [`atlas`](https://github.com/Boylenet-Labs/atlas) · [`frontier-50`](https://github.com/Boylenet-Labs/frontier-50) |
| Silicon, GPU & kernel | [`turing`](https://github.com/Boylenet-Labs/turing) · [`silicon-research`](https://github.com/Boylenet-Labs/silicon-research) |
| Networking | [`usbc-net`](https://github.com/Boylenet-Labs/usbc-net) · [`multipath`](https://github.com/Boylenet-Labs/multipath) |
| AI inference | [`fabric`](https://github.com/Boylenet-Labs/fabric) · [`triad`](https://github.com/Boylenet-Labs/triad) |
| Observability | [`flight-recorder`](https://github.com/Boylenet-Labs/flight-recorder) |
| Testing & measurement | [`bench`](https://github.com/Boylenet-Labs/bench) |
| Power & thermal | [`grid`](https://github.com/Boylenet-Labs/grid) · [`thermal-digital-twin`](https://github.com/Boylenet-Labs/thermal-digital-twin) |
| Orchestration | [`boylenet-ecosystem`](https://github.com/Boylenet-Labs/boylenet-ecosystem) |
| Security | [`security-showcase`](https://github.com/Boylenet-Labs/security-showcase) ([580 tests passed](https://github.com/Boylenet-Labs/security-showcase/actions/runs/50845569839), synthetic fixtures) |
| Research, site & organization | [`publications`](https://github.com/Boylenet-Labs/publications) · [`showcase-kit`](https://github.com/Boylenet-Labs/showcase-kit) · [`Boylenet-Labs.github.io`](https://github.com/Boylenet-Labs/Boylenet-Labs.github.io) · [`.github`](https://github.com/Boylenet-Labs/.github) |

---

## Upstream Contributions

Status as of 29 December 2026.

**Linux kernel (credited report).** Matthew Boyle reported a USB debug-port (`xhci_dbc`) transfer-ring stall as [Bugzilla 222348](https://bugzilla.kernel.org/show_bug.cgi?id=222348) and proposed the first patch. Linux xHCI maintainer Mathias Nyman wrote the final fix, [`07c25043b233`](https://github.com/torvalds/linux/commit/07c25043b233834ee0c407f41875161f4fea1bb6), which credits the report. It reached `torvalds/linux` `master` on 28 December 2026 with the `usb-7.5-rc1` pull. It is not in v7.4, and the Bugzilla entry still showed `NEW`. See the [root-cause analysis](https://github.com/Boylenet-Labs/security-showcase/blob/main/kernel_rca/xhci-dbc-transfer-ring-stall.md).

| Status | Pull requests |
| --- | --- |
| **4 merged** (not yet in a release) | [`hwloc#887`](https://github.com/open-mpi/hwloc/pull/887) · [`hwloc#888`](https://github.com/open-mpi/hwloc/pull/888) · [`numactl#293`](https://github.com/numactl/numactl/pull/293) · [`numactl#294`](https://github.com/numactl/numactl/pull/294) |
| **12 open**, including 2 drafts (not accepted) | [`LMCache#7693`](https://github.com/LMCache/LMCache/pull/7693) (draft) · [`LMCache#7694`](https://github.com/LMCache/LMCache/pull/7694) (draft) · [`nixl#3013`](https://github.com/ai-dynamo/nixl/pull/3013) · [`nixl#3014`](https://github.com/ai-dynamo/nixl/pull/3014) · [`llama.cpp#35331`](https://github.com/ggml-org/llama.cpp/pull/35331) · [`oneDNN#6900`](https://github.com/uxlfoundation/oneDNN/pull/6900) · [`cubecl#2570`](https://github.com/tracel-ai/cubecl/pull/2570) · [`exllamav3#824`](https://github.com/turboderp-org/exllamav3/pull/824) · [`frr#24995`](https://github.com/FRRouting/frr/pull/24995) · [`mptcpd#342`](https://github.com/multipath-tcp/mptcpd/pull/342) · [`mptcpd#343`](https://github.com/multipath-tcp/mptcpd/pull/343) · [`govmomi#4235`](https://github.com/vmware/govmomi/pull/4235) |
| **1 closed, not merged** | [`xbyak#282`](https://github.com/herumi/xbyak/pull/282): the maintainer showed the patch's CPUID assumption did not hold on another Arrow Lake chip. A separate problem raised in the same discussion was fixed by the maintainer in [`663c9f084bf7`](https://github.com/herumi/xbyak/commit/663c9f084bf7f3d8953c76d476dab3b5e91ba29e). |

Separately, the 18 lab repositories have **123 merged pull requests** of their own. These are lab development, not external contributions.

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
| [`Boylenet-Labs/atlas`](https://github.com/Boylenet-Labs/atlas) | `boylenet-atlas` | `entry_point` | Topology & capability manifests | Apache-2.0 | Read-only hardware probing (`cpu_numa`, `accelerators`, `fabric_links`), `atlas.v1` validation, 5-tier SHA-256 fingerprinting (`hardware_fp`, `firmware_fp`, `software_fp`, `topology_fp`, `roofline_fp` + `cluster_topology_fp`) with cluster/node semantic negative controls, `atlas diff` drift detection, NFD/DRA preview export, and mandatory OPSEC sanitization. |
| [`Boylenet-Labs/bench`](https://github.com/Boylenet-Labs/bench) | `boylenet-bench` | `entry_point` | Reproducibility & stats verifier | Apache-2.0 | Zero-dependency Python 3.12+ library and CLI (`boylenet-bench/v1`, `286` tests passed in audited CI). Strict RFC 8259 receipt validation, IEC binary unit checks, paired Wilcoxon / Mann-Whitney U, seeded bootstrap 95% CIs, Holm-Bonferroni `p_holm`, pure-stdlib `llm-eval` (`wilson_ci`, log-space exact `mcnemar_exact`, `paired_bootstrap_ci` / `llm_paired_bootstrap_ci`, byte-iso regression gate), Replay v0.1, 13-class OPSEC gate, leaf adapters, and BMF export. |
| [`Boylenet-Labs/grid`](https://github.com/Boylenet-Labs/grid) | `boylenet-grid` | `entry_point` | Power-aware admission simulator | Apache-2.0 | Strictly `simulation_only` electrical-graph DAG solver (`grid_policy.schema.json`, `schema_version: "1.0.0"`, `521` tests passed in audited CI). Models NEC 80% continuous branch limits (`1,440 W` / `1,920 W` / `2,880 W` at `120 V` single-phase), provenance safety multipliers (`1.00x`–`1.30x`), freshness/stale-storm/frozen-gauge guards, `ALLOW`/`DEFER`/`DENY` admission, `P0`-protected deterministic shedding, and a multi-UPS rack rebalancer (`grid.rebalancer`: voltage-sag NEC derating, Peukert runtime floor, polling-lag surge headroom, redundant-PSU anti-affinity). |
| [`Boylenet-Labs/fabric`](https://github.com/Boylenet-Labs/fabric) | `boylenet-fabric` | `entry_point` | Disaggregated KV-cache serving | Apache-2.0 | Dual Tesla T4 codec A/B and operating-region study (`fabric.dual_t4_gpu_codec_ab.v1`): locked pre-registered primary hypothesis family (`m = 4`, cap `<= 8`, power-cliff guard), `256 MiB` wire cap, `15 + 15 min` `1 Hz` sustained-load replay template, and ring reboot-pause safety validator, failover simulator & shared NIC capacity model. *V2.1 article bundle stays fail-closed until merged receipts populate all placeholders.* |
| [`Boylenet-Labs/multipath`](https://github.com/Boylenet-Labs/multipath) | `boylenet-multipath` | `ecosystem/capability.v1.json` | Debug-port & MPTCP networking | `GPL-2.0-only` | Companion to `Boylenet-Labs/usbc-net`: in-kernel USB-C `xhci_dbc` networking reaching `4.4 Gbps` bidirectional, heterogeneous MPTCP reaching `4.322 Gbps` combined, preserved immutable `0.002 Gbps` BLEST stall negative control receipt (`boylenet.multipath.physical_active_active.v1`), and fail-closed fault-injection failover validator with exact topology/recovery invariants. |
| [`Boylenet-Labs/triad`](https://github.com/Boylenet-Labs/triad) | `boylenet-triad` | `entry_point` | Single-package heterogeneous concurrency | Apache-2.0 | Intel Core Ultra 5 235T (`35 W` TDP class) concurrent CPU + integrated Arc Vulkan GPU + NPU 3720 study: `3 × 32.0 s` NTP-aligned 3-node counterbalanced runs, on-package RAPL (`pkg`/`psys`, explicitly non-wall), joule-aware placement scorer & deterministic replay verifier, and two reproduced OpenVINO numerical correctness findings (FP32 `cos_min >= 0.999996` vs. QDQ INT8 `cos_vs_cpu_fp32_pooled = 0.987687`). |
| [`Boylenet-Labs/turing`](https://github.com/Boylenet-Labs/turing) | `boylenet-turing` | `ecosystem/capability.v1.json` | Legacy GPU (`sm_75`) acceleration | Apache-2.0 | Turing `sm_75` ceiling and kernel study (`53` pinned receipts, `9` charts, `11` Python + `19` Rust tests passed in audited CI): FlashAttention-Turing attribution, 72-shape `ExLlamaV3` `hgemm_f16acc` crossover, Humming precision ladder, static SageAttention `NO-GO` roofline, 32K dual-regime occupancy analyzer (`analyzers/sm75_32k_dual_regime.py`), and `analyzers/sm75_unbiased_kv_codec.py` (`SignFWHT128` unbiased-IP KV codec, `K4V6`/`K4V4`/`K2V3`/`K2V2`/`K1V1` bitplane codecs, and `32K–1M` Tesla T4 residency planner at `15,095.1 MiB` usable / `15,360 MiB` reported VRAM). |

### Releases of 25 December 2026 (6 Public Repositories)

| Repository | Package | Role | License | Scope & Key Guarantees |
| --- | --- | --- | --- | --- |
| [`Boylenet-Labs/boylenet-ecosystem`](https://github.com/Boylenet-Labs/boylenet-ecosystem) | `boylenet-ecosystem` | Unified contracts & conformance | MIT | Pure-stdlib Python 3.11+ contract and discovery layer bundling Draft 2020-12 schemas (`boylenet.ecosystem.capability.v1`, `boylenet.ecosystem.receipt.v1`), five-stage cross-repo integration benchmark with `v1`/`v2` contracts, strict RFC 8259 JSON + RFC 8785 digesting, `simulation_only` safety enforcement, `v0`/`v1` adapters (`legacy_adapted = true`), optional `boylenet.ecosystem.v1` discovery (`COULD_NOT_LOOK` on missing peers), and CLI (`discover`, `validate`, `demo-pipeline`). |
| [`Boylenet-Labs/flight-recorder`](https://github.com/Boylenet-Labs/flight-recorder) | `bd-flight-recorder` | Telemetry timeline & replay | Apache-2.0 | Pure-stdlib Python 3.11+ forensic flight recorder aligning irregular multi-track telemetry onto a 1-second grid with explicit provenance (`measured` / `estimated` / `inferred` / `interpolated` / `missing` / `quarantined`), anomaly detectors (`MANUAL_PWM_FAN_LOCK`, `FROZEN_TELEMETRY_SENSOR`, `UPS_METER_LAG`, `KILL_SLA_BREACH`), append-only audit chain, linear-time ANSI/redaction scanner, validation receipt support, diff CLI, and zero-network CSP-locked HTML scrubber. |
| [`Boylenet-Labs/thermal-digital-twin`](https://github.com/Boylenet-Labs/thermal-digital-twin) | `qbm-thermal-twin` | RC thermal digital twin | Apache-2.0 | Pure-stdlib 1-node & 2-node (CPU die + chassis heat-soak) lumped-capacitance RC thermal model calibrated via leak-free 8-fold LONO CV on pseudonymized node telemetry (2-node RMSE `4.044 °C` vs. 1-node `7.512 °C`, `-46.2%`, `n = 267`), plus `60 s` vs. `120 s` cadence and progressive (`24→28→32`) thermal hysteresis simulation. Strictly `SIMULATED_OFFLINE_NO_LIVE_CLEARANCE` (`live_mutations = 0`, immutable `85.0 °C` stop ceiling). |
| [`Boylenet-Labs/showcase-kit`](https://github.com/Boylenet-Labs/showcase-kit) | *(static kit + gate)* | Interactive ecosystem showcase | Apache-2.0 | Zero-network ecosystem showcase featuring the dark/light SVG architecture diagram, interactive Draft 2020-12 schema walkthrough (`walkthrough/ecosystem_interactive_tour.html`), verbatim `grid_policy.schema.json` conformance tests, zero-network receipt validator & telemetry summary card generator, fail-closed OPSEC/XML/HTML/link verifier (`scripts/verify_opsec_gate.py`), and `SHA256SUMS.txt`. |
| [`Boylenet-Labs/frontier-50`](https://github.com/Boylenet-Labs/frontier-50) | `boylenet-frontier` | 50 deterministic prototypes | Apache-2.0 | 50 pure-stdlib offline-verifiable systems research modules (`f01`-`f50`) across 5 suites (silicon, power, net/storage, fleet/CI, observability) plus catalog verifier, extension schema, and redaction hardening. RFC 6962 SHA-256 Merkle sealing, AST pure-stdlib audit, 2-pass determinism gate, optional `boylenet.ecosystem.v1` bridge, CLI, and CSP-locked HTML explorer (`OFFLINE_ANALYTICAL` / `SIMULATION_ONLY` over synthetic fixtures). |
| [`Boylenet-Labs/silicon-research`](https://github.com/Boylenet-Labs/silicon-research) | *(research bundles)* | Hardware & SM75 research | Apache-2.0 | **20/20 merged reproducible, OPSEC-scrubbed bundles (`01..20`; tests not yet run in CI):** Turing `sm_75` FlashAttention 4-arm attribution & thermal forensics (`01`); Arrow Lake-S Triad + OpenVINO `2026.4.1` silent numerical bugs (`02`); `usbc_blest_v2` / MPTCP backlog livelock (`03`); **non-confirmed/disconfirmed 30-min Triad soak `H_D5_1`** with Erratum R1 (`04`); cloud Tesla T4 roofline/KV/specdec (`05`), fused Triton INT8/INT4 + Split-K 8-head MHA FlashDecoding (`06`), 32K dual-regime `E31–E34` with disclosed `M=16` regressions (`07`), and **SM75 `E36–E52` (`08..20`)** KV-cache kernel and quantization studies, with synthetic-residency runs up to `1M` tokens. SHA-256 manifests and zero-assert stdlib validators included. |

### Supporting Research, Security & Organization Repositories (5 Public Repositories)

| Repository | Role | License | Scope |
| --- | --- | --- | --- |
| [`Boylenet-Labs/usbc-net`](https://github.com/Boylenet-Labs/usbc-net) | Direct host-to-host USB-C networking | `GPL-2.0-only` (microbench `MIT`) | In-kernel Linux `xhci_dbc` debug-port networking driver, `xhci_dbc` `EAGAIN` ring-stall and VBUS PowerShare validator (with overlap/overflow guards), XDP/socket tooling, CRC32C microbenchmarks, and 24-hour soak harnesses (`408` tests passed, `11` skipped in audited CI). |
| [`Boylenet-Labs/publications`](https://github.com/Boylenet-Labs/publications) | Research archive & receipts | Apache-2.0 | Five reproducible systems research articles (CI currently covers `01..04`), immutable benchmark receipts, SM75 `E35`/`E36` experimental addendum with raw-trial verifier, manifest checksums, and verification suites. |
| [`Boylenet-Labs/security-showcase`](https://github.com/Boylenet-Labs/security-showcase) | Security controls & kernel RCA | MIT | Curated security controls, CI supply-chain provenance gates, and Linux kernel `xhci_dbc` transfer-ring root-cause analysis. |
| [`Boylenet-Labs/Boylenet-Labs.github.io`](https://github.com/Boylenet-Labs/Boylenet-Labs.github.io) | Benchmark explorer & site | Apache-2.0 | Static GitHub Pages site ([`boylenet-labs.github.io`](https://boylenet-labs.github.io/)) and interactive benchmark explorer synced with sanitized campaign replay packs. |
| [`Boylenet-Labs/.github`](https://github.com/Boylenet-Labs/.github) | Organization profile & methodology | Apache-2.0 | Organization landing profile, contribution guidelines, benchmark methodology, and security policy. |

---

## SM75 Tesla T4 Context-Scaling Highlights (`silicon-research` Bundles `08..20`)

Progression on a single cloud NVIDIA Tesla T4 (`sm_75`, `15,360 MiB` = `15.00 GiB` NVML total VRAM; `15,095.1 MiB` = `14.7413 GiB` typical usable CUDA budget; `70.0 W` board `sw_power_cap`, **not** wall AC) using Llama-3-8B-shaped `32:8` GQA synthetic layers:

| Bundle | Status | Experiment & Codec | Context | Verified Memory Footprint | Key Headline Metrics & Preserved Caveats |
| --- | --- | --- | --- | --- | --- |
| **08** | Merged (`main`) | `E36-INT8` unified PTX `mma.sync.m16n8k8` + `ldmatrix` | `32K` | Synthetic 1L × 32 | `60/60` primary paired wins vs. `e35_hybrid` & `fp16_gqa_shared` (`30/30` vs. `fp16_baseline`); `203.11 tok/s` `M=16` (`2.4636 ms`/layer). Non-steady burn-in `52→68 °C` disclosed. |
| **09** | Merged (`main`) | `E37` fused W4A16 SwiGLU / QKV / Proj+Res + CUDA `FWHT128` | `32K` | Synthetic 1L × 32 | `90/90` wins vs. `E36` & FP16 rivals (`26/26` PTXAS + `18/18` runtime zero spills). |
| **10** | Merged (`main`) | `E38` fused RMSNorm + W4A16 QKV/SwiGLU | `32K` / `64K` | `7.41 GiB` projected 32L | `75/75` rival wins; honest `E38_PARTIAL_OR_PARITY` (`30/30` `TIE` vs. optimal `float4` CUDA RMSNorm `E37`); `23.5–231.6 tok/s` at `64K`; `39/39` PTXAS + `31/31` runtime zero spills. |
| **11** | Merged (`main`) | `E39` `SignFWHT128` `K8V4` / `K4V4` INT4 KV-cache | `32K`–`128K` | `7.602 GiB` (`7,784.4 MiB`) projected 32L (`50.68%` of `15,360 MiB`) | `30/30` full-layer + `28/30` attn wins vs. `E38` (`90/90` vs. FP16); `23.1–200.5 tok/s` at `128K`; `46/46` PTXAS + `30/30` runtime zero spills. Per-token-head `g=128` 4-bit `V` `~0.995` fidelity ceiling disclosed (`passes_strict_near_lossless_0998: false`). |
| **12** | Merged (`main`) | `E40` `K4V6` contiguous `4+2` `lop3.b32` (`168 B/kv`) | `64K`–`256K` | `14,788.2 MiB` (`14.44 GiB`) NVML live 32L | Passes `strict_near_lossless` (`cos >= 0.998`: `0.999680–0.999709` core, `0.998372` 30× needles); `30/30` attn + `28/30` layer wins vs. `E38`; `61/61` PTXAS + `36/36` runtime zero spills; live 32L `14.71 tok/s` (`M=1`) / `124.91 tok/s` (`M=16`). `E38` `256K` OOM is analytical; `LM4-g32` observed slowdown preserved. |
| **13** | Merged (`main`) | `E41` sub-3-bit `SignFWHT128` Unbiased-IP: `K2V3` (`84 B/kv`) & `K2V2` (`68 B/kv`) | `128K`–`512K` | `14,786.2 MiB` (`14.44 GiB`) `K2V3`; `12,746.2 MiB` (`12.45 GiB`) `K2V2` NVML live 32L | Single-stream `M=1` projected 32L (1 layer × 32) `8.57` (`K2V3`) / `9.51 tok/s` (`K2V2`) vs. `9.35` / `10.20 tok/s` live 32L synthetic-residency; `M=16` shared-prefix/speculative verification projected 32L (1 layer × 32) `65.60` / `68.21 tok/s` vs. `72.49` / `79.84 tok/s` live 32L synthetic-residency; `240/240` headline wins (`120` unique configs × `2` timing metrics); `65/65` PTXAS + `36/36` runtime zero spills. |

**Bundles `14..20` (all merged on `main`):**

| Bundle | Experiment | Result | Preserved Caveat |
| --- | --- | --- | --- |
| **14** | `E42` live `1M`-token 32-layer KV cache | `1,048,576` tokens resident on one T4 | 1-bit noise floor on a real LLM |
| **15** | `E43`/`E43b` real-LLM KV quantization (`Qwen2.5-1.5B`) | `K3V2` `100/100` passkey retrieval | PyTorch-simulated quantization; negative 1-bit results |
| **16** | `E44–E46` three further models | `K3V2` `60/60` needle retrieval | 1-bit collapse at head dimension `64` |
| **17** | `E47` compiled `K3V2` kernel (`84 B/kv`) at `512K` | `16/16` ABBA median wins vs. `K2V3` | GPU clock confound and thermal throttling |
| **18** | `E48`/`E49` analytical 1-bit noise theory | `sigma_perp` law and Pareto study | One proposed estimator (`uip_det`) falsified |
| **19** | `E50` compiled 1-bit `1M` kernel | Live 32-layer `1M` synthetic residency | Residency is synthetic; embeddings excluded |
| **20** | `E51`/`E52` heterogeneous bit allocation | Live 32-layer `768K` residency | Perplexity and `512K` latency hypotheses falsified; real-LLM evaluation at `4K` only |

> **Mandatory Disclosures (`E40` / `E41` & Prior Art):**
> - **Synthetic residency (`run_32l`):** Live 32-layer `256K` and `512K` runs validate VRAM residency and launch throughput using synthetic weights and zero/uniform KV buffers — **not** perplexity — and record no GPU clock telemetry during the live 32L pass.
> - **Excluded FP16 embeddings (`2,004 MiB` = `1.957 GiB`):** Untied FP16 `embed_tokens` + `lm_head` are excluded from the 32-layer residency proofs. Adding `2,004 MiB` exceeds reported `15,360 MiB` VRAM for `E40` `K4V6` (`16,792.2 MiB`) and `E41` `K2V3` (`16,790.2 MiB`), while `E41` `K2V2` (`14,750.2 MiB`) leaves `344.9 MiB` vs. `15,095.1 MiB` usable VRAM before runtime/append headroom (not tested live).
> - **Shared-prefix `M=16` & analytical OOMs:** `M=16` figures measure 16 queries reading one shared KV cache (speculative verification), not 16 independent conversations. Reported `E38`/`E39`/`E40`/FP16 OOMs at `256K`/`512K` are analytical calculations, not attempted allocations.
> - **Prior art:** Unbiased-IP sub-3-bit KV-cache codecs in `turing` and `silicon-research` Bundle 13 build on and explicitly cite **EDEN**, **RaBitQ**, **RaBitQCache** (ICML 2026), and **TurboQuant**.
> - **Merge and CI status:** All `20/20` bundles are merged on [`Boylenet-Labs/silicon-research`](https://github.com/Boylenet-Labs/silicon-research) `main`. The repository has no test workflow in CI, so run its verifiers locally.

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
| `bench` | `python3 -m pip install -e ".[dev]"` | `boylenet-bench opsec-check --self-test && boylenet-bench llm-eval examples/sample_llm_eval.json --json` | Offline verifier (`286` tests), fail-closed on NaN / drift / leaks |
| `grid` | `python3 -m pip install -e .` | `grid admit --policy examples/policy_dual_circuit.json --telemetry examples/telemetry_normal.json --job examples/job_rust_compile.json --now-epoch 1766260800.0 && python3 -m grid.cli rebalance --topology examples/rack_rebalance_dual_circuit.json` | Strictly `simulation_only` (`521` tests), exit `0`/`75`/`1`/`2` |
| `fabric` | Template verification | `make crc32c && pytest -v && ruff check --no-cache .` | Fail-closed unpopulated placeholder gate |
| `multipath` | Bundle checksum check | `sha256sum -c benchmarks/receipts/SHA256SUMS && pytest -v` | Immutable negative control preserved |
| `triad` | Bundle checksum check | `sha256sum -c benchmarks/receipts/SHA256SUMS` | Pinned receipts + RAPL non-wall disclosure |
| `turing` | Bundle checksum check | `sha256sum -c benchmarks/receipts/SHA256SUMS && pytest -v` | 53 pinned receipts, `SignFWHT128` codec & `32K–1M` planner |
| `boylenet-ecosystem` | `python3 -m pip install -e .` | `boylenet-ecosystem demo-pipeline --json` | Pure stdlib, zero runtime deps, missing peers -> `COULD_NOT_LOOK` |
| `flight-recorder` | Pure stdlib (`PYTHONPATH=src`) | `PYTHONPATH=src python3 -m pytest -q && sha256sum -c SHA256SUMS.txt` | Zero-network CSP-locked HTML, explicit provenance tags |
| `thermal-digital-twin` | Pure stdlib (`PYTHONPATH=src`) | `sha256sum -c SHA256SUMS.txt && PYTHONPATH=src python3 -m qbm_thermal_twin report --output-dir out/` | `SIMULATED_OFFLINE_NO_LIVE_CLEARANCE`, `85.0 °C` stop ceiling |
| `showcase-kit` | Pure stdlib verifier | `python3 scripts/verify_opsec_gate.py --strict . && pytest -p no:cacheprovider -q && sha256sum -c SHA256SUMS.txt` | Zero-network HTML/SVG, Draft 2020-12 schema checks |
| `frontier-50` | `python3 -m pip install -e .` | `boylenet-frontier verify-all --json && sha256sum -c SHA256SUMS.txt` | `OFFLINE_ANALYTICAL` / `SIMULATION_ONLY`, RFC 6962 Merkle |
| `silicon-research` | Pure stdlib verifier | `sha256sum -c SHA256SUMS.txt && PYTHONDONTWRITEBYTECODE=1 pytest -p no:cacheprovider -q` | 20/20 merged bundles (`01..20`), zero-assert validators & preserved disconfirmations |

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

- **Engineering portfolio:** [`boylenet-labs.github.io/portfolio.html`](https://boylenet-labs.github.io/portfolio.html)
- **Interactive showcase & schema tour:** [`Boylenet-Labs/showcase-kit`](https://github.com/Boylenet-Labs/showcase-kit) (`walkthrough/ecosystem_interactive_tour.html`, `scripts/verify_opsec_gate.py`)
- **Architecture diagram (this repo):** [`assets/boylenet_ecosystem_architecture.svg`](../assets/boylenet_ecosystem_architecture.svg)
- **Live benchmark explorer:** [`boylenet-labs.github.io`](https://boylenet-labs.github.io/)
- **Methodology & community docs:** [`BENCHMARK_METHODOLOGY.md`](../BENCHMARK_METHODOLOGY.md) · [`CONTRIBUTING.md`](../CONTRIBUTING.md) · [`SECURITY.md`](../SECURITY.md) · [`docs/QUICKSTART.md`](../docs/QUICKSTART.md)
