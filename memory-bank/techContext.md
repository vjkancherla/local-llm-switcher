# Tech Context

## Stack
- **Language**: Python 3 (the core logic is in a single executable script).
- **Shell**: Bash/Zsh (for CLI and macOS Automator integration).
- **Dependencies**: `llama-server` must be installed and accessible.

## Commands
- **Install**: `cp llm ~/.local/bin/llm && chmod +x ~/.local/bin/llm` (and add to PATH)
- **Build**: N/A (single script, no compilation needed)
- **Test all**: Manual testing by the user.
- **Test single file**: `python3 llm` (to check syntax/imports)
- **Lint**: `pylint llm` or similar if available.
- **Run locally**: `llm <command>`

## Dependencies
- `llama-server`: Required to provide the actual LLM inference backend.

## Constraints
- Requires a configured `models.json` in `~/.config/llm-switch/`.
- Relies on system paths for persistence and configuration.

## Do not touch
- `~/.config/llm-switch/` (Configuration — edit only on explicit user request)
- `~/.local/bin/llm` (Executable)
- `~/.local/state/llm-switch/` (State)
