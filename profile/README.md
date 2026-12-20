# Boylenet Labs

How much more can we get from the hardware we already have? We build GPU kernels, Linux networking drivers, and distributed inference tools, then publish the measurements behind them.

## Explore the lab

| Project | What we're testing |
| --- | --- |
| [Turing](https://github.com/mcboyle/boylenet-turing) | Where custom CUDA kernels help on Tesla T4 and RTX 2080 Ti GPUs, from individual operations to model prefill |
| [USB-C networking](https://github.com/mcboyle/boylenet-usbc-net) | How Linux hosts can exchange packets directly over USB-C using xHCI Debug Capability |
| [Multipath TCP](https://github.com/mcboyle/boylenet-multipath) | How to schedule traffic across asymmetric USB-C and Ethernet links |
| [Security showcase](https://github.com/mcboyle/boylenet-security-showcase) | How to verify infrastructure controls with repeatable tests |

## Reproduce a result

Pick a benchmark, run its baseline and candidate on the same hardware, and share your setup and results in the project's issue tracker. Regressions and unsuccessful runs are useful, especially on hardware we haven't tested.

[Benchmark methodology](https://github.com/Boylenet-Labs/.github/blob/main/BENCHMARK_METHODOLOGY.md) · [Contributing](https://github.com/Boylenet-Labs/.github/blob/main/CONTRIBUTING.md) · [Contact the lab](mailto:boylenetlabs@pm.me)
