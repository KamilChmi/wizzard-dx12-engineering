# Architecture and evidence boundaries

## Ownership and admission

I separate CPU recording ownership from submitted GPU use. In the admission model a recording pin prevents eviction through the handoff, and submission replaces it with a fence association. After completion, only unpinned entries with no pending GPU dependencies are eligible. The independent retirement example holds actual C++ objects in RAII ownership until fence completion. Both examples assume one monotonically advancing GPU queue and serial policy operations.

```mermaid
flowchart LR
    R[Recording pin] --> S[Submit with fence]
    S --> C[Observe queue completion]
    C --> E[Eligible for eviction]
    R --> X[Cancel recording]
    X --> E
```

I plan evictions before admitting a new resource, so a failed decision does not leave a partially evicted cache. The soft target guides trimming; the hard allowance blocks growth. The simulated unified-memory path additionally clamps the cache against a shared allowance. Stable key order makes the example reproducible; it is not LRU. The 384 MiB and 112 MiB values demonstrate alternate limits and do not report VRAM, memory savings or a benchmark result. A real allocator must obtain budgets from the platform, handle allocation failure, and synchronize retirement on each queue that used the resource.

## Continuity

I count a successful present separately from complete, newly sequenced frames eligible for the current scenario. I measure the wait from start, gaps between accepted frames and the still-open gap. Resumed rendering cannot erase an earlier failure. The timestamps, sequence numbers and eligibility flags here are injected observations. I would define pause, occlusion and window-state treatment explicitly in a real test harness.

## What this repository does not establish

These programs do not use a Direct3D device, execute GPU commands, prove renderer parity, or establish a performance baseline. I keep Windows offline gameplay, reported observations and outstanding benchmark work in the [WIZZARD4S case study](https://github.com/KamilChmi/KamilChmi/blob/main/projects/wizzard4s/README.md).
