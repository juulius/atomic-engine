# Turing Enhanced — master roadmap

Owner repository: [juulius/atomic-engine](https://github.com/juulius/atomic-engine). Companion: [juulius/Atomic-Chat](https://github.com/juulius/Atomic-Chat).
Upstreams: AtomicBot-ai/atomic-engine and AtomicBot-ai/Atomic-Chat respectively.
This is the fork's plan, not an upstream commitment. Read [STATUS.md](STATUS.md) first for the actual state, [DEVELOPMENT.md](DEVELOPMENT.md) for workflow, and [BENCHMARKS.md](BENCHMARKS.md) for acceptance evidence.

## Goal and constraints

Make a capable local AI useful for real software engineering and coding agents on existing hardware. Prioritize correctness, usable long context and end-to-end performance over synthetic peak tokens/s. Target machine (owner-provided configuration, not measured here): Windows, Ryzen 9 9950X3D, 64 GB system RAM, two RTX 2080 Ti (Turing, SM75, 11 GB VRAM each). Confirm driver, toolkit, PCIe topology, P2P/NVLink availability, OS version, and free memory at test time. 22 GB aggregate is not a single 22 GB allocation; overhead and transfers matter. Do not require hardware purchases or silently change upstream defaults.

Primary candidate is the native Atomic Engine Qwen4-35B-A3B CUDA path, subject to availability, fit and model quality. Compare with upstream llama.cpp and Atomic's TurboQuant llama.cpp fork; these are distinct engines. Do not infer native engine capabilities from the chat backend, Strata, or another model path. Reuse existing architecture/fallbacks and keep patches small and upstreamable. Maintain license notices.

## Phases and exit gates

| ID | Stage | Exit gate | Initial state |
| --- | --- | --- | --- |
| P0 | Repository governance and handoff | Branches, docs, tracking, review rules; clean main remains upstream-only | In progress |
| P1 | Upstream synchronization and reproducible CI | Reviewed sync PR process for both forks, explicit architecture/toolchain matrix, isolated build/test runners, retention policy, no release/signing side effects | Pending |
| P2 | Unmodified SM75 baseline | Inspect actual source, release assets, existing issues and kernels; compile pinned upstream revision with SM75; identify real failures, run static/CPU tests where applicable | Pending |
| P3 | Single GPU correctness | Qwen4 (if supported) model load, prompt/decode, short/long context, streaming API, cancellation, OOM handling, fallback paths, reproducible comparison; record limits | Pending |
| P4 | Single GPU performance | Profile prefill/decode, transfers, expert placement, memory and MTP; evaluate only measured bottlenecks; compare matched workload to baseline and preserve quality | Pending |
| P5 | Two-GPU feasibility/design | Inspect existing layer split in native engine and exact Qwen4 path; measure topology/transfer and memory, document design and alternatives; agree scope before code | Pending |
| P6 | Two-GPU implementation | Opt-in reuse of existing split where practical; validate placement, synchronization, KV and expert buffers, fallback, error handling, parity, capacity and throughput on both cards | Pending |
| P7 | Atomic Chat integration | First try existing custom local OpenAI-compatible provider; only add app integration if justified by limitations; preserve provider gating, API, updates and compatibility | Pending |
| P8 | Harden and upstream | Reproducible experimental/stable builds with commit and checksum, clean installs and rollback, sustained workloads, publish verified benchmark data and propose focused upstream fixes | Pending |

P2 begins with an unmodified build: the current engine CMake already recognizes SM75. A missing packaged binary is not proof of unsupported kernels. Do not change CUDA code until a missing capability, compilation failure, runtime failure or measured bottleneck is isolated. Single-card verification precedes multi-card work. Parallel work is allowed only if dependencies and ownership are explicit. Revisit roadmap when upstream ships a relevant change; close redundant work rather than reimplementing it.

## Scope boundaries

- No broad rewrites, speculative tuning or new backend/provider just for the sake of it.
- Do not claim 2x/3x speedup, multi-GPU support or specific model compatibility until demonstrated locally.
- Long-term coding-agent/GitHub automation is a downstream use case, not a prerequisite for engine correctness. Keep agent execution least-privileged, reviewed, and separate from inference/CI.
- Preserve upstream default behavior; new hardware-specific features should be opt-in unless upstream already defines the behavior or an agreed, measured fix warrants a change.
- Public fork: no private data, proprietary project code, credentials or unsanitized logs.

## Starting point

P0 first: record actual state and create a work item for P1. Next inspect upstream workflows and release/build scripts without running them blindly. Record exact paths and pinned revisions. Create a dedicated PR for P1, then a baseline SM75 build task. Do not skip straight to optimizing kernels.
