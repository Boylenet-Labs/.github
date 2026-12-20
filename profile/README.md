# Boylenet Labs

> *"How much useful computation can we extract from hardware people already own?"*

Boylenet Labs develops open-source systems software that extends the capabilities of existing hardware through experimental engineering, reproducible benchmarks, and upstream collaboration.

## Flagship Portfolio

| Project | Focus | License |
| --- | --- | --- |
| [Boylenet Fabric](https://github.com/Boylenet-Labs/fabric) | Disaggregated LLM KV-cache serving runtime with fused Triton `sm_75+` quantized codecs (`AffineK8V4`, `RotatedK4V4_L01Fp16`), validated `<=256 MiB` chunked framing, hardware CRC32C (`MAGKV02\0`), and fail-closed transport reporting | Apache-2.0 |
| [Boylenet Triad](https://github.com/Boylenet-Labs/triad) | Concurrent CPU, integrated Arc GPU (Vulkan 1.4), and NPU 3720 AI workload orchestration on Intel Arrow Lake-S with wrap-safe Intel RAPL `pkg`/`psys` power telemetry and silent numerical corruption guards | Apache-2.0 |
| [Boylenet Turing](https://github.com/Boylenet-Labs/turing) | Turing (`sm_75`) CUDA kernels for Tesla T4 and RTX 2080 Ti GPUs, 25GbE RoCEv2 KV-cache transport prototypes, Rust KV-slab codec tests, and preserved `NO-GO` failure proofs | Apache-2.0 |
| [Boylenet Multipath](https://github.com/Boylenet-Labs/multipath) | Asymmetric USB-C and Ethernet multipath MPTCP scheduler (`usbc_blest`), CO-RE eBPF transparent TCP-to-MPTCP upgrader, FRR OSPF/BFD templates, and a `netns`/`veth`/`tc` benchmark harness | GPL-2.0 |
| [Boylenet USB-C Net](https://github.com/Boylenet-Labs/usbc-net) | Linux kernel L3 networking over USB-C xHCI Debug Capability (`xhci_dbc`) with CRC32C-protected v5 superframes, TSO, native XDP `DEVMAP_HASH` forwarding, and bring-up benchmarks | GPL-2.0 |
| [Boylenet Security Showcase](https://github.com/Boylenet-Labs/security-showcase) | Curated public extract of runtime secret DLP redaction with ReDoS CPU-scaling guards, host/sandbox containment policies, CI supply-chain provenance gates, and Linux `xhci_dbc` root-cause analysis | MIT |

## Interactive Portal & Research Infrastructure

- **Interactive Benchmark Explorer (live):** [boylenet-labs.github.io](https://boylenet-labs.github.io/) — Browse published receipts, hardware profiles, methodology, and interactive architecture diagrams.

| Project | Focus | License |
| --- | --- | --- |
| [Boylenet Atlas](https://github.com/Boylenet-Labs/atlas) | Hardware capability, topology, and virtualization-masking profiler (5-tier SHA-256 silicon fingerprinting) | Apache-2.0 |
| [Boylenet Grid](https://github.com/Boylenet-Labs/grid) | Power-aware compute admission solver enforcing NEC 80% branch-circuit limits with fail-closed telemetry gates | Apache-2.0 |
| [Boylenet Bench](https://github.com/Boylenet-Labs/bench) | Deterministic benchmark receipt validation, paired non-parametric statistics, OPSEC scanning, and Replay regression gating | Apache-2.0 |
| [Boylenet Publications](https://github.com/Boylenet-Labs/publications) | Reproducible systems research articles, immutable receipts, and verification suites from Boylenet Labs | Apache-2.0 |

## Systems Stack

```mermaid
flowchart TB
    subgraph HW["Hardware Acceleration"]
        direction LR
        turing["Boylenet Turing (sm_75 CUDA / RoCEv2)"]
        triad["Boylenet Triad (CPU / iGPU / NPU / RAPL)"]
    end

    subgraph RT["Disaggregated Runtime"]
        fabric["Boylenet Fabric (Quantized KV + CRC32C)"]
    end

    subgraph NET["Interconnect & Transport"]
        direction LR
        usbc["Boylenet USB-C Net (xhci_dbc / XDP / TSO)"]
        multipath["Boylenet Multipath (MPTCP / eBPF / FRR)"]
    end

    subgraph VAL["Reproducible Validation & Security"]
        sec["Boylenet Security Showcase (DLP / Supply-Chain / Root-Cause)"]
    end

    turing --> fabric
    triad --> fabric
    fabric --> usbc
    fabric --> multipath
    usbc --> multipath
    usbc --> sec
    multipath --> sec
```

## Engineering Standards & Reproducibility Charter

- **Hardware-verified receipts:** Published measurements use binary `GiB`/`MiB` units, matched timing windows, explicit denominators, and machine-readable logs. On-package power telemetry (such as Intel RAPL `pkg` and `psys`) is labeled separately from external wall-meter watts.
- **Preserved negative and inconclusive results:** Regressions, throttled runs, skipped paths, silent numerical corruption attributions, `NO-GO` kernel evaluations, and blocked transport configurations stay visible rather than being dropped or masked behind silent fallbacks.
- **Independent multi-family code review:** Substantive changes and benchmark claims undergo independent review across distinct model/reviewer families alongside automated tests before publication or merge.
- **Pre-implementation upstream collision and license audits:** New components check existing upstream work, compatibility boundaries, attribution requirements, and license compatibility before code is written or shipped.
- **Transparent AI-assisted engineering:** Contributors disclose material AI assistance, distinguish automated test output from human verification, and remain accountable for every submitted line and claim. See [AI-assisted development](https://github.com/Boylenet-Labs/.github/blob/main/AI_ASSISTED_DEVELOPMENT.md).

## Selected Open-Source Upstream Contributions

### Pull Requests

- [tracel-ai/cubecl#2570](https://github.com/tracel-ai/cubecl/pull/2570) — `fix(ir,cpp): classify FloatFlex32Type as f32 in TypedExt and CUDA codegen` *(open)*
- [FRRouting/frr#24995](https://github.com/FRRouting/frr/pull/24995) — `bfdd: stop periodic TX when RemoteMinRxInterval is zero` *(open)*

### Hardware Validation & Empirical Benchmarks

- [open-mpi/hwloc#779](https://github.com/open-mpi/hwloc/pull/779#issuecomment-7892080356) — Hardware validation on an Intel Arrow Lake-S integrated GPU (`i915` / Mesa Vulkan 1.4) for Vulkan GPU discovery support
- [influxdata/telegraf#19954](https://github.com/influxdata/telegraf/issues/19954#issuecomment-7892080561) — Prototype validation notes for Redfish `ThermalSubsystem` and `PowerSubsystem` collection
- [openvinotoolkit/openvino#40411](https://github.com/openvinotoolkit/openvino/issues/40411#issuecomment-7892080797) — Independent Linux reproduction on Intel Arrow Lake-S NPU 3720 (compiler `524293`)
- [openvinotoolkit/oneDNN#347](https://github.com/openvinotoolkit/oneDNN/pull/347#issuecomment-7892081024) — Cross-architecture validation of AVX2 small-OS large-K FP32 `brgemm` blocking
- [restic/restic#4371](https://github.com/restic/restic/issues/4371#issuecomment-7892081303) — Empirical `--pack-size` sweep (`16 MiB` to `512 MiB`) quantifying disk-backed temporary pack trade-offs

## Reproduce, Contribute, or Reach Out

Pick a repository, run its baseline and candidate on the same hardware, and report both improvements and regressions in the project's issue tracker.

[Explorer](https://boylenet-labs.github.io/) · [Benchmark methodology](https://github.com/Boylenet-Labs/.github/blob/main/BENCHMARK_METHODOLOGY.md) · [Contributing](https://github.com/Boylenet-Labs/.github/blob/main/CONTRIBUTING.md) · [AI-assisted development](https://github.com/Boylenet-Labs/.github/blob/main/AI_ASSISTED_DEVELOPMENT.md) · [Code of conduct](https://github.com/Boylenet-Labs/.github/blob/main/CODE_OF_CONDUCT.md) · [Security](https://github.com/Boylenet-Labs/.github/blob/main/SECURITY.md) · [Discussions](https://github.com/orgs/Boylenet-Labs/discussions) · [Contact](mailto:boylenetlabs@pm.me)
