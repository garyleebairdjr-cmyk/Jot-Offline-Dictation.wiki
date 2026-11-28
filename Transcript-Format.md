# Transcript Format

## Files

| File | Contents |
|---|---|
| `2026-11-27_14-03-22.txt` | The clean transcript: punctuation and capitals, about one sentence per line, stray noise words left out |
| `2026-11-27_14-03-22.raw.txt` | Exactly what the recognizer produced, every word, one line per utterance, no punctuation (only when **Add punctuation and capitals** is on) |
| `lecture.whisper.txt` | From the optional [[Whisper for Recordings]] step |

- Names are the **start time** of the file, so they sort in order.
- A file is only created once there's something to write, so starting and stopping in silence leaves nothing behind.
- A long session is split into a new file every **New file every** minutes (default 60).
- Every line is written to storage immediately. If the phone dies or the app is killed, everything up
  to the last line is kept.
- Plain UTF-8 text with Unix line endings.

## Example

Real output from the phone. This test fed a recorded passage in place of the microphone; a live
session says `audio: microphone (VOICE_RECOGNITION source), 16000 Hz mono 16-bit` instead, and its
levels are those of the room.

```
# Jot transcript
# started: 2026-11-27T21:43:07-07:00
# speech model: vosk-model-small-en-us-0.15 (Vosk); punctuation: sherpa-onnx-online-punct-en-2024-08-06 (int8)
# audio: test file passage16.wav (real-time), 16000 Hz mono 16-bit
# mic level at start of file: speech -10 dBFS, background -100 dBFS, peak 0 dBFS, clipped 0.00% (ok)
# lines: about one sentence each (10 s at most) as [HH:mm:ss] text; a pause over 1.5 s starts a new line; stray single words dropped (kept in .raw.txt)
# exact recognizer output, nothing filtered: 2026-11-27_21-43-07.raw.txt

[21:43:06] Good morning, everyone.
[21:43:07] Thanks for coming in early today.
[21:43:10] I want to go over the plan for next week.
[21:43:12] Before we start on Monday, we will meet with a new client attend in the morning.
[21:43:16] Please bring the updated budget and the list of open questions.
[21:43:19] Can someone book the small conference room on the second floor?
...

# ended: 2026-11-27T21:43:57-07:00
# mic level for the session: speech -12 dBFS, background -85 dBFS, peak 0 dBFS, clipped 0.00% (ok)
# recognizer lag: max 0.2 s; audio dropped: 0.0 s
# stray words left out of this file: 0
```

## Lines

`[HH:MM:SS] text`. The time is when the **first word of the line was spoken**, not when it was
written.

How lines are made:
- About **one sentence per line**, and at most about **10 seconds** of speech. A longer sentence is
  split at its longest pause (a comma counts extra).
- **Not split mid-phrase.** The recognizer often pauses inside a sentence, so Jot holds the last
  sentence back and punctuates it again with what comes next before deciding where the line ends.
- A silence longer than **New line after a pause of** (default 1.5 s) always starts a new line.
- A line that continues a sentence split for length starts with a lower-case letter.
- Clean-up: a capital at each sentence start, "I", days and months; a question mark for questions
  starting "Can / Will / Does / Is …".

## Header (`#` lines at the top)

| Field | Meaning |
|---|---|
| `started` | When the file was opened, with time zone |
| `speech model` | Which recognizer and punctuation model made it, so a bad transcript can be traced to its setup |
| `audio` | The source: the phone's microphone (`VOICE_RECOGNITION`, tuned for speech), a desktop microphone by name, or a test file |
| `mic level at start of file` | Loudness of speech and background so far, in dBFS (0 = loudest possible, -100 = silence), plus a verdict |
| `lines` | The line rules in force (pause length, stray filter) |
| `exact recognizer output` | The matching `.raw.txt` |

### Reading the mic level

| Verdict | Meaning | What to do |
|---|---|---|
| `ok` | Speech roughly -20 to -40 dBFS, well above the background | Nothing |
| `quiet` | Speech below -40 dBFS | Move the phone a little closer |
| `very quiet: speech too far from the mic?` | Speech below -50 dBFS | Much closer, or out of the bag or pocket |
| `speech barely above background noise` | Less than 12 dB between speech and background | Move away from fans, traffic or chatter, or closer to the speaker |
| `too loud, clipping` | The microphone overloaded | Further away |

## Footer (`#` lines at the bottom, added when the file closes)

| Field | Meaning |
|---|---|
| `ended` | When the file was closed |
| `mic level for the session` | Same measures as the header, over the whole session |
| `recognizer lag` | How far recognition fell behind live speech at worst. Under a second or two is normal. |
| `audio dropped` | Audio thrown away because recognition fell more than a minute behind. Should be 0.0 s; anything else means the device is too slow for the chosen model. |
| `stray words left out` | Lone, low-confidence short words after a silence (a cough heard as "huh") that were kept out of this file. They're in `.raw.txt`. |

A file without a footer was not closed normally (the app was killed or the phone died). Its lines are still complete.
