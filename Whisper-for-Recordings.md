# Whisper for Recordings

`desktop/retranscribe.py` turns an **existing recording** into a Jot-style transcript using
OpenAI's Whisper speech model, running **offline on your computer** through
[faster-whisper](https://github.com/SYSTRAN/faster-whisper). It's an optional extra:

- **Live note-taking** (phone or `jot.py`) uses Vosk: it's fast, streams as people speak, and runs on a phone.
- **Whisper** is more accurate, but it works on 30-second chunks of audio, so it can't stream live.
  Use it afterwards on a recording, for example from a voice-recorder app or a recorded online class.

The phone app doesn't use Whisper and doesn't keep audio.

## Setup (once, needs internet)

From the `desktop` folder, with the environment active (see [[Windows and Linux]]):

```bash
pip install -r requirements-whisper.txt
python fetch_models.py --whisper base.en
```

| Model | Download | Speed on a test laptop* | Notes |
|---|---|---|---|
| `tiny.en` | 75 MB | 0.07 × real time | Fastest; fine for clear audio |
| `base.en` | 141 MB | 0.09 × real time | **Default**: a good balance |
| `small.en` | 464 MB | 0.23 × real time | Best for noisy or difficult recordings |

\* 12-thread Linux laptop. 0.09 × real time means about 5 minutes for an hour of audio. Older or
smaller computers are slower.

## Use

```bash
python retranscribe.py lecture.mp3
```

writes `lecture.whisper.txt` next to the recording:

```
# Jot transcript (Whisper re-transcription of a recording)
# source: lecture.mp3 (00:00:50 long)
# speech model: faster-whisper base.en (int8, offline)
# times: from the start of the recording (00:00:00)

[00:00:00] Good morning, everyone.
[00:00:01] Thanks for coming in early today.
[00:00:07] On Monday, we will meet with a new client at 10 in the morning.
...
```

| Option | What it does |
|---|---|
| `--start "2026-11-27 14:03"` | Show clock times (14:03:00, 14:03:01 …) instead of times from 00:00:00 |
| `--model tiny.en` / `small.en` | Use another model (download it first with `fetch_models.py --whisper NAME`) |
| `--out FOLDER` | Write the `.whisper.txt` files somewhere else |
| `--pause SECONDS` | Silence that starts a new line (default 1.5) |
| `--threads N` | Limit CPU threads (default: all) |

Several files at once: `python retranscribe.py week1.m4a week2.m4a week3.m4a`.

Reads **mp3, m4a, wav, ogg, flac, opus, webm, mp4** and most other audio and video formats. No
ffmpeg is needed.

## How much better is it?

On the same 169-word test passage:

| | Word accuracy |
|---|---|
| Live Jot (Vosk) on the laptop | 97.0% |
| Whisper tiny.en, base.en or small.en | **98.8%** |

Whisper fixes the typical live mistakes, such as "attend" → "at 10", "said to me" → "send it to
me" and "the good one" → "a good one". Its remaining differences were "10" for "ten" and "a new
client" for "the new client". On clean audio all three model sizes score the same; the bigger models
pay off on noisy recordings.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Whisper isn't installed` | `pip install -r requirements-whisper.txt` in the active environment |
| `No Whisper model in …` | `python fetch_models.py --whisper base.en` (or the model you asked for) |
| `TypeError: open() got an unexpected keyword argument 'metadata_errors'` | A too-new PyAV: `pip install "av<16"` (the requirements file pins this) |
| Very slow | Try `--model tiny.en`; close other heavy programs |
| Repeated or invented sentences in long silences | A known Whisper quirk; voice-activity filtering is on to reduce it. Check against the live Jot transcript if something looks odd. |
