# Progress

Updated: 2026-12-17
Head: 3c128d94e65e8fe7ba970120c41c3718b4d5419a

## Working
- Qwen4-35B-A3B-UD-Q4_K_M is loaded and serving `local-model` on 8050.

## Done (verified)
- llama.cpp updated/rebuilt locally (external repo); see activeContext Verified State.
- Three Qwen4 files downloaded manually; sizes 23.66 / 11.52 / 0.90 GB.
- Live config uses local shard + BF16 mmproj with mmap+mlock/lazy-mode; text and vision tests passed.
- `llm` gained an `mmproj` field and was installed to `~/.local/bin/llm`.

## Broken (confirmed by execution)
- HF CLI wrapper retried 14 times overnight without accumulating progress (temp files are non-resumable).
- Parallel curl range tests jammed the link; user ordered a stop.

## Corrected but unconfirmed
- none

## Suspected
- 35 GB model + mlock may pressure 64 GB RAM in longer sessions.

## Blocked
- none

## Learnings
- HF CLI v1.26.0 writes process-unique temp files and deletes them on failure; retries do not resume.
- Piping `hf` output through `tee` suppresses its progress bar.
- Download helper scripts were deleted at the user's request.
