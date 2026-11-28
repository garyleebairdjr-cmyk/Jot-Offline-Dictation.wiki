# How Jot Works

## Pipeline

```
microphone ──► reader thread ──► 60 s queue ──► recognizer (Vosk) ──► line builder ──► punctuation ──► clean-up ──► .txt
   16 kHz        level meter                     words + times                                                     │
                                                 + confidence ─────────────────────────────────────────────────────► .raw.txt
```

1. **Audio:** the microphone is read at 16 kHz mono in 100 ms chunks. Android's `VOICE_RECOGNITION`
   source is used because it skips the noise suppression and loudness tricks that confuse recognizers.
   A level meter keeps a histogram of loudness for the file header.
2. **Queue:** a 60-second buffer sits between the microphone and the recognizer. If recognition falls
   behind for a moment, the audio waits instead of being lost; the lag is reported in the footer.
   (An earlier version lost whole phrases this way with a larger model.)
3. **Recognition:** [Vosk](https://alphacephei.com/vosk/) (Kaldi) turns audio into words with start
   and end times and a confidence score. It ends an "utterance" after about half a second of silence.
4. **Line building:** utterances become sentence-sized lines:
   - the last sentence of each utterance is held back and punctuated again with what follows, so a
     pause in mid-sentence doesn't split a line;
   - a silence longer than the pause setting always ends a line;
   - a sentence over ~10 s is split at its longest pause, with a comma counting extra;
   - a sentence end on words like "the", "and" or "of" is treated as a punctuation mistake;
   - a lone short word with low confidence after a silence is treated as noise and left out of the clean file.
5. **Punctuation:** a small English CNN-BiLSTM model from
   [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (int8, 7.5 MB) adds punctuation and capitals.
6. **Clean-up:** rules for "I", days, months, sentence capitals and question marks.
7. **Writing:** each line is appended and flushed straight away. The raw recognizer output goes to the `.raw.txt`.

## Android specifics

| Piece | Role |
|---|---|
| `DictationService` | Foreground service of type *microphone*: keeps listening with the screen off; silent notification; haptics |
| `ToggleActivity` | Invisible activity used by the tile and shortcuts. Android only grants the microphone to an app that's on screen when listening starts, so this flashes invisibly and closes. |
| `QuickTile` | Quick-settings tile |
| `Storage` | Documents/Jot through MediaStore (no storage permission needed), a picked folder through the system picker, or the app folder; verified migration between them |
| `ModelManager` | Unpacks the bundled model on first use; imports model zips; replaces an outdated bundled model after an app update, never an imported one |
| Manifest | Removes `INTERNET` and `ACCESS_NETWORK_STATE`, even if a library asks for them |

## Desktop

`desktop/jot.py` is a Python port of the line builder, clean-up rules, level meter and file writer,
using the same Vosk and punctuation models through their Python packages, with the
[sounddevice](https://python-sounddevice.readthedocs.io/) library for the microphone.
`retranscribe.py` uses faster-whisper for recordings and reuses the same line builder.

## Why these choices

- **Vosk for live use:** streams as people speak and is light enough for a mid-range phone (about 0.15
  × real time on one core). Whisper is more accurate but works on 30-second windows and needs far more
  processing; on the test phone only the smallest Whisper models keep up at all.
- **Small model by default:** on the test phone the small English model (68 MB) was as accurate as the
  large one (205 MB) and 3.7 times faster.
- **Text only:** no audio is kept, which is better for privacy and storage. Whisper re-transcription
  is offered for recordings people already have.
- **Plain text:** readable by anything, now and in twenty years.

Full measurements: [docs/TESTING.md](https://github.com/garyleebairdjr-cmyk/Jot-Offline-Dictation/blob/main/docs/TESTING.md).
