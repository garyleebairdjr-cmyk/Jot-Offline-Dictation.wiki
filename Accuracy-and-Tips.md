# Accuracy and Tips

## What to expect

Measured on a 169-word test passage of meeting-style speech, all offline:

| Setup | Word accuracy |
|---|---|
| Phone (Galaxy A16), live, audio fed directly | 96.4% |
| Linux laptop, live (`jot.py`) | 97.0% |
| Linux laptop, Whisper on the recording ([[Whisper for Recordings]]) | 98.8% |
| Phone, passage played through laptop speakers into the phone's microphone | 87–92% |

The last row is closest to real life: sound travelling through a room loses detail. Expect roughly
85–95% in a quiet room with one clear speaker, and less with distance, echo, background noise,
several people talking at once, strong accents or specialist vocabulary. Even at 90%, a transcript
plus an AI that "corrects obvious recognition errors from context" usually gives very usable notes.

Typical mistakes are similar-sounding phrases: "attend" for "at ten", "said to me" for "send it to
me". Names and technical terms are the hardest part.

## Getting better results

**Placement matters most.**
- Put the phone **on the desk, microphone end towards the speaker**. The main microphone is usually
  at the bottom edge.
- Sit nearer the front in a lecture hall if you can. Every doubling of distance makes the speech
  about 6 dB quieter compared with the room noise.
- Don't cover the microphone: not in a bag, not in a tight pocket, no thick case over the mic hole.
- Keep away from fans, projectors, air vents and people chatting nearby.

**Check the header.** If a transcript is poor, the `#` lines at the top say why: "very quiet" or
"barely above background noise" means move closer next time. See [[Transcript Format]].

**Settings that help**
- **New line after a pause of:** if lines break mid-sentence because the speaker pauses a lot, raise
  it to 2 or 3 s.
- **Add punctuation and capitals:** leave it on for English; it makes notes much easier to read and
  to hand to AI.
- **Speech model:** the bundled small English model is the right choice on phones. The large model
  was no more accurate in our tests and needs about four times the processing.

**For important recordings,** also record the audio with a voice-recorder app and run
[[Whisper for Recordings]] on it afterwards on a computer.

**Online classes on a laptop:** run `jot.py` with a headset or USB microphone near the speakers, or a
loopback/"stereo mix" input if your system has one. See [[Windows and Linux]].

## Battery and storage

- **CPU:** about 15% of one core while listening on a mid-range phone. A day of lectures is fine for
  most phones; charge overnight.
- **Storage:** text is tiny. An hour of speech is roughly 50–80 KB, plus about the same again for the
  `.raw.txt`. A whole degree's lectures fit in well under a gigabyte.
- **Heat:** none to speak of with the bundled model.
