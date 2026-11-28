# Sharing Notes with AI and Apps

Jot does one job: it records the words. Other tools turn those words into something useful, such as
summaries, study notes, flashcards, action lists or answers to questions. Because Jot writes plain
UTF-8 text files, any app, AI assistant or script can read them.

## 1. Getting the files where you need them

| Method | Internet needed? | Good for |
|---|---|---|
| **Share from the phone**: Files app → Documents → Jot → long-press a file → **Share** | Depends on the app you share to | One-off: send a lecture to an AI app, email or notes app |
| **[Syncthing](https://syncthing.net/)**: syncs `Documents/Jot` to your computer | **No**, works over local Wi-Fi | Keeping everything private and automatic |
| **Cloud drive app** (Google Drive, OneDrive, Dropbox) syncing `Documents/Jot` | Yes | Easy access from anywhere, if you're happy for notes to go to that provider |
| **USB cable**: phone → computer → `Internal storage/Documents/Jot` | No | Occasional copying |
| **Obsidian / Logseq vault**: point the vault at, or sync it with, `Documents/Jot` | No | Linking lecture notes to your own notes |
| **Choose save folder** in Jot → a folder your sync app already watches | Depends | Skipping a step |

On a computer running the desktop version, notes are already in `Documents/Jot` or the `--out` folder.

> Sharing a transcript with an online AI service sends its contents to that service. Jot itself
> never does; it can't. Check that you're allowed to share what was said. See
> [[Privacy and Recording Laws]].

## 2. Using an AI assistant

Upload or paste a transcript into an AI assistant such as Claude, ChatGPT, Copilot, Gemini or
NotebookLM, then ask for what you need. Prompts that work well:

**Study notes from a lecture**
> This is an automatic transcript of a university lecture on [subject]. It was made by speech
> recognition, so correct obvious mis-heard words from context. Ignore lines starting with `#`.
> Write clear study notes with headings, key terms with definitions, and examples. Then list
> anything the lecturer said about assignments, deadlines, readings or the exam.

**Revision**
> From these lecture transcripts, write 15 exam-style questions with model answers, and a one-page
> summary of the main ideas.

**Flashcards**
> Make Anki-style flashcards (front;back, one per line) from the key facts and definitions in this transcript.

**Meetings**
> Summarise this meeting transcript: decisions made, action items with who and when, and open
> questions. Timestamps are when each line was said.

**Catch up on what you missed**
> I lost focus around 14:20 in this lecture. Explain what was covered from 14:15 to 14:35 in simple terms.

**Accessibility**
> Rewrite this transcript as short, plain-English bullet points, one idea per bullet, keeping all
> dates and numbers.

Tips:
- **Use the timestamps.** Every line starts with the time it was said, so you can ask about a time
  range or match the notes with slides.
- **The `#` lines** describe the recording (time, model, microphone level). Tell the AI to ignore
  them, or use them as context: "very quiet" in the header means expect more errors.
- **Mis-heard words** are normal in automatic transcripts. Asking the AI to "correct obvious speech
  recognition errors from context" helps a lot.
- **Exact wording:** the `.raw.txt` file beside each transcript has the recognizer's unedited words,
  before punctuation and clean-up.
- **A whole course:** many assistants accept several files at once, or a project or notebook of
  sources. Name the files by subject when you copy them over, e.g. `BIO101_2026-11-27_14-03-22.txt`.
- **Short files during a lecture:** set **New file every** to **2 min** (phone) or `--rollover 2`
  (desktop), and a synced folder gets a fresh file every two minutes, so a tool can follow along
  while the lecture is still going.

## 3. Bots and scripts

Files are easy to process automatically:

- Names are `YYYY-MM-DD_HH-MM-SS.txt` (start time); the `.raw.txt` twin has the same name.
- Lines are `[HH:MM:SS] text`; header and footer lines start with `# `.
- Files are append-only while Jot is running and are flushed line by line. A file is finished when
  its footer (`# ended: …`) appears.

A minimal Python example that reads every finished transcript in a folder:

```python
import re
from pathlib import Path

folder = Path.home() / "Documents" / "Jot"
for f in sorted(folder.glob("*.txt")):
    if f.name.endswith((".raw.txt", ".whisper.txt")):
        continue
    text = f.read_text(encoding="utf-8")
    if "# ended:" not in text:
        continue  # still being written
    lines = [(m[1], m[2]) for m in re.finditer(r"^\[(\d\d:\d\d:\d\d)\] (.*)$", text, re.M)]
    print(f.name, len(lines), "lines")
    # ...send `lines` to your summariser, search index, chatbot, etc.
```

Ideas: a script that files each class into a folder by timetable; a local AI (for example with
Ollama) that summarises new files without anything leaving your computer; a search index over a
semester of lectures; a bot that posts action items from meetings to your to-do app.

See [[Transcript Format]] for every field.
