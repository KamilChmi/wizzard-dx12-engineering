# WIZZARD DX12 Engineering

I use these dependency-free C++17 programs to demonstrate three problems I worked on while bringing native Direct3D 12 into the WIZZARD4S offline client: fence-driven resource retirement, pinned-cache admission, and detecting a loss of frame progression.

| Demonstration | What I verify |
| --- | --- |
| [Fence retirement](src/fence_retirement.cpp) | A resource remains owned until its qualifying fence completes; invalid fences and regressing completion are rejected. |
| [Cache admission](src/gpu-cache-admission.cpp) | A recording pin or an in-flight fence protects its resource; failed admission leaves the existing cache unchanged. |
| [Rendering continuity](src/rendering-continuity.cpp) | Successful Present calls alone do not satisfy a scenario; first, intermediate and trailing frame gaps count. |

[Architecture and evidence boundaries](docs/architecture.md) · [Verification](docs/verification.md) · [Provenance](docs/provenance.md) · [WIZZARD4S case study and gameplay evidence](https://github.com/KamilChmi/KamilChmi/blob/main/projects/wizzard4s/README.md)

## Reproduce

With CMake 3.20+ and a C++17 compiler:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

On Linux with GCC or Clang, add `-DWIZZARD_UBSAN=ON` to configure the sanitizer build. On Windows, use a Visual Studio Developer PowerShell or a CMake configuration that can discover MSVC. No game, GPU, Windows SDK or Direct3D device is required to exercise these models.

These programs are standalone illustrations, not a graphics API wrapper or a complete engine. Actual rendering evidence is linked from the separate case study.
