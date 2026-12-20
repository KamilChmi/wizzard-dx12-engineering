# Verification

CMake registers each unchanged program as a test. They return nonzero on failure; checks stay active in Release mode.

| Program | Scope |
| --- | --- |
| Fence retirement | Seven success/failure conditions embedded in the entry point. |
| Cache admission | 15 in-process checks covering soft and hard limits, UMA, pin lifetime and rejected admission. |
| Rendering continuity | Eight in-process checks covering first-frame latency, invalid samples, gap detection/resumption and monotonic time. |

The repository workflow requests Windows/MSVC, Linux/GCC, and Linux/GCC with undefined-behavior sanitizer. A configured job is not a recorded pass. See [GitHub Actions](https://github.com/KamilChmi/wizzard-dx12-engineering/actions/workflows/verify.yml) for actual hosted results.

A controlled GPU benchmark remains outstanding. The fixture assertions model scheduling and accounting, not driver, hardware or rendering acceptance.
