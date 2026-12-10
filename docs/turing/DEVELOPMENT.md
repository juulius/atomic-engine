# Development and AI-agent handoff

The master roadmap is [ROADMAP.md](ROADMAP.md); live state is [STATUS.md](STATUS.md); benchmark protocol is [BENCHMARKS.md](BENCHMARKS.md). Follow root AGENTS.md and applicable upstream contribution instructions. Write repository material in English.

## Branch policy and upstream synchronization

- main: mirror of the corresponding official AtomicBot-ai repository's main. No fork-specific code or docs here. Fast-forward only after verifying the upstream commit; stop on divergence, never force-push to repair automatically.
- turing-enhanced: long-lived fork integration branch; contains this documentation and accepted patches. Feature/bug/sync branches start here; small reviewable PRs target it, never the mirror.
- Initial documentation is a bootstrap commit on turing-enhanced; subsequent changes go through PRs. Default branch may still be main until the owner sets it to turing-enhanced in GitHub Settings. GitHub scheduled workflows run on the default branch and may be disabled on forks; verify configuration.
- Proposed sync: scheduled check (e.g. every 6 hours) plus manual dispatch; fetch canonical upstream main, identify old/new SHAs, fast-forward mirror, merge mirror into a uniquely named sync branch, open/update one PR to turing-enhanced. Never auto-resolve conflicting source or security changes. Deduplicate conflict reports and keep the last known good build usable.
- Confirm permissions before implementing automation. GITHUB_TOKEN-generated PR/push events generally do not trigger normal downstream workflows; explicitly test CI trigger behavior, use appropriately scoped credentials or dispatch where necessary. Never use broad personal credentials in public workflows. Pin third-party actions to reviewed immutable SHAs.
- Review upstream diffs (especially workflow/dependency/installer changes), update/remove redundant fork patches, run relevant tests before merge. Automatic upstream discovery is not automatic execution of untrusted code. No unattended merge or release until gates are explicitly approved and enforced.
- Record upstream SHA, fork SHA, build flags and toolchain for every release and benchmark; tag fork releases distinctly and do not use upstream signing/publishing credentials. Respect model licenses; do not redistribute weights without permission.

## Branch lifecycle

Enable GitHub's Automatically delete head branches in both forks. Never use main or turing-enhanced as a PR head; protect both from deletion/force-push. Review merged temporary branches for unique work or dependent PRs and clean them up. Closed-unmerged/stale branches require explicit review, never deletion based on age. Sync PRs use a temporary branch pinned to an upstream SHA and must use a merge commit (not squash/rebase). If a branch cannot be deleted with available tools, record the candidate and request owner cleanup. See [CI_SYNC.md](CI_SYNC.md) for activation and inherited workflow inventory.

## Runner and CI safety

Public repositories use GitHub-hosted CI for ordinary checks and reviewed build workflows where practical. Do NOT attach a persistent self-hosted runner to either public fork or run unreviewed PRs/upstream workflows on a trusted LAN machine. For local builds, use a separate isolated private CI repository/runner or manual isolated execution with reviewed immutable commit, restricted access, no unrelated secrets and least privilege. Owner must approve setup and trust boundary. Do not run pull_request_target with untrusted checkout. Audit inherited release, signing, scheduled and publishing workflows before enabling them; fork credentials will differ. A CUDA compile can run without a GPU using explicit architecture; hardware tests cannot. Existing Windows build VM may be considered after verifying isolation, capacity and tools; physical test PC needed for RTX 2080 Ti. No runner installation or CI repository is confirmed yet.
Minimize Actions storage: local caches/workspaces with bounded retention, short-lived failure logs/needed artifacts, publish only useful binaries and small benchmark summaries. Do not delete unrelated existing artifacts without permission.

## Start of each task (human or AI)

1. Read AGENTS.md, this directory and the actual source relevant to the task. Use current GitHub branch/head/PR state, not previous chat memory. Inspect upstream changes and open/closed issues/PRs; avoid duplicate work.
2. Select exactly one next unblocked roadmap item. Check active PRs/ownership, dependencies and acceptance criteria. Record scope and next action in an issue before substantive changes. If blocked, record exact blocker and proceed only to genuinely independent work.
3. Create a focused branch from current turing-enhanced, keep upstream behavior intact, reuse existing code, add relevant regression tests. Follow upstream naming and contribution rules. Do not make speculative optimizations or opportunistic unrelated refactors.
4. Review full diff. Run applicable build/tests against exact revision; separate passed, failed, not run; distinguish static analysis, compile, simulated tests and hardware validation. If hardware is unavailable, state that and keep hardware-dependent PR draft or clearly blocked.
5. Open one PR per problem, link issue, explain why, risk, acceptance criteria, exact commands and evidence, rollback. Do not merge your own change without owner approval or an explicitly approved gate. Never mark CI green from inference or a different SHA.
6. Before handing off, update STATUS.md in the same PR with phase/task ID, revision or PR, current state, evidence, remaining blocker and specific next action; keep open issue/PR aligned. Record durable nontrivial decisions with rationale and alternatives (in repo-specific decision docs). Keep historical evidence in PRs/issues, not a bloated status file.
7. Do not loop endlessly over the same fix: after a failed attempt inspect the exact logs and root cause. Escalate unresolved failures with evidence; do not create repetitive CI issues or competing PRs.

## Definition of done

Acceptance criteria met; relevant tests on exact revision pass; outstanding checks and limitations disclosed; upstream behavior preserved; evidence accessible; documentation and handoff updated; reviewed and merged when approved. A PR opened is not merged, a build is not runtime support, and a single run is not a benchmark. Never fabricate results.

## Handoff template

Task / phase:
State (planned / in progress / blocked / ready for review / merged / verified):
Issue / PR / commit:
Upstream base:
What changed and why:
Evidence (passed / failed / not run):
Risks / blockers:
Next concrete action and owner:
