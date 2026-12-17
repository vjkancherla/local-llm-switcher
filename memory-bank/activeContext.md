# Active Context

Updated: 2026-12-17
Head: 3c128d94e65e8fe7ba970120c41c3718b4d5419a

## Next Action
Run `llm status` to confirm the Qwen4 server is still healthy.

## Verified State
- `llm switch Qwen4-35B-A3B-UD-Q4_K_M` → 0 → 2026-12-17T00:14:41Z
- `llm status` → 0 → 2026-12-17T00:15:19Z
- `curl /health` → 0 → 2026-12-17T00:15:19Z
- `python3 llm list` → 0 → 2026-12-17T00:15:19Z
- `text + vision completions` → 0 → 2026-12-17T00:15:54Z

## Unverified / Assumed
- none

## Blockers
- none

## Verbatim Corrections
- "Leave them uncommitted for now."
- "Stop! Whatever you're doing to download it is completely jamming up my internet connection from this MacBook."
- "Please note that I had issues with caffeinate before and it did not work as expected."
- "The script is now running but unfortunately I can't see the progress of the download."

## Watch out
- No agent-side downloads or network diagnostics; the user's link jams.
- HF CLI v1.26.0 does not resume across invocations; retries restart from zero.
- Live config uses local `path` + `mmproj` globs so switching needs no network.
- Download helper scripts were deleted; user preferred manual HF CLI commands.
- `llama_cpp_dir` placeholder `~/code/llama.cpp` is not local; real build is `~/Downloads/hugginfac/llama.cpp`.
