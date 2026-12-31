![offline-stt icon: a tin-can telephone whose string lies as the written word hi](assets/icon-github.png)

# Offline STT

Turns audio or video into text or subtitles offline with a speech engine already installed on your computer, and keeps a dictation dictionary accurate. The skill is text only: it ships no program, downloads nothing, installs nothing and sends nothing itself; words added to the dictionary of STT go to your other Macs through your iCloud, as in STT. It runs `stt-cli`, `whisper-cli` or `faster-whisper`, and `ffmpeg` to convert sound, on files you name.

## Set up a speech engine

Once, by you: the skill itself installs and downloads nothing. One of these is enough.

- Mac with Apple Silicon: [STT 0.17](https://github.com/geragarazagh/stt/releases/tag/v0.17), a free MIT app by the author of this skill. Download `STT.dmg` from that release (SHA-256 `f91638befcfb4f64615d1ba80c705c26cf3cec851fca41b63d14c11d3a1692a4`), open it, and pick a model in its Settings window.
- Any Mac, Linux: [whisper.cpp](https://github.com/ggml-org/whisper.cpp) from your package manager or its releases, with one of its `ggml-*.bin` models in `~/.local/share/whisper/`, and ffmpeg.
- Windows, Linux: [faster-whisper 1.2.1](https://pypi.org/project/faster-whisper/1.2.1/) from PyPI in its own Python environment, and a model beside it:

  ```sh
  python3 -m venv ~/.local/share/faster-whisper
  cd ~/.local/share/faster-whisper
  bin/pip install "faster-whisper==1.2.1" "av<18"
  bin/python3 -c "from faster_whisper import download_model; download_model('large-v3-turbo', output_dir='model')"
  ```

  On Windows `python` in place of `python3` in the first line, then `Scripts\pip` and `Scripts\python`.
