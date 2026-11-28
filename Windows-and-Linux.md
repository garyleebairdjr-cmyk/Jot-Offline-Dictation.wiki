# Windows and Linux

The desktop version of Jot is a single Python script, `desktop/jot.py`, that writes **exactly the same
files** as the phone. Use it on a laptop in lectures, at your desk in online meetings or classes
(with the laptop's microphone), or to transcribe recordings you already have.

Like the phone app it is **fully offline**: you download the models once, and after that it never
uses the internet. We checked this by running it on Linux with networking switched off entirely.

> Tested on Linux. It is written to work on Windows too, but hasn't been tested there yet. Please
> [report](https://github.com/garyleebairdjr-cmyk/Jot-Offline-Dictation/issues) how it goes.

## One-time setup

You need **Python 3.9 or newer**.
- **Windows:** install from [python.org](https://www.python.org/downloads/) and tick **Add
  python.exe to PATH** in the installer.
- **Linux:** Python is usually installed. For the microphone you may also need PortAudio:
  `sudo apt install libportaudio2` (Debian/Ubuntu) or `sudo dnf install portaudio` (Fedora).

Then get the code (the green **Code → Download ZIP** button on GitHub, or `git clone`), open a
terminal in the `desktop` folder and run:

```bash
python -m venv .venv
# Windows:  .venv\Scripts\activate
# Linux:    source .venv/bin/activate
pip install -r requirements.txt
python fetch_models.py
```

`fetch_models.py` downloads the English speech model (40 MB) and the punctuation model (7.5 MB, its
checksum is verified) into `desktop/models/`. Options:

| Command | Downloads |
|---|---|
| `python fetch_models.py` | Small English model + punctuation (recommended) |
| `python fetch_models.py --large` | More accurate English model (128 MB, needs ~2 GB RAM) + punctuation |
| `python fetch_models.py --model vosk-model-fr-0.22` | Any model from [alphacephei.com/vosk/models](https://alphacephei.com/vosk/models) |
| `python fetch_models.py --whisper base.en` | Only the optional Whisper model, see [[Whisper for Recordings]] |

## Taking notes

Activate the environment (`.venv\Scripts\activate` or `source .venv/bin/activate`), then:

```bash
python jot.py
```

It prints `Jot is listening. Saving to …` and a running line count. Press **Ctrl+C** to stop: the
current sentence is finished and the file is closed. Notes go to **Documents/Jot** in your home
folder (`C:\Users\<you>\Documents\Jot` on Windows, `~/Documents/Jot` on Linux).

### All options

| Option | What it does |
|---|---|
| `--show` | Print each line as it is written (default: only a line count, so the screen gives little away) |
| `--quiet` | Print nothing at all |
| `--out FOLDER` | Save somewhere else, e.g. `--out "D:\Class notes\Biology"` or a synced folder |
| `--list-devices` | List microphones with their numbers |
| `--device N` | Use microphone number N (or part of its name) |
| `--pause SECONDS` | Silence that starts a new line (default 1.5) |
| `--rollover MINUTES` | New file every N minutes (default 60; `2` for short files during a long lecture; `0` = one file per session) |
| `--no-punct` | Write the recognizer's plain words (use for languages other than English) |
| `--model FOLDER`, `--punct FOLDER` | Use models from another folder |
| `--wav FILE` | Transcribe a 16 kHz mono WAV file instead of the microphone |
| `--fast` | With `--wav`: as fast as possible instead of real time |
| `--stop` | Stop a Jot running in the background |

## Running in the background (no window)

| | Start | Stop |
|---|---|---|
| Windows | double-click `jot.bat`, or run `jot.bat` (options work too, e.g. `jot.bat --rollover 2`) | `jot.bat --stop` |
| Linux | `./jot.sh` | `./jot.sh --stop` |

The launchers use the `.venv` folder automatically if it exists. `--stop` asks the running Jot to
finish its current line and close its files properly. Stopping by killing the process also keeps
everything already written, because every line is saved as soon as it's made, but the file then has
no closing footer.

**Start automatically when you log in:** on Windows, press Win+R, type `shell:startup`, and put a
shortcut to `jot.bat` there. On Linux, add `jot.sh` to your desktop's *Startup Applications*. Think
about whether you really want it always listening; see [[Privacy and Recording Laws]].

## Choosing a microphone

```bash
python jot.py --list-devices
```

shows something like:

```
   0 HDA Intel PCH: ALC257 Analog (hw:0,0), ALSA (2 in, 2 out)
>  4 pulse, ALSA (32 in, 32 out)
   7 USB Microphone, ALSA (1 in, 0 out)
```

Pick an input (`in` above 0) with `--device 7` or `--device "USB Microphone"`. A USB or headset
microphone close to the speaker beats a laptop's built-in one. To capture an online class, use the
microphone near your speakers or a loopback/"stereo mix" device if your system has one.

## Transcribing an existing recording

```bash
python jot.py --wav lecture.wav --fast
```

The file must be 16 kHz mono 16-bit WAV. Convert other formats with
[ffmpeg](https://ffmpeg.org/): `ffmpeg -i lecture.mp3 -ar 16000 -ac 1 lecture.wav`. For better
accuracy and no conversion step, use [[Whisper for Recordings]] instead.

## Running the tests

```bash
python -m unittest test_jot      # 19 tests: line building, clean-up rules, level meter
```
