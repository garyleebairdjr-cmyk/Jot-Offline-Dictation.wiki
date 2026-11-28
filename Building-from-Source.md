# Building from Source

## Android app

**Requirements:** JDK 17+, Android SDK with compileSdk 37 (Android Studio, or the command-line tools),
and internet for the one-time downloads.

```bash
git clone https://github.com/garyleebairdjr-cmyk/Jot-Offline-Dictation.git
cd Jot-Offline-Dictation
scripts/fetch-model.sh            # small English speech model → app/src/main/assets/model/
scripts/fetch-punctuation.sh      # sherpa-onnx AAR → app/libs/, punctuation model → assets/punct/ (checksums verified)
./gradlew testDebugUnitTest       # unit tests
./gradlew assembleDebug           # app/build/outputs/apk/debug/app-debug.apk
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Another bundled model: `scripts/fetch-model.sh vosk-model-en-us-0.22-lgraph` (or any name from
[alphacephei.com/vosk/models](https://alphacephei.com/vosk/models)).

The models and the sherpa-onnx library aren't stored in the repository (they're large and have their
own licences); the scripts fetch them.

### Release builds and signing

`./gradlew assembleRelease` needs a signing key. **Keep it outside the repository.**

1. Create a keystore once:
   ```bash
   keytool -genkeypair -keystore ~/keys/jot-release.jks -storetype PKCS12 \
           -alias jot -keyalg RSA -keysize 4096 -validity 10950 -dname "CN=Jot"
   ```
2. Create a properties file next to it (readable only by you):
   ```properties
   storeFile=/home/you/keys/jot-release.jks
   storePassword=…
   keyAlias=jot
   keyPassword=…
   ```
3. Point Gradle at it in `~/.gradle/gradle.properties`:
   ```properties
   jotSigningProperties=/home/you/keys/jot-release.properties
   ```

Without this, a release build stops with an error rather than sign with a development key.
`*.jks`, `*.keystore` and `keystore.properties` are in `.gitignore` as a safety net.

**Back up the keystore and its password.** Android only installs an update over an existing Jot if
it's signed with the same key. If the key is lost, users have to uninstall and reinstall.

Official releases are signed with a certificate whose SHA-256 is
`66e5ae118c6b47c391a4ea30c106b7dcb669c1bef48872fc8fd4d0a21f9a0b6c`. A build signed with your own key
can't update an official install, and the other way round.

### Silent testing (debug builds)

Debug builds can feed a 16 kHz mono WAV file through the whole pipeline instead of the microphone,
so tests need no speakers:

```bash
B=/sdcard/Android/data/com.jot.notes/files/bench
adb push passage16.wav $B/
adb shell am start -n com.jot.notes/.ToggleActivity -a com.jot.notes.START --es test_wav $B/passage16.wav
adb logcat -s Jot      # "bench: … real-time factor …" when the file ends
```

Extras: `--ez test_fast true` (as fast as possible), `--ef test_pause 1.5`, `--es test_model <dir>`.
Release builds ignore them.

## Desktop

No build step; see [[Windows and Linux]]. Tests: `python -m unittest test_jot` in `desktop/`.

## Contributing

Issues and pull requests are welcome, especially:
- test reports from real classrooms, lecture halls and different phones;
- Windows testing of the desktop version;
- languages other than English;
- accessibility feedback from people who use note-taking aids.

Keep changes offline-first: nothing that needs the internet at runtime. The line-building logic
exists in Kotlin (`LineBuilder.kt`, `Tidy`) and Python (`desktop/jot.py`); change both, and their tests,
together. Please don't include real transcripts of other people in issues or tests.
