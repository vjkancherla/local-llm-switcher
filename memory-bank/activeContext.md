# Active Context

Updated: 2026-08-30

## Current focus
Shared local-llm-switcher publicly on GitHub (vjkancherla/local-llm-switcher).

## Recent changes
- Removed hardcoded ~/Downloads/hugginfac/llama.cpp; llama_cpp_dir is now a
  documented neutral placeholder.
- Added LLM_SWITCH_LLAMA_DIR env override in llm + clearer missing-build error.
- Unified default port to 8080; rewrote README with explicit llama.cpp path step.
- Committed (e96c795) and pushed to public origin/main.

## Next step
Awaiting user instruction for the next task.

## Active decisions
- Default port unified to 8080 (llama.cpp standard; matches README + script).
- Repo name local-llm-switcher, public.

## Blocked
none
