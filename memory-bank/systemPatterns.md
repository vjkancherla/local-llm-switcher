# System Patterns

## Architecture
The system is a lightweight CLI wrapper around `llama-server`. It manages model switching by interacting with the configuration and potentially sending commands to the server or managing its lifecycle. The core logic is encapsulated in a single Python script (`llm`) for easy distribution.

Key components:
- **`llm` (Python Script)**: The main entry point for all operations.
- **Configuration File**: `~/.config/llm-switch/models.json` stores the list of available models and their parameters.
- **State Management**: `~/.local/state/llm-switch/` tracks the current running state and PID.

## Patterns
- **Consistent API Endpoint**: Uses `--alias local-model` to ensure that client applications (like Cline) don't need reconfiguration when switching models.
- **Idempotent Configuration**: Adding a model is done by appending to `models.json`.
- **macOS Integration**: Uses Automator/AppleScript for the native picker experience.

## Decisions
none yet — see `docs/decisions/`
