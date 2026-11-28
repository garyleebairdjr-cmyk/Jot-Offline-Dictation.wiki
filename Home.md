# Jot: discreet, offline note-taking by voice

Jot turns an Android phone, or a Windows or Linux computer, into a quiet note-taker. It listens to a
lecture, class, meeting or conversation and writes down what it hears as plain text files in a
folder. Afterwards you hand those files to another app, an AI assistant or a bot to summarise them,
make study notes, answer questions or build flashcards.

> **Jot works with no internet connection.** Speech recognition happens on the device itself.
> Nothing is uploaded, and there's no account, no cloud service and no subscription. The Android app
> doesn't even have permission to use the network. It works the same in airplane mode, in a basement
> lecture hall or anywhere without signal.

<p align="center">
  <img src="images/main-screen.png" width="240" alt="Jot main screen">
  &nbsp;
  <img src="images/listening.png" width="240" alt="Jot listening with live text on">
</p>

## Who it's for

Jot is built for people who benefit from a note-taking aid, used **without drawing attention**:

- students in lectures, seminars, tutorials and labs;
- people with hearing loss, or with memory, attention, processing, motor or learning disabilities
  (for example ADHD, dyslexia, dyspraxia, autism, acquired brain injury, long COVID);
- anyone who wants a written record of a meeting, appointment or conversation to go over later.

Discreet by design: a plain name and icon, a dark screen that says only "On" or "Off", a silent
notification hidden from the lock screen, and controls that work without opening the app. It keeps
going with the screen off and the phone in a pocket.

## Where to start

| I want to… | Page |
|---|---|
| Install Jot on my phone | [[Installing on Android]] |
| Learn the settings and discreet controls | [[Using Jot on Android]] |
| Use it on a laptop or desktop | [[Windows and Linux]] |
| Turn an existing recording into notes, more accurately | [[Whisper for Recordings]] |
| Get my notes into ChatGPT, Claude, Copilot, NotebookLM or another app | [[Sharing Notes with AI and Apps]] |
| Understand what's in a transcript file | [[Transcript Format]] |
| Get better results | [[Accuracy and Tips]] |
| Know what's allowed, and keep notes private | [[Privacy and Recording Laws]] |
| Fix a problem | [[Troubleshooting and FAQ]] |
| Build it myself or contribute | [[Building from Source]], [[How Jot Works]] |

## At a glance

| | |
|---|---|
| Platforms | Android 10+; Windows and Linux (Python 3.9+) |
| Internet | Only to download the app or models once. Never while taking notes. |
| Speech recognition | [Vosk](https://alphacephei.com/vosk/) (offline, streaming), English included; 20+ languages available |
| Punctuation | Small offline model adds punctuation and capitals (English) |
| Optional extra | Whisper (offline) for re-transcribing recordings on a computer |
| Output | Plain UTF-8 `.txt` files, one sentence per line with a timestamp, plus an unedited `.raw.txt` |
| Accuracy (test passage) | 96–97% live; 98.8% with Whisper on a recording. Lower in noisy rooms; see [[Accuracy and Tips]] |
| Cost and licence | Free, open source, [MIT licence](https://github.com/garyleebairdjr-cmyk/Jot-Offline-Dictation/blob/main/LICENSE) |

Source code, issues and releases: <https://github.com/garyleebairdjr-cmyk/Jot-Offline-Dictation>

This wiki describes **Jot 1.1**.
