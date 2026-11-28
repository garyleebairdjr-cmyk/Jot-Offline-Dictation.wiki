# Using Jot on Android

<p>
  <img src="images/main-screen.png" width="240" alt="Jot main screen, Off">
  &nbsp;
  <img src="images/listening.png" width="240" alt="Jot listening, live text on">
</p>

## A typical session

1. **Before class:** put the phone where it can hear the speaker. On the desk in front of you or
   near the front works well; inside a bag or a back pocket doesn't.
2. **Start Jot** with one of the [discreet controls](#discreet-controls). With **Buzz on start /
   stop** on, one short buzz means it's listening.
3. **Lock the phone or put it face down.** Jot keeps working with the screen off.
4. **Stop Jot** when you're done (stopping works even while the phone is locked). Two short buzzes mean it stopped and the file is closed.
5. **Afterwards**, open `Documents/Jot/` or let a sync app carry the notes to your computer, and use
   them however you like. See [[Sharing Notes with AI and Apps]].

## The main screen

The big button starts and stops Jot. Above it, **Off** or **On**. While listening, a small line
shows how many lines have been saved and the current file name.

### Settings

| Setting | Default | What it does |
|---|---|---|
| **Show live text on screen** | Off | Shows the words as they're recognised. Off keeps the screen blank apart from "On", so nobody glancing at it can read it. |
| **Buzz on start / stop** | On | Vibration confirms start and stop without looking. These are sent as accessibility vibrations, so they work even if touch vibration is turned off. |
| **Add punctuation and capitals** | On | Runs an offline model that adds full stops, commas, question marks and capitals, and makes lines about one sentence long. The unedited words always go to a matching `.raw.txt`. Off writes only the plain words, broken at pauses. |
| **New line after a pause of** | 1.5 s | How much silence starts a new line. Tap to cycle through 0.8, 1.0, 1.5, 2.0 and 3.0 s. Raise it if you or the speaker pause mid-sentence a lot; lower it for shorter lines. |
| **New file every** | 60 min | Splits long sessions into files: tap to cycle through **2**, 15, 30, 60 and 120 minutes or **session** (one file per session). See [Short files](#short-files-for-long-lectures). |
| **Saving to** / **Choose save folder** | Documents/Jot | Where notes go. See [Where notes are saved](#where-notes-are-saved). |
| **Speech model** / **Import speech model (.zip)** | English (small) | The recognizer in use. Import another language or a larger English model as a `.zip` from [alphacephei.com/vosk/models](https://alphacephei.com/vosk/models). |

### Short files for long lectures

<img src="images/new-file-every-2-min.png" width="240" alt="New file every: 2 min">

With **New file every: 2 min**, Jot closes the current file and starts a new one every two minutes
while you're talking. A sync app or AI tool watching the folder can then pick up notes **during** a
long lecture or meeting, instead of waiting for a single file at the end. Each file has its own
header and footer, and timestamps carry on across files. Leave it at 60 minutes or **session** if
you prefer one tidy file per class.

### Your notes (help on the main screen)

At the bottom of the main screen, **Your notes** reminds you where files are and how to share them,
and gives the address of this wiki. Jot itself can't open web pages (it has no internet access).

## Discreet controls

| Control | How to set it up | How to use it |
|---|---|---|
| **Quick-settings tile** (recommended) | Swipe down twice from the top of the screen, tap the pencil or ⋮ → **Edit**, drag **Jot** into your tiles. | Swipe down and tap **Jot** to start; tap again to stop. The tile is lit while listening. |
| **App-icon shortcuts** | Nothing to set up. | Long-press the Jot icon, then **Start** or **Stop**. You can drag either one to the home screen as its own icon. |
| **Notification** | Allow notifications when asked. | Swipe down and tap **Stop** under *Jot: On*. |
| **Main screen** | | The big **Start / Stop** button. |

**Buzz patterns:** one short buzz means started, two short buzzes mean stopped, and one long buzz
means an error (for example, the microphone is in use by a call). Open Jot to see the message.

**What other people can see:**
- Android's own small **green microphone dot** in the corner while listening. Every app that uses
  the mic shows it, and Jot can't hide it.
- The notification is silent, has the lowest priority, collapses to a small dot icon and is hidden
  on the lock screen. It reads just "Jot: On".
- The tile and shortcut say "Jot", "Start" and "Stop", nothing else.

## Where notes are saved

You choose once on first launch, and can change it any time with **Choose save folder**.

| Choice | Location | Kept if Jot is uninstalled? | Visible to other apps? |
|---|---|---|---|
| **Documents/Jot (recommended)** | `Internal storage/Documents/Jot/` | Yes | Yes: file managers, sync apps, Obsidian and so on |
| **Choose another folder…** | Any folder you pick, including an SD card or a synced folder | Yes | Yes |
| **App folder only** | `Android/data/com.jot.notes/files/Notes/` | **No** | Hard to reach on Android 11+ |

When you switch to Documents/Jot or another folder, notes in the app folder are moved for you. Each
file is copied, read back and compared byte for byte (SHA-256), and only then deleted from the app
folder. Anything that doesn't match stays where it was. If the chosen folder can't be written later
(for example an SD card was removed), Jot saves to the app folder instead rather than lose text.

## Battery and phone performance

Jot uses about 15% of one CPU core while listening with the standard English model on a mid-range
phone (Samsung Galaxy A16). A full day of lectures is fine for most phones, but charge overnight.
The larger "lgraph" model uses about four times the CPU and isn't more accurate in our tests, so
stick with the bundled one.

## Other languages

1. Download a model `.zip` for your language from
   [alphacephei.com/vosk/models](https://alphacephei.com/vosk/models). Pick a "small" model for phones.
2. In Jot, tap **Import speech model (.zip)** and choose the file. It takes a minute or so.
3. Turn **Add punctuation and capitals** off: the punctuation model is English only.

Imported models stay until you import another. App updates never replace a model you imported.
