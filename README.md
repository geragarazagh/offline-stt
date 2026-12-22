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

- Mac with Apple Silicon: [STT 0.15](https://github.com/geragarazagh/stt/releases/tag/v0.15), a free MIT app by the author of this skill. Download `STT.dmg` from that release (SHA-256 `37e415c58e63cb02477eb186a3560ac382ab4039992824fe232ab81eef97af3e`), open it, and pick a model in its Settings window.
- Any Mac, Linux: [whisper.cpp](https://github.com/ggml-org/whisper.cpp) from your package manager or its releases, with one of its `ggml-*.bin` models in `~/.local/share/whisper/`, and ffmpeg.
- Windows, Linux: [faster-whisper 1.2.1](https://pypi.org/project/faster-whisper/1.2.1/) from PyPI in its own Python environment, and a model beside it:

  ```sh
  python3 -m venv ~/.local/share/faster-whisper
  cd ~/.local/share/faster-whisper
  bin/pip install "faster-whisper==1.2.1" "av<18"
  bin/python3 -c "from faster_whisper import download_model; download_model('large-v3-turbo', output_dir='model')"
  ```

  On Windows `python` in place of `python3` in the first line, then `Scripts\pip` and `Scripts\python`.
