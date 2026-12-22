<picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-github-dark.png"><img src="assets/icon-github.png" width="128" alt="offline-stt icon: the microphone of the dictation key"></picture>

# Offline STT

Turns audio or video into text or subtitles offline with local speech models, and keeps a dictation dictionary accurate.

## Install

Terminal agents:

```sh
npx skills add geragarazagh/offline-stt -g
```

Claude Code:

```sh
claude plugin marketplace add geragarazagh/offline-stt
claude plugin install offline-stt@offline-stt
```

Gemini CLI:

```sh
gemini extensions install https://github.com/geragarazagh/offline-stt
```

Any other agent: paste the text of [`SKILL.md`](skills/offline-stt/SKILL.md) into its instructions.

## Set up a speech engine

Once, by you: the skill itself installs and downloads nothing. One of these is enough.

- Mac with Apple Silicon: [STT 0.14](https://github.com/geragarazagh/stt/releases/tag/v0.14), a free MIT app by the author of this skill. Download `STT.dmg` from that release (SHA-256 `4f35ef04581ee81acd90059741904d836c7c311d87e741e8d447281a87ea7b04`), open it, and pick a model in its Settings window.
- Any Mac, Linux: [whisper.cpp](https://github.com/ggml-org/whisper.cpp) from your package manager or its releases, with one of its `ggml-*.bin` models in `~/.local/share/whisper/`, and ffmpeg.
- Windows, Linux: [faster-whisper 1.2.1](https://pypi.org/project/faster-whisper/1.2.1/) from PyPI in its own Python environment, `~/.local/share/faster-whisper`.
