# Fully offline setup

Run Clipy with nothing leaving your computer: a model on your machine
(Ollama or LM Studio) picks the spoken moments, and an on-device speech model
transcribes the audio. After a one-time setup, it works with the network
switched off.

This guide uses the Clipy CLI (`clipy ... --local`). The Clipy Local desktop
app offers the same two choices in its settings, and keeps them in its own
settings store rather than `config.json`.

## 1. One-time downloads

These need the internet once. Nothing after them does.

```bash
npm i -g @clipy/cli
clipy models download english-fast   # on-device English speech model, about 104 MB
clipy speech install                 # the engine that runs it, about 35 MB
```

For speech that is not English, download `multilingual` (about 161 MB)
instead and use `--transcribe local-multilingual` below.

Then install a local model server and a model.

**Ollama**: install it from [ollama.com](https://ollama.com), then pull a
model. It serves on `http://127.0.0.1:11434` while it runs.

```bash
ollama pull qwen2.5:3b
```

**LM Studio**: download a model in the app, load it, and start its local
server. It serves on `http://127.0.0.1:1234`. Use the model's identifier as
LM Studio shows it.

### Which model

The model has to answer in a fixed JSON shape, and very small models often
do not. When it fails, Clipy keeps going with rules only and says so (see
[step 4](#4-confirm-nothing-leaves-your-machine)). Tested with Ollama on a
short spoken clip:

| Model | Result |
|---|---|
| `llama3.2:1b` | Answers in the wrong shape; moments come from rules only. |
| `qwen2.5:3b` | Picks spoken moments. Its captions can be generic. |

A larger model gives better captions if your machine can run it.

## 2. Configure Clipy

Save the choice once:

```bash
clipy local setup --model-provider ollama --model qwen2.5:3b --transcribe local-english
# LM Studio: --model-provider lmstudio --model <identifier>
```

A model name is required for both: without one, Clipy stops with "Ollama
needs a model name". The `ollama` and `lmstudio` presets use the URLs above.
If the server runs elsewhere, add `--base-url`, for example
`--base-url http://192.168.1.20:11434/v1` (Clipy appends the API paths, so
the URL ends in `/v1`).

This writes `config.json`:

```json
{
  "version": 1,
  "model": {
    "preset": "ollama",
    "model": "qwen2.5:3b"
  },
  "transcription": {
    "kind": "local",
    "model": "english-fast"
  }
}
```

You can also write the file yourself. It lives at:

| OS | Path |
|---|---|
| macOS | `~/Library/Application Support/clipy-local/config.json` |
| Windows | `%APPDATA%\clipy-local\config.json` |
| Linux | `$XDG_CONFIG_HOME/clipy-local/config.json`, or `~/.config/clipy-local/config.json` |

`CLIPY_LOCAL_CONFIG` points Clipy at another file. Environment variables
override the file for one run:

| Variable | Overrides |
|---|---|
| `CLIPY_MODEL_PROVIDER` | `model.preset` (`ollama`, `lmstudio`, ...) |
| `CLIPY_MODEL` | `model.model` |
| `CLIPY_MODEL_BASE_URL` | `model.baseUrl` |
| `CLIPY_TRANSCRIBE` | `transcription.kind` (`local`) |
| `CLIPY_TRANSCRIBE_MODEL` | `transcription.model` (`english-fast`, `multilingual`) |

## 3. Record or import

```bash
clipy record --local --mic --max 120          # record the screen with your voice
clipy context import demo.mp4 --local          # or import a video file
```

Each prints the path of `recording.arec`, the file you give your agent.

## 4. Confirm nothing leaves your machine

**Check the settings.** `clipy local status` says where each part runs:

```text
PASS  local config    moments: ollama: qwen2.5:3b at 127.0.0.1:11434 (on this machine) · transcription: local model english-fast (on this machine, the audio never leaves it)
```

If the moments part names another host, the transcript text goes to that
host. If transcription names a provider, the audio goes there.

**Read the recording.** The "Evidence boundaries" section of
`recording.arec` says what was sent where for that take. With a local model
it names only the model server. If the model failed, "Capture gaps" says so
and the moments come from rules only.

**Switch the network off.** After the one-time downloads, turn off Wi-Fi
(or unplug the cable), keep Ollama or LM Studio running, and import a video
with speech in it:

```bash
clipy context import demo.mp4 --local --json
```

With everything local, it finishes with `"planner":"rules+model"`, no
`modelFallback`, a `local:english-fast` transcript and no warnings. A step
that still needs the network fails here, so a clean run shows nothing did.

See [Where your data goes](../README.md#where-your-data-goes) for the other
choices.
