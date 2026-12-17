# llm — llama-server model switcher

Swap which local model `llama-server` serves, from the terminal or a native
macOS dialog. No dependencies beyond the system `python3`.

Everything per-machine — the llama.cpp build location, host, port, and the model
list — comes from a config file, so this repo works out of the box. The only
thing you change is one path (see Configure below).

## Contents

- [Install](#install)
- [Configure](#configure)
- [Configure OpenCode](#configure-opencode)
- [Configure Cline (legacy)](#configure-cline-legacy)
- [Use](#use)
- [Adding a model](#adding-a-model)
- [Notes](#notes)
- [Native picker (no terminal)](#native-picker-no-terminal)
  - [Give it a Dock icon](#give-it-a-dock-icon)
  - [Or bind it to a hotkey](#or-bind-it-to-a-hotkey)

## Install

```bash
mkdir -p ~/.config/llm-switch ~/.local/bin
cp models.json ~/.config/llm-switch/models.json
cp llm ~/.local/bin/llm && chmod +x ~/.local/bin/llm

# if ~/.local/bin isn't on PATH yet:
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
```

## Configure

Two things: point the tool at your llama.cpp build, and set the model list.

**1. Point at your llama.cpp build.** In `~/.config/llm-switch/models.json`,
edit the `llama_cpp_dir` line under `defaults` to wherever you built
[llama.cpp](https://github.com/ggml-org/llama.cpp). It must contain
`build/bin/llama-server`. A home-relative (`~/code/llama.cpp`) or absolute path
both work:

```json
"llama_cpp_dir": "~/code/llama.cpp"
```

You don't have to edit the file — set the `LLM_SWITCH_LLAMA_DIR` environment
variable instead:

```bash
export LLM_SWITCH_LLAMA_DIR=~/code/llama.cpp
```

**2. Choose your models.** The bundled `models.json` is a starting point. Each
model loads straight from Hugging Face via `-hf` (a one-time download), or from
a local GGUF with `"path"`. Edit the `models` array to taste — see
[Adding a model](#adding-a-model).

State (PID, current model, per-model logs) lives in
`~/.local/state/llm-switch/`, and the config path itself can be moved with the
`LLM_SWITCH_CONFIG` environment variable.

## Configure OpenCode

OpenCode is the recommended client here. Start a model first, then point
OpenCode at the same endpoint:

```bash
llm switch <name>     # e.g. Qwen4-35B-A3B-UD-Q4_K_M
llm status            # confirm the served id is local-model
```

Create or edit `opencode.jsonc` in your project, or globally at
`~/.config/opencode/opencode.jsonc`:

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "model": "local/local-model",
  "providers": {
    "local": {
      "name": "Local llama-server",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "http://127.0.0.1:8080/v1"
      },
      "models": {
        "local-model": {
          "name": "llama.cpp (local-model)",
          "capabilities": {
            "tools": true,
            "input": ["text", "image"],
            "output": ["text"]
          },
          "limit": {
            "context": 131072,
            "output": 32768
          }
        }
      }
    }
  }
}
```

- `local/local-model` is `<provider id>/<model key>`; the key is what
  llama-server reports at `/v1/models`. `defaults.args` includes
  `--alias local-model`, so it stays the same when you switch models.
- No API key is needed: llama-server does not require bearer auth, so
  `settings.apiKey` is omitted.
- Keep `image` in `capabilities.input` only for models with an `mmproj` vision
  projector. Match `limit.context` to the `-c` value in your `models.json`
  (131072 in the bundled defaults).
- Run `opencode` and select the model with `/models` if it isn't already
  active. Config changes reload live; `/reload` forces a full reload.
- The port in `baseURL` must match `port` in your config (8080 in the template).
  Check the actual value with `llm status`.

## Configure Cline (legacy)

If you still use Cline: start any model (`llm switch <name>`), then in Cline:

- Provider: **OpenAI Compatible**
- Base URL: `http://127.0.0.1:8080/v1`
- API key: anything non-empty (`local`)
- Model ID: **`local-model`**

Then click **Done** and open a **new Cline task** — Cline caches the API config
when a task starts, so changes don't reach an already-open session.

That's it. Every model launches with `--alias local-model`, so `/v1/models`
always reports the same id and Cline never needs touching again. Because the id
never changes, `llm switch` works mid-session with no Cline reconfiguration.

If Cline rejects the model ID: check whether "use different models for Plan and
Act" is enabled under Features, since that's a second model setting that also
needs pointing at `local-model`.

The base URL port (`8080` here) must match `port` in your config. Change both
the config and this URL if you move off the default port.

## Use

```
llm                    interactive picker
llm pick               native macOS dialog
llm switch gemma4-26b  load a specific model
llm stop               unload, free the VRAM
llm status             what's loaded, uptime, served id
llm logs -f            tail the running server
llm list               list configured models
```

## Adding a model

Append to `models` in `~/.config/llm-switch/models.json`:

```json
{
  "name": "short-name",
  "hf": "user/repo:Q4_K_M",
  "args": "--temp 0.6 --top-k 20"
}
```

Use `"path"` instead of `"hf"` for a local GGUF; globs are allowed but must
resolve to exactly one file. Add `"mmproj"` for a vision projector (globs work
there too), and add `"--mmproj-auto"` to the model's `args` if your defaults
contain `--no-mmproj`:

```json
{
  "name": "qwen4-35b-vision",
  "hf": "unsloth/Qwen4-35B-A3B-GGUF:UD-Q4_K_M",
  "mmproj": "~/.cache/huggingface/hub/models--unsloth--Qwen4-35B-A3B-GGUF/snapshots/*/mmproj-BF16.gguf",
  "args": "--mmproj-auto --load-mode mmap+mlock --lazy-mode auto --temp 1.0 --top-k 20 --top-p 0.95"
}
```

For Qwen4, `--load-mode mmap+mlock --lazy-mode auto` reads the large n-gram
embedding table from SSD on demand instead of keeping it resident in RAM.

Add `"agentic": false` to flag a model as unsuitable for coding — the picker
labels it.

`defaults.args` applies to every model and a model's own `args` come after,
so a repeated flag in a model block wins. `//` comment lines are supported.

## Notes

- `startup_timeout` is 900s because a first-time `-hf` pull downloads the model.
  If a load looks stuck, `llm logs -f` shows the real progress.
- Host defaults to `127.0.0.1` (loopback only), not `0.0.0.0`.
- State (PID, current model, per-model logs) lives in `~/.local/state/llm-switch/`.

## Native picker (no terminal)

`llm pick` opens a macOS dialog listing your models, with the loaded one
pre-selected and a "Stop server" entry at the bottom. Progress and errors come
through as notifications and alerts, so it works with no terminal attached.

Picking the model that's already loaded asks for confirmation first, since the
pre-selection means Return would otherwise trigger a pointless unload/reload.

The window closing straight after you choose is expected — an Automator app
quits once its script finishes. Watch for the "Loading..." and "Ready in Ns"
notifications instead. If those don't appear, enable them for the app under
System Settings > Notifications.

### Give it a Dock icon

1. Open **Automator** → New → **Application**
2. Add the **Run Shell Script** action
3. Set Shell to `/bin/zsh` and paste, using the absolute path — apps launched
   from the Dock don't inherit your shell PATH:

   ```
   $HOME/.local/bin/llm pick
   ```

4. Save as `Switch Model.app` in `/Applications`

Drag it to the Dock. One click, pick a model, get a notification when it's ready.

### Or bind it to a hotkey

System Settings → Keyboard → Keyboard Shortcuts → Services, or point any
launcher at the same one-line command.

The first run will ask for permission to control System Events — that's the
dialog itself, and macOS only asks once.
