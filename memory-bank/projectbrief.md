# Project Brief

## Purpose
A tool for switching between models in `llama-server`. It provides a CLI and an interactive macOS picker to quickly change the active model while maintaining a consistent API endpoint (e.g., using `--alias local-model`) for LLM clients like Cline.

## Scope
- **In Scope**: Model selection via CLI/picker, status monitoring, managing configuration for `llama-server`, and managing the `llama-server` process lifecycle (starting/stopping).
- **Out of Scope**: None identified yet.

## Success Criteria
- [x] All memory bank files are initialized and contain accurate information.
- [x] No `TODO` markers remain in the core memory bank files.
- [ ] The tool is fully documented within the project's context.

## Constraints
- **Target Platform**: macOS (for native picker), any system with Python 3 for CLI.
- **Dependencies**: Python 3, `llama-server`.
- **Do Not Touch**: `~/.config/llm-switch/`, `~/.local/bin/llm`, `~/.local/state/llm-switch/`.

## TODOs
- [ ] Verify success criteria for model loading speed/reliability.
