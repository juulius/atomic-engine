# Current project state

Last updated: 2026-12-10. This is the live handoff, not a promise of completed work.

## Current phase

P0 — bootstrap documentation and branch structure completed; P1 is the next task. The owner created both public forks; connector access and write permissions verified. The turing-enhanced branch was created from main in both repositories. The original AGENTS.md files exist; fork-specific guidance now links to this directory in both repositories. Root main remains untouched. Default branch was main at inspection; changing it and enabling approved workflows are pending owner/configuration steps.

## Verified observations (static, not runtime)

- Engine README identifies Qwen4-35B-A3B as primary integration target and documents a CUDA strata-poly build.
- engine/cmake/backends/cuda.cmake explicitly accepts architecture 75 and describes existing fallbacks. This does not establish that the exact Qwen4 kernels, packaging or runtime work on RTX 2080 Ti.
- docs/MULTI_GPU.md documents layer splitting for several existing models; applicability to Qwen4 must be traced in current code and tested.
- Chat AGENTS.md documents distinct llama.cpp providers and OpenAI-compatible local API. Native Atomic Engine integration is not assumed to be already available.
- No CUDA build, GPU test, performance measurement or workflow audit executed in this bootstrap. No upstream or fork release was published.

## Next action

P1: inspect inherited workflows, build/release scripts and current default branch settings on both forks; inventory triggers, external actions, secrets, artifacts, architecture matrix and required permissions. Design a safe, deduplicated sync PR workflow with immutable commit review and storage limits; propose implementation in a focused PR. Verify scheduling/default-branch and token-trigger constraints. Then P2: inspect actual SM75 release availability and attempt unmodified CUDA build pinned to an exact revision.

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
- P1: next actionable engineering task. GitHub Issues is disabled in the engine fork (API 410); until enabled, use the checklist below as the tracking item.
- P2–P8: pending, gated by roadmap.

## P1 tracking checklist (temporary issue substitute)

- [ ] Inspect workflows and build/release scripts in both forks; identify actual paths and pinned revisions.
- [ ] Audit triggers, permissions, dependencies, publishing, architecture matrix, artifacts and storage.
- [ ] Propose upstream sync PR workflow with deduplication, conflict handling and explicit downstream CI trigger validation.
- [ ] Decide isolated build/GPU-test runners with owner; confirm default branch/scheduling configuration.
- [ ] Submit focused PR(s), record actual validation, then begin P2.

Owner action: enable Issues in repository Settings if issue tracking is desired, and set turing-enhanced as default branch after inherited workflow audit. Keep this checklist until a GitHub issue is available; do not duplicate open work.

Update this file with each substantive PR using the handoff template in DEVELOPMENT.md. Keep the master roadmap stable unless evidence changes priorities.
