# P1 — inherited workflow audit and synchronization

Static inspection on 2026-12-10, issue [#1](https://github.com/juulius/atomic-engine/issues/1). At inspection both fork main refs exactly matched upstream main: engine dbcd8d6f3f9c1dbab33ca93bbda02ac8f2d5c18d; chat 93e73ced5e9d2e4c8c33a9ee14688da546019972. Workflow source inspected on those refs. Individual Actions workflow state queries returned HTTP 404; actual enablement, settings, token permissions, branch rules and runtime behavior are not verified. Do not equate this static inventory with execution or a security audit of transitive scripts/dependencies.

## Inherited workflow inventory

All files below are in .github/workflows of the named repository.

| Engine file | Trigger / purpose | Fork disposition |
| --- | --- | --- |
| atomic-engines.yml | PR paths, tags atomic-v*, dispatch; Windows/Linux/macOS archives, cache, artifact upload, signing/release jobs (some upstream-ID gated) | Disable initially; do not use upstream release pipeline for our test builds |
| backends.yml | main pushes, labeled non-draft PRs; CPU-hosted CUDA/HIP/SYCL/Metal compilation, caches | Keep disabled until reviewed; reuse relevant compile configuration in P2 |
| check.yml | main push/PR paths; CPU/Python checks across OS, 7-day failure artifacts | Candidate for reviewed targeted checks |
| docker-images.yml | Manual build/publish; hardcoded ghcr.io/niko1221/strata target | Disable; never publish to upstream |
| docs.yml | main/PR docs checks, failure artifacts 7 days | Candidate for reviewed docs gate |
| intake.yml | issues, pull_request_target, daily sweep, manual; writes labels/comments and can close issues | Disable; upstream moderation is not our process |
| reopen.yml | issue comments; writes issues/PRs | Disable |
| scripts-test.yml | PR paths, bot script tests | Optional later |
| snapshot.yml | main/PR/manual config snapshots, failure artifacts 7 days | Candidate for reviewed check |
| terminal-minimal-server.yml | main/PR/manual, fake-engine serving smoke | Candidate for reviewed API check |
| terminal-portable-monitor.yml | main/PR/manual portable client | Candidate for reviewed test |
| title-area.yml | PR/issue title checks, no writes | Candidate for reviewed lightweight check |

| Chat file | Trigger / purpose | Fork disposition |
| --- | --- | --- |
| release.yml | version tags/manual; multi-platform releases, signing, notifications, release notes; contents write | Disable; no fork releases yet |
| linux-repo.yml | published releases/manual; signed apt/dnf, S3, AUR publishing | Disable; no upstream credentials |
| msstore.yml | published releases/manual; upload and Microsoft Store submission | Disable |
| warm-cache.yml | nightly/manual/main push; multi-platform Rust dependency cache writes | Disable; avoid cost and storage until P7 |

Review inherited workflow changes at each upstream PR. No fork secrets for upstream publishing, no version-tag push to inherited release paths, no self-hosted runner on public forks. Leave inherited source files unmodified where practical so upstream merges stay simple; disable through Actions UI. If policy requires stronger prevention, isolate CI in a separate private repository instead of globally enabling workflows. Do not activate inherited workflows merely to make the sync work.

## Existing CUDA build evidence

- Engine backends.yml currently compiles target strata (not proof of strata-poly Qwen4 runtime) with CUDA 13.0.2 container and SM75/86/120; CUDA 12.9.1 matrix includes older architecture builds. No GPU.
- atomic-engines.yml uses Windows 2022 and tools/packaging/build_cuda_windows.py with CUDA 13.0.2 and STRATA_POLY_ONLY=1; Linux uses tools/packaging/build_cuda_linux.sh. Both packaging scripts explicitly include 75 in CUDA13 default architecture lists and allow ARCHS override. Windows installer .github/scripts/install-atomic-cuda.ps1 verifies NVIDIA redist hashes.
- Upstream latest release at inspection: atomic-v0.1.66-r5 (2026-12-09), generic Windows and Linux cuda13 archives plus manifest and checksums. No dedicated SM75-named asset is required. Manifest fetch unavailable in connector; inspect actual binary architecture/manifest and runtime before asserting support. Earlier assumption that SM75 is absent from Windows packaging is not supported by this source.
- P2 should first test unmodified upstream release or pinned source build on SM75; only patch a demonstrated gap. Prefer reuse of pinned upstream build scripts and a manual/isolated compile-only job, no large archive uploads by default.

## New fork-specific sync workflow

.github/workflows/turing-upstream-sync.yml, same contents in both forks. Hosted Ubuntu runner, no checkout, no external actions, no local code execution, no model downloads or artifacts. Explicit read/write contents and PR scope; owner/repo/ref guard. Scheduled every six hours at minute 23; defaults to report-only until repository variable TURING_SYNC_ENABLED=true. Manual dispatch apply defaults false. It compares pinned SHAs, requires clean fast-forward ancestry, updates mirror without force, creates immutable sync/upstream-<sha> branch, opens at most one sync PR to turing-enhanced. A previously closed PR for that SHA blocks duplicate creation. Conflicts or API errors require human review. Sync PR must be merged with a merge commit (not squash/rebase) so upstream history remains reachable. Never use main as a PR head. Do not automatically merge.

Runtime limitations: API ref update across fork network may be denied by workflow-file permissions or unavailable commit objects; do not bypass by broad PAT. Use manual GitHub Sync fork / reviewed git fetch+fast-forward if denied, then rerun. GITHUB_TOKEN-generated PRs may not trigger regular CI automatically; verify and explicitly run required checks before review. No claims of working synchronization until manual report-only and apply tests are recorded. Review branch protection compatibility. A no-change run must not create a PR.

## Activation checklist (owner and agent)

1. Review and merge both fork-specific sync PRs into turing-enhanced. Do not merge to main.
2. In each repo Actions UI inspect actual inherited workflow states; disable all inherited workflows initially, especially release/moderation/cache workflows above. If enabling Actions activates inherited workflows unexpectedly, pause and verify settings before continuing.
3. In repository Settings set default branch to turing-enhanced; allow merge commits; enable Automatically delete head branches. Protect main and turing-enhanced from deletion/force-push using available settings/rulesets (keep authorized fast-forward sync possible). No merge of upstream PR by squash/rebase.
4. In Settings > Actions > General verify workflow permissions and Allow GitHub Actions to create and approve pull requests (needed for create, workflow never approves). If disallowed, keep report-only and open PR manually. Do not add a PAT as a shortcut.
5. Manually run only Turing upstream sync on turing-enhanced, apply=false. Inspect report and actual SHA; test no-change apply=true when ready. When upstream changes, test update/PR, duplicate prevention, conflicts and CI trigger behavior. Record runs and blockers. Only then enable TURING_SYNC_ENABLED=true under Actions repository variables; confirm schedule runs. No runner installation yet.

## Branch cleanup

Use GitHub native Automatically delete head branches on merge in both forks. Never use main or turing-enhanced as PR head; protect both from deletion/force-push. Temporary feature/fix/docs/ci/sync branches may be deleted after merge only when no open PR still depends on them and head has no unique work added after merge; check head SHA and dependent PRs. GitHub may retain protected branches/dependencies. For a closed-unmerged or stale branch, review unique commits and ownership; never auto-delete based only on age or inactivity. Do not delete another contributor's branch. No broad deletion script or force pushes. Inspect leftovers at each handoff; report candidates and delete through GitHub UI/authorized git if connector lacks delete-ref/settings capability. At audit, docs/p1-issue-tracking points at merged PR #2 head c972e42acbe0871c55dfe7ad70bb1cb597e598f9, a cleanup candidate after confirming no dependent PR; not deleted by connector.

## Validation

Passed: compared both mirror refs against upstream; inspected source of 12 engine and 4 chat workflows and CUDA packaging paths; verified PR #2 merged. Static design only. Not run: GitHub workflow, CUDA compile, GPU tests, actual sync write or PR creation by Actions, branch cleanup, settings changes, transitive script audit. P1 remains open until activation and validation evidence; P2 is next after safe CI/sync gate.
