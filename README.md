![offline-stt icon: the microphone of the dictation key](assets/icon-github.png)

# Offline STT

Turns audio or video into text or subtitles offline with a speech engine already installed on your computer, and keeps a dictation dictionary accurate. The skill is text only: it ships no program, downloads nothing, installs nothing and sends nothing. It runs `stt-cli`, `whisper-cli` or `faster-whisper`, and `ffmpeg` to convert sound, on files you name.

## Set up a speech engine

Once, by you: the skill itself installs and downloads nothing. One of these is enough.

- Mac with Apple Silicon: [STT 0.14](https://github.com/geragarazagh/stt/releases/tag/v0.14), a free MIT app by the author of this skill. Download `STT.dmg` from that release (SHA-256 `4f35ef04581ee81acd90059741904d836c7c311d87e741e8d447281a87ea7b04`), open it, and pick a model in its Settings window.
- Any Mac, Linux: [whisper.cpp](https://github.com/ggml-org/whisper.cpp) from your package manager or its releases, with one of its `ggml-*.bin` models in `~/.local/share/whisper/`, and ffmpeg.
- Windows, Linux: [faster-whisper 1.2.1](https://pypi.org/project/faster-whisper/1.2.1/) from PyPI in its own Python environment, `~/.local/share/faster-whisper`.
