# Current project state

Last updated: 2026-12-10. This is the live handoff, not a promise of completed work.

## Current phase

P0 complete; P1 in progress. Both clean mirrors matched upstream at static audit on 2026-12-10. The owner created both public forks; connector access and write permissions verified. The turing-enhanced branch was created from main in both repositories. The original AGENTS.md files exist; fork-specific guidance now links to this directory in both repositories. Root main remains untouched. Default branch was main at inspection; changing it and enabling approved workflows are pending owner/configuration steps.

## Verified observations (static, not runtime)

- Engine README identifies Qwen4-35B-A3B as primary integration target and documents a CUDA strata-poly build.
- engine/cmake/backends/cuda.cmake explicitly accepts architecture 75 and describes existing fallbacks. This does not establish that the exact Qwen4 kernels, packaging or runtime work on RTX 2080 Ti.
- docs/MULTI_GPU.md documents layer splitting for several existing models; applicability to Qwen4 must be traced in current code and tested.
- Chat AGENTS.md documents distinct llama.cpp providers and OpenAI-compatible local API. Native Atomic Engine integration is not assumed to be already available.
- No CUDA build, GPU test or performance measurement executed. Static workflow and packaging inventory is now recorded in [CI_SYNC.md](CI_SYNC.md); workflow execution is not verified. No upstream or fork release was published.

## Next action

P1: review and merge sync workflow PRs in both forks, follow [CI_SYNC.md activation checklist](CI_SYNC.md#activation-checklist-owner-and-agent), then validate report-only and apply/no-change runs, subsequent upstream update and CI trigger behavior. Branch auto-delete is an owner setting; do not delete main/turing-enhanced. Then P2: inspect actual upstream CUDA13 package architecture and try unmodified release/source build pinned to a revision. Both current Windows/Linux packaging scripts include SM75; actual runtime support is unverified.

Proposed baseline command from the engine README (architecture explicitly set for target hardware, not executed):
```powershell
cmake -S engine -B build/turing -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_ARCHITECTURES=75 -DSTRATA_ENABLE_CUDA=ON -DSTRATA_BUILD_POLY=ON
cmake --build build/turing --target strata-poly -j 4
```

## Blockers / unknowns

- Owner has not yet changed default branches or approved any private runner setup.
- Installed CUDA driver/toolkit, available disk/VRAM, topology/P2P and actual supported model/config on target machine are unverified.
- CI permissions and inherited workflow behavior unverified; do not enable blindly.
- No evidence for claimed vendor speedups on this hardware. No assumption of multi-GPU support in the new Qwen4 path.

## Active work

- P0: bootstrap documentation and agent entry points committed on both turing-enhanced branches. No PR was needed for initial branch bootstrap; subsequent changes use PRs.
- P1: next actionable engineering task, tracked in [issue #1](https://github.com/juulius/atomic-engine/issues/1). GitHub Issues is now enabled; the issue is the authoritative task checklist. Static audit and new sync workflow submitted for review; P1 remains open until execution/settings verification.
- P2–P8: pending, gated by roadmap.

Owner action: follow CI_SYNC.md activation checklist, including default branch, native auto-delete, and disabling inherited publishing/moderation/cache workflows. The previously merged docs/p1-issue-tracking branch is a cleanup candidate; not deleted by connector. Track P1 acceptance and work in issue #1; no duplicate checklist.

Update this file with each substantive PR using the handoff template in DEVELOPMENT.md. Keep the master roadmap stable unless evidence changes priorities.
