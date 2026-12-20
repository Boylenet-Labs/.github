# Hardware Compatibility Policy — Boylenet Labs `.github`

`Boylenet-Labs/.github` is an organization metadata, profile, and governance-template repository. It runs **no** hardware benchmarks and makes **no** hardware compatibility claims of its own.

Each code repository maintains its own receipt-grounded `docs/HARDWARE_COMPATIBILITY.md` listing only physically verified hardware, known failures/blockers, and explicitly **UNTESTED** platforms:

| Repository | Hardware Focus | Compatibility Matrix |
| --- | --- | --- |
| `Boylenet-Labs/fabric` | Dual Tesla T4 (`sm_75`), 10GbE MTU 9000 TCP, blocked RoCEv2 status | `docs/HARDWARE_COMPATIBILITY.md` |
| `Boylenet-Labs/triad` | Intel Core Ultra 5 235T (Arrow Lake-S), Arc iGPU (Vulkan 1.4), NPU 3720, RAPL | `docs/HARDWARE_COMPATIBILITY.md` |
| `mcboyle/boylenet-turing` | RTX 2080 Ti & Tesla T4 (`sm_75`), ConnectX-4 Lx 25GbE RoCEv2, Arrow Lake Vulkan | `docs/HARDWARE_COMPATIBILITY.md` |
| `mcboyle/boylenet-usbc-net` | Arrow Lake PCH xHCI (`8086:7f6e`), Dell DA310 dock hub, DbC (`1d6b:0010`) | `docs/HARDWARE_COMPATIBILITY.md` (+ `docs/HARDWARE_AND_CABLE_MATRIX.md`) |
| `mcboyle/boylenet-multipath` | Physical 2-node USB-C `xhci_dbc` + `1000Mb/s` Eth (`MTU 9000`), isolated `netns` | `docs/HARDWARE_COMPATIBILITY.md` |
| `mcboyle/boylenet-security-showcase` | Offline Python `>= 3.12` CI + bare-metal `xhci_dbc` Bugzilla `#222348` RCA | `docs/HARDWARE_COMPATIBILITY.md` |

> Hardware listings reflect the live repository states as of `2026-12-20`. Never treat an unlisted GPU, NIC, cable, or kernel as verified.
