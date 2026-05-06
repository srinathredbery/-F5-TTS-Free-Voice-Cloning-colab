# 🎙️ F5-TTS Voice Cloning Studio — Google Colab Notebook

Clone any voice in seconds using **F5-TTS** — completely free, runs in Google Colab,
no local GPU or installation required.

> **Give it 10–15 seconds of any voice. Type your text. Download clean audio.**

---

## ✨ Features

- 🎤 **One-click audio upload** — WAV, MP3, M4A, OGG, FLAC supported
- ✂️ **Auto-trim** — reference audio is automatically trimmed to optimal 12 seconds
- 🔊 **Instant preview** — hear the trimmed reference and generated output right in the notebook
- 🧹 **Clean output** — generated voice only, no reference audio mixed in
- ⬇️ **Working download button** — base64 encoded, no localhost redirect issues
- ⚡ **Speed control** — slow down or speed up the generated speech (0.5x – 2.0x)
- 📋 **Batch generation** — generate multiple lines and merge into one file
- 🆓 **100% free** — runs on Google Colab's free T4 GPU

---

## 🚀 Quick Start

### 1. Open in Google Colab
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](YOUR_COLAB_LINK_HERE)

### 2. Enable GPU
```
Runtime → Change runtime type → Hardware accelerator → T4 GPU
```

### 3. Run the cells in order

| Cell | What it does | Run time |
|------|-------------|----------|
| Cell 1 | Install F5-TTS, FFmpeg, audio tools | ~3 min |
| Cell 2 | Load the model into memory | ~30 sec |
| Cell 3 | Open the full UI (upload · generate · download) | instant |
| Cell 4 | Batch generate multiple lines *(optional)* | varies |

> ⚠️ **Cells 1 and 2 only need to be run once per session.**
> After that you can re-run Cell 3 as many times as you like.

---

## 🖥️ UI Walkthrough

Once you run **Cell 3**, a full interface appears inside the notebook:

```
┌──────────────────────────────────────────────┐
│  🎙️ F5-TTS Voice Cloning Studio              │
├──────────────────────────────────────────────┤
│  🎤 Step 1 — Upload Reference Audio          │
│  [ Choose File ]                             │
│  ✅ yourfile.wav → trimmed to 12s            │
│  🔊 [preview player]                         │
├──────────────────────────────────────────────┤
│  ✏️ Step 2 — Enter Text to Generate          │
│  ┌──────────────────────────────────────┐    │
│  │ Type your text here...               │    │
│  └──────────────────────────────────────┘    │
│  Speed: ──●──────── 1.0                      │
├──────────────────────────────────────────────┤
│  🚀 Step 3 — Generate & Download             │
│  [ 🎙️ Generate Speech ]                     │
│  🔊 [output preview player]                  │
│  [ ⬇️ Download output_clean.wav ]           │
└──────────────────────────────────────────────┘
```

---

## 🎯 Tips for Best Results

| Tip | Details |
|-----|---------|
| **Reference audio length** | 10–12 seconds is the sweet spot |
| **Audio quality** | Quiet room, no background music, no echo |
| **Leave Reference Text blank** | Auto-transcription via Whisper works great |
| **Text length** | Keep under 200 words per generation for best quality |
| **Natural pauses** | Use commas and full stops — the model respects punctuation |
| **Long scripts** | Break into 2–3 sentence chunks and use batch mode |

---

## 🐛 Common Errors & Fixes

### `RuntimeError: The size of tensor a must match tensor b`
Your reference audio is too long. The notebook auto-trims to 12 seconds,
but if you bypassed Cell 3 and used a long audio file directly, this will happen.
**Fix:** Always run Cell 3 to upload and auto-trim your audio.

### No GPU / slow generation
You are on CPU mode.
**Fix:** Go to `Runtime → Change runtime type → T4 GPU` and restart the session.

### Download button not working
If you are using an older version of the notebook that uses `FileLink`,
it redirects to localhost which does not work in Colab.
**Fix:** This notebook uses base64 download links — no localhost issues.

### Model not found error
The model is loading for the first time and downloading weights (~1.2 GB).
**Fix:** Wait for Cell 2 to fully complete before running Cell 3.

---

## 📁 Output Files

| File | Description |
|------|-------------|
| `/content/ref_audio_trimmed.wav` | Your trimmed reference audio |
| `/content/output_clean.wav` | Generated speech (single run) |
| `/content/batch_output/line_01.wav` | Individual batch lines |
| `/content/batch_output/combined_all.wav` | All batch lines merged |
| `/content/f5tts_output.zip` | Zipped batch output for download |

---

## 🧠 How It Works

F5-TTS is a **zero-shot voice cloning** model. Zero-shot means it does not need
to be trained or fine-tuned on your voice — it learns everything it needs from
the short reference clip at inference time.

Under the hood it uses a **Flow Matching** based architecture (hence F5) to
generate a mel spectrogram conditioned on the reference audio, which is then
converted to a waveform using the **Vocos** vocoder.

The key difference from using the default Gradio WebUI:

| | Default WebUI | This Notebook |
|--|---------------|---------------|
| Output audio | Reference + generated mixed | Generated only ✅ |
| Download | Localhost redirect (broken) | Base64 direct download ✅ |
| Reference length | Manual | Auto-trimmed to 12s ✅ |

---

## 📦 Dependencies

All installed automatically in Cell 1:

- [F5-TTS](https://github.com/SWivid/F5-TTS) — core model
- [FFmpeg](https://ffmpeg.org/) — audio processing
- [pydub](https://github.com/jiaaro/pydub) — audio trimming and merging
- [soundfile](https://python-soundfile.readthedocs.io/) — WAV file handling
- [ipywidgets](https://ipywidgets.readthedocs.io/) — in-notebook UI

---

## 🙏 Credits

- **F5-TTS** model by [SWivid](https://github.com/SWivid/F5-TTS)
- **Vocos** vocoder by [charactr-platform](https://huggingface.co/charactr/vocos-mel-24khz)
- Colab notebook, UI, and fixes by **[Your Name / Channel Name]**

---

## 📄 License

This notebook is free to use and share.
The underlying F5-TTS model is released under the
[CC BY-NC 4.0 License](https://creativecommons.org/licenses/by-nc/4.0/) —
**non-commercial use only.**

---

## ⭐ If this helped you

- Leave a ⭐ on this repo
- Subscribe to the YouTube channel → [YOUR CHANNEL LINK]
- Connect on LinkedIn → [YOUR LINKEDIN LINK]

---

*Made with ❤️ — feel free to share and tag me if you use it!*
