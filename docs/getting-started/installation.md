# Installation

Rawi runs natively on **macOS** (Apple Silicon or Intel), **Windows** and **Linux**, or anywhere
Docker runs.
Models are not bundled: `rawi pull` downloads them on demand into `~/.rawi` (change this with
[`RAWI_HOME`](../reference/configuration.md)).

## What you need

Two tools, on every system: **uv**, which installs Rawi along with a suitable Python, and
**ffmpeg**, which reads and writes mp3, opus, aac, m4a and webm audio.

| | uv | ffmpeg |
| --- | --- | --- |
| macOS | `brew install uv` | `brew install ffmpeg` |
| Linux | <code>curl -LsSf https://astral.sh/uv/install.sh &#124; sh</code> | `sudo apt-get install ffmpeg` (Debian / Ubuntu) |
| Windows | `winget install --id=astral-sh.uv -e` | `winget install --id=Gyan.FFmpeg -e` |

Prefer pip? Then you need Python 3.10 or newer (3.11 recommended) instead of uv. After installing a
tool on Windows, open a new PowerShell window so it's found.

## Install Rawi

The commands are the same on macOS, Linux and Windows.

=== "uv (recommended)"

    ```bash
    uv tool install rawi-speech
    rawi version
    ```

    `uv tool install` puts the `rawi` command on your `PATH`. If your shell can't find it, run
    `uv tool update-shell` and open a new terminal.

=== "pip"

    ```bash
    python3 -m venv ~/.venvs/rawi              # Windows: python -m venv ~/.venvs/rawi
    source ~/.venvs/rawi/bin/activate          # Windows: ~/.venvs/rawi/Scripts/Activate.ps1
    pip install rawi-speech
    rawi version
    ```

    The virtual environment keeps Rawi apart from your system Python. Activate it again in every
    new terminal. If PowerShell refuses to run the activate script, run
    `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once.

### Good to know

- Models are stored in `~/.rawi` (`%USERPROFILE%\.rawi` on Windows).
- On Apple Silicon, the Cohere and Qwen3 models use the Apple GPU (MPS) when available. Whisper
  and the TTS models run on the CPU, which is already fast on M-series chips.
- `--play` only works on macOS. Elsewhere, open the file instead, for example `start hello.wav`
  on Windows.
- In PowerShell, type `curl.exe` instead of `curl` (an alias for `Invoke-WebRequest`) when you
  try the API examples.
- Plan for about 150 MB for Rawi itself, plus 110 MB to 4 GB for each model you pull. Most models
  need 2 GB of free memory; `whisper-large-v3`, `whisper-dialectal`, `qwen3-asr`, `sirocco-asr`
  and `cohere-ar` want 8 GB or more.

## Docker

```bash
docker build -f docker/Dockerfile -t rawi .        # from a clone of the repository
docker run -d --name rawi -p 11435:11435 -v rawi-data:/data rawi
docker exec rawi rawi pull tiny-voca-ar
```

Prebuilt images (`ghcr.io/omarsalah26/rawi:latest` and `:cohere`) are published when a release
is tagged. See the [Docker guide](../guides/docker.md) for Compose, Open WebUI, and the Cohere
image.

## Optional extras

The base install runs these models with no PyTorch: `tiny-voca-ar`, `tiny-voca-ar-v2`,
`tiny-voca-saudi`, `tiny-voca-ar-en`, `supertonic-3` and every Whisper model. The other models
need an extra set of dependencies that includes PyTorch (roughly 1 to 3 GB each):

| Extra | Unlocks | Install |
| --- | --- | --- |
| `qwen` | `qwen3-asr` | `uv tool install --force "rawi-speech[qwen]"` |
| `sirocco` | `sirocco-asr` (non-commercial) | `uv tool install --force "rawi-speech[sirocco]"` |
| `qwencleo` | `qwencleo-asr` (pins transformers 4.57, so not with `qwen`, `cohere`, `sirocco`, `omnivoice`, `mlx`) | next release (until then: `uv tool install --force "rawi-speech[qwencleo] @ git+https://github.com/OmarSalah26/RAWI"`) |
| `nemo` | `egytalk-asr` (NVIDIA NeMo; not with `mlx`) | next release (until then: `uv tool install --force "rawi-speech[nemo] @ git+https://github.com/OmarSalah26/RAWI"`) |
| `cohere` | `cohere-ar` (gated, also needs `HF_TOKEN`) | `uv tool install --force "rawi-speech[cohere]"` |
| `f5` | `silma-tts`, `habibi-msa`, `habibi-egy`, `habibi-irq`, `habibi-mar`, `habibi-alg`, and the non-commercial `habibi`, `habibi-sau`, `habibi-uae`, `arabic-f5` | `uv tool install --force "rawi-speech[f5]"` |
| `kokoro` | `nabra` (bundles espeak-ng, GPL-3.0) | `uv tool install --force "rawi-speech[kokoro]"` |
| `voxcpm` | `voxcpm2` | `uv tool install --force "rawi-speech[voxcpm]"` |
| `chatterbox` | `chatterbox-ar`, `lahgtna`, `lahgtna-v0` | see below: install it on its own |
| `xtts` | `xtts-v2`, `fasih` (non-commercial) | `uv tool install --force "rawi-speech[xtts]"` |
| `speecht5` | `speecht5-ar` (non-commercial) | `uv tool install --force "rawi-speech[speecht5]"` |
| `omnivoice` | `omnivoice` (non-commercial) | `uv tool install --force "rawi-speech[omnivoice]"` |
| `mlx` | `voxtral-tts`, `higgs-tts-3`, `fish-s2-pro` (Mac with Apple Silicon only) | `uv tool install --force "rawi-speech[mlx]"` |
| `all` | `cohere` + `qwen` | `uv tool install --force "rawi-speech[all]"` |

Combine extras with commas, for example `uv tool install --force "rawi-speech[qwen,f5,kokoro]"`.
With pip, use the same names in your activated environment: `pip install "rawi-speech[f5]"`.

If you try a model whose extra is missing, Rawi stops and prints the exact install command.

!!! note "Extras that can't be combined"
    `chatterbox` can't share an install with any other extra (see below), and `mlx` can't be
    combined with `f5` or `voxcpm`. Everything else mixes freely.

### Chatterbox in its own environment

`rawi[chatterbox]` pins its own versions of PyTorch and Transformers, so it can't be installed
together with any other extra. Run it in a separate environment; it shares your downloaded models
because both use the same `~/.rawi`:

```bash
# one-off runs, no install needed
uvx --from "rawi-speech[chatterbox]" rawi run chatterbox-ar "مرحبا بكم" -o hi.wav -y

# or a dedicated virtualenv with its own `rawi serve`
uv venv ~/.venvs/rawi-chatterbox
uv pip install --python ~/.venvs/rawi-chatterbox "rawi-speech[chatterbox]"
~/.venvs/rawi-chatterbox/bin/rawi serve --port 11436
```

### Gated models and `HF_TOKEN`

`cohere-ar` is gated on Hugging Face: you must accept its terms before you can download it.

1. Sign in at [huggingface.co](https://huggingface.co) and open
   [CohereLabs/cohere-transcribe-arabic-07-2026](https://huggingface.co/CohereLabs/cohere-transcribe-arabic-07-2026).
   Accept the terms.
2. Create a read token at [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens).
3. Make it available to Rawi:

    ```bash
    export HF_TOKEN=hf_...            # add to ~/.zshrc or ~/.bashrc to keep it
    rawi pull cohere-ar
    ```

The token is only used to download. Transcription itself runs offline.

## Upgrading and uninstalling

```bash
uv tool upgrade rawi-speech      # pip: pip install --upgrade rawi-speech
uv tool uninstall rawi-speech    # pip: delete the ~/.venvs/rawi folder
rm -rf ~/.rawi                   # also delete downloaded models and settings
```

## Next steps

- [Quick start](quickstart.md): speak and transcribe your first Arabic sentence.
- [Model catalog](../reference/models.md): pick the right model for your machine.
