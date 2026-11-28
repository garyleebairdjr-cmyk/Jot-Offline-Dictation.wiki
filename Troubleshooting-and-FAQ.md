# Troubleshooting and FAQ

## Phone

| Problem | What to do |
|---|---|
| **"App not installed"** | Usually an older Jot signed with a different key is installed. Move your notes to Documents/Jot first (**Choose save folder**), uninstall the old Jot, then install again. See [[Installing on Android]]. Also check you have Android 10+ and ~250 MB free. |
| **Play Protect warns about the app** | Normal for apps installed outside the Play Store. Check the [checksum and certificate](Installing-on-Android#verifying-the-apk) if you want to be sure it's genuine. |
| **"Microphone permission is needed"** | *Settings → Apps → Jot → Permissions → Microphone → Allow only while using the app*, then tap Start again. |
| **Long buzz, or "Stopped" with a message** | Read the message on Jot's main screen. Common causes: a phone call or another app (camera, voice recorder, assistant) using the microphone. Stop the other use and start again. |
| **No file appeared** | Files are only created once Jot hears words. Check **Saving to** on the main screen, then look in *Files → Documents → Jot*. Some file managers need a refresh. |
| **A file with a header but no lines** | Everything Jot heard was filtered as stray noise (lone "yeah", "huh" …). The `.raw.txt` beside it shows what was heard. Usually means nobody was speaking near the phone. |
| **Transcript is poor** | Read the `#` header: "very quiet" means move closer; "barely above background noise" means a noisy spot. See [[Accuracy and Tips]]. |
| **Lines break in the middle of sentences** | Raise **New line after a pause of** to 2 or 3 s. |
| **Stops after a while with the screen off** | Some phones close background apps aggressively. *Settings → Apps → Jot → Battery → Unrestricted* (Samsung: also remove Jot from *Sleeping apps*). |
| **Can't find the Jot tile** | Swipe down twice, tap the pencil or ⋮ → *Edit*, scroll to the available tiles and drag **Jot** up. |
| **The first start is slow** | The first time, Jot unpacks its speech model (about 1–2 s on a mid-range phone). Later starts are instant. |
| **Notes didn't move to Documents/Jot** | A toast says how many moved. Files whose copy didn't verify stay in the app folder; try **Choose save folder** again. |

## Desktop

| Problem | What to do |
|---|---|
| `No speech model in …` | Run `python fetch_models.py` in the `desktop` folder. |
| `PortAudio library not found` (Linux) | `sudo apt install libportaudio2` (or your distribution's `portaudio` package). |
| Nothing is transcribed | `python jot.py --list-devices`, then pick the right input with `--device`. Check the system's microphone privacy settings (Windows: *Settings → Privacy → Microphone → let desktop apps access*). |
| `python` not found (Windows) | Reinstall Python with **Add python.exe to PATH** ticked, or use `py` instead of `python`. |
| `Punctuation off (…)` message | `pip install sherpa-onnx`, or ignore it: Jot works without punctuation. |
| Background Jot won't stop | `jot.bat --stop` / `./jot.sh --stop`. As a last resort end `pythonw.exe` (Windows) or `pkill -f jot.py` (Linux); lines already written are kept. |

## FAQ

**Does Jot really work with no internet?**
Yes. That's the point of it. After installing (phone) or downloading the models (desktop), turn on
airplane mode and it works exactly the same. The Android app has no network permission at all.

**Does it record audio?**
No. It listens and writes text; no audio is saved.

**Can people tell I'm using it?**
The screen can be off and the phone in your pocket. Android shows a small green microphone dot in the
status bar while any app is listening, and there's a silent, hidden-on-lock-screen notification. Jot
can't hide those, and doesn't try.

**Which languages?**
English is built in. Vosk offers models for 20+ other languages
([alphacephei.com/vosk/models](https://alphacephei.com/vosk/models)); import one with **Import speech
model (.zip)**. Punctuation is English-only, so turn it off for other languages.

**Can it tell who is speaking?**
Not yet. Lines are not labelled by speaker.

**Can I use it for phone calls?**
No. Android doesn't let apps hear the other side of a call, and recording calls has its own legal rules.

**Is it free?**
Yes, free and open source under the MIT licence.

**Is it on the Play Store?**
Not at the moment; install the APK from GitHub Releases.

**How do I report a bug or ask for a feature?**
Open an issue at <https://github.com/garyleebairdjr-cmyk/Jot-Offline-Dictation/issues>. Please don't
paste real transcripts of other people.
