# Benchmark and validation plan

No local hardware results are available at bootstrap. All thresholds below are proposed gates, not measurements. Follow upstream community benchmark guidance and the exact model/backend documentation.

## Baselines and comparisons

Record pristine upstream native Atomic Engine (same revision where possible), fork SM75 build, stock llama.cpp CUDA, and Atomic TurboQuant llama.cpp if compatible. Distinguish MTP on/off, expert/cache placement, quantization and context settings; report an unmatched comparison as such. Prefer same model weights/shard checksums, quantization, tokenizer, prompts, sampling parameters, seed and output length; where native formats differ, report clearly rather than treating them as identical. Include both real coding/review prompts and synthetic reproducible cases, without proprietary data. Evaluate quality separately on fixed tasks with observable criteria (compilation/tests, correctness and completion).

## Matrix

- 1 GPU then 2 GPUs (separate GPU 0/1 runs if needed); record actual placement and free/peak VRAM per device, CPU/RAM and topology.
- Context: 4K, 16K, 32K, 64K where supported and feasible; record actual input tokens and total context. Fixed decode budget, e.g. 512 tokens for microbenchmark; longer representative coding tasks separately. Never silently truncate; mark OOM/unsupported/skipped.
- Cold start/model load and warm runs; at least 3 repeat warm runs per configuration, preferably 5. Keep individual observations and variability; use median and range, compare same-day same host with fixed settings. Control thermal/load conditions; note driver, power and other activity.
- Metrics: load time, time-to-first-token, prompt tokens/s, generated tokens/s (including actual output length and speculative acceptance when available), total wall time, per-GPU memory/utilization, RAM, disk activity, error/crash count, quality checks. Capture actual logs and commands.
- API smoke checks: health/model listing where provided, nonstream/stream chat, termination and cancellation, repeated calls, context limit and OOM behavior; bind loopback unless authenticated configuration is explicitly authorized.
- Hardware acceptance: real SM75 binary and runtime exercised, no CUDA errors or silent CPU fallback; verify GPU work and model output. Compare numerical tests/logits where supported with declared tolerances, fixed-seed deterministic cases where appropriate, and functional output checks (sampling need not be bit identical across engines). Test fallback/default behavior and affected backend builds.

## Decision gates

Correctness and stability are mandatory. Capacity increase is valuable even when decode throughput does not increase; do not promise linear scaling. Before tuning, set a workload-specific performance threshold with owner and measurement variance; flag material regressions (proposed >5% median loss outside noise) for review rather than automatically changing defaults. Only promote an optimization after repeated measured gain with no unacceptable quality loss. A failed gate does not justify hiding a result.

## Evidence format

Use small JSON/CSV/Markdown reports attached to PRs or versioned reports (no model binaries or private prompts). Record UTC date, host/OS, CPU, GPUs, driver, CUDA/compiler, upstream and fork SHAs, binary hash, model/revision/shard hashes, flags, prompt fixture/hash, context, seed, actual token counts, cold/warm status, per-run metrics, errors and links to sanitized logs. A baseline comparison must identify both revisions. Keep raw runs; summarize median/range; explicitly list skipped cases and reasons. Retain the last known good executable and provenance for rollback.
