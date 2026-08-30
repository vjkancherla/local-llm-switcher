# Product Context

## Problem
Users of `llama-server` often need to switch between different models for various tasks (e.g., a large model for complex reasoning and a small one for quick chats). Manually stopping the server, loading a new model with specific arguments, and restarting can be slow and cumbersome. Additionally, LLM clients like Cline require a stable API endpoint that doesn't change when the underlying model changes.

## Users
- Developers using `llama-server` for local LLM experimentation.
- Users of AI agents (like Cline) who want to switch models mid-session without reconfiguring their client settings.
- macOS users who prefer a GUI/native picker experience over terminal commands.

## Behaviour
- **CLI Commands**: Provides quick access via `llm pick`, `llm switch <model>`, `llm status`, etc.
- **Interactive Picker**: Offers a native macOS dialog for model selection (`llm pick`).
- **Consistency**: Uses the `--alias local-model` flag so that clients always connect to the same endpoint, regardless of which physical model is loaded.
- **Configuration**: Manages models via `~/.config/llm-switch/models.json`.
