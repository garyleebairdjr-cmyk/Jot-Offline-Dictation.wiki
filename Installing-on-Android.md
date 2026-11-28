# Installing on Android

Jot isn't in the Play Store. You install it from the project's GitHub Releases page as an APK file.
This takes about five minutes and is the **only time Jot needs internet**.

## What you need

- An Android phone or tablet running **Android 10 or newer**.
- About **250 MB free**: the 81 MB download, plus room for the speech model, which unpacks on first use.
- A way to download the file: the phone's browser, or a computer and a USB cable.

## Step by step

1. **Download.** On the phone, open
   <https://github.com/garyleebairdjr-cmyk/Jot-Offline-Dictation/releases/latest> and tap
   **`Jot-1.1.apk`** under *Assets*. The browser may warn that this type of file can harm your
   device. That warning appears for every APK downloaded outside the Play Store; tap **Download anyway**.
2. **Check the download (optional but recommended).** See [Verifying the APK](#verifying-the-apk) below.
3. **Allow the install.** Open the downloaded file from the browser's downloads or the *Files* app.
   Android says it can't install apps from this source. Tap **Settings**, turn on **Allow from this
   source** for that app (your browser or file manager), and go back.
4. **Install.** Tap **Install**. If Google Play Protect asks to scan the app, let it; Jot sends no
   data, so there's nothing for it to flag.
5. **Open Jot.** You'll be asked where to save notes; choose **Documents/Jot (recommended)**. See
   [[Using Jot on Android]] for the rest.
6. **Optional tidy-up:** turn **Allow from this source** off again for your browser or file manager.

<img src="images/setup-prompt.png" width="260" alt="Where should notes be saved? Documents/Jot (recommended), Choose another folder, App folder only">

The first time you press **Start**, Android asks for two permissions:

<p>
  <img src="images/permission-microphone.png" width="220" alt="Allow Jot to record audio? While using the app">
  &nbsp;
  <img src="images/permission-notifications.png" width="220" alt="Allow Jot to send you notifications? Allow">
</p>

| Permission | Why | If you refuse |
|---|---|---|
| **Microphone** | To hear speech. Choose *While using the app*; Jot keeps working with the screen off because it runs as a foreground service. | Jot can't take notes. |
| **Notifications** | Android requires a notification while any app uses the microphone in the background. Jot's is silent, has the lowest priority and is hidden on the lock screen. | Jot still works, but you lose the **Stop** button in the notification shade. |

Jot never asks for internet, contacts, location, storage or anything else.

The very first start takes about 2 seconds while Jot unpacks its speech model; after that it starts
listening in about 0.2 seconds.

## Verifying the APK

Anyone can make an APK called `Jot-1.1.apk`. These two checks confirm yours is the genuine,
unmodified file.

**Checksum (is the file intact?).** Also download **`Jot-1.1.apk.sha256`** from the same release,
then on a computer:

| System | Command | Expected |
|---|---|---|
| Linux / macOS | `sha256sum -c Jot-1.1.apk.sha256` | `Jot-1.1.apk: OK` |
| Windows (Command Prompt) | `certutil -hashfile Jot-1.1.apk SHA256` | `2d2617ed15fcf740298fb791babe7e99c339de53284a614f70acf99ffcbf5ffc` |

**Signing certificate (did it come from this project?).** Every Jot release is signed with the same
certificate. With the Android SDK build tools installed, run
`apksigner verify --print-certs Jot-1.1.apk`. The SHA-256 digest must be:

```
66e5ae118c6b47c391a4ea30c106b7dcb669c1bef48872fc8fd4d0a21f9a0b6c
```

Android checks this itself for updates: a future Jot version only installs over yours if it carries
the same certificate.

## Updating

Download the new APK from Releases and install it over the old one. Your notes and settings are
kept. Jot doesn't check for updates by itself, because it has no internet access. Watch the GitHub
repository's releases if you want to be told about new versions.

## Moving from a self-built copy

If you built and installed Jot yourself before, Android won't install the release over it, because
the two are signed with different keys. To switch:

1. In your old Jot, tap **Choose save folder → Documents/Jot**. Notes in the app folder are copied,
   checked, and only then removed from the app folder.
2. Uninstall the old Jot. Notes in Documents/Jot stay where they are.
3. Install the release APK and pick **Documents/Jot** again on first launch.

## Uninstalling

Long-press the Jot icon, then **Uninstall**. Notes in **Documents/Jot** or a folder you chose are
kept. Notes saved in the **App folder only** are deleted with the app.
