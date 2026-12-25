# WIZZARD DX12 Engineering

**WIZZARD Interactive** · C++17 graphics engineering

[![Verification](https://github.com/KamilChmi/wizzard-dx12-engineering/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/KamilChmi/wizzard-dx12-engineering/actions/workflows/verify.yml)

While bringing native Direct3D 12 into the WIZZARD4S offline client, I worked on retiring resources safely, protecting pinned cache entries and detecting gaps in frame delivery. These standalone C++17 tests model those decisions independently of Direct3D and GPU hardware.

| Demonstration | What I verify |
| --- | --- |
| [Fence retirement](src/fence_retirement.cpp) | A resource remains owned until its qualifying fence completes; invalid fences and regressing completion are rejected. |
| [Cache admission](src/gpu-cache-admission.cpp) | A recording pin or an in-flight fence protects its resource; failed admission leaves the existing cache unchanged. |
| [Rendering continuity](src/rendering-continuity.cpp) | Checks the time to the first frame and the gaps between and after presented frames. |

[Architecture and evidence boundaries](docs/architecture.md) · [Verification](docs/verification.md) · [Provenance](docs/provenance.md) · [WIZZARD4S case study and gameplay evidence](https://github.com/KamilChmi/KamilChmi/blob/main/projects/wizzard4s/README.md)

## WIZZARD4S development milestone — December 25, 2026

| **7/7** | **167/181** | **25** | **17/17** |
| :---: | :---: | :---: | :---: |
| Local services running | SQL requirements covered (92.3%) | Gameplay handlers restored in prepared code | Scoped HF36 world-entry checks passed |

HF35 was deployed locally. HF36 integrates the online world-state module into native DX12 candidate source: three modified C++ files compiled and 17/17 scoped entry checks passed. Three fixes have compile-only evidence, and 23 reported SafeSEH errors still prevent full-client linking. No online gameplay or private multiplayer is claimed. The 92.3% is SQL requirements coverage, not game completion; the private development results are distinct from this repository's standalone C++17 tests.

[Project case study](https://github.com/KamilChmi/KamilChmi/blob/main/case-studies/wizzard4s.md) · [Engineering evidence](https://github.com/KamilChmi/KamilChmi/blob/main/projects/wizzard4s/engineering-report.md#december-25-milestones-and-evidence) · [History](https://github.com/KamilChmi/KamilChmi/blob/main/projects/wizzard4s/engineering-history.md) · [Architecture](https://github.com/KamilChmi/KamilChmi/blob/main/projects/wizzard4s/engineering-diagrams.md#december-25-current-integration) · [Original offline gameplay](https://youtu.be/N5HgFOyUruA).

## Quick Start

With CMake 3.20+ and a C++17 compiler:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

On Linux with GCC or Clang, add `-DWIZZARD_UBSAN=ON` to configure the sanitizer build. On Windows, use a Visual Studio Developer PowerShell or a CMake configuration that can discover MSVC. The examples do not link to Direct3D or require the game or a GPU. When using MSVC, install the normal C++ desktop toolchain.

## Verification

All three CTest targets passed on Windows/MSVC, Linux/GCC, and Linux/GCC with UBSan in the [hosted verification run](https://github.com/KamilChmi/wizzard-dx12-engineering/actions/runs/51857306996). The [verification notes](docs/verification.md) explain the scope of the checks.

### Join the conversation

Follow WIZZARD4S rendering progress and discuss DirectX 12 engineering in the [official WIZZARD Interactive Discord](https://discord.gg/K6xVHGqWfK).
