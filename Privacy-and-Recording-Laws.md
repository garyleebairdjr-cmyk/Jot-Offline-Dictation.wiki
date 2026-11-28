# Privacy and Recording Laws

## What Jot does with your data

- **Nothing leaves your device.** Speech recognition, punctuation and saving all happen on the phone
  or computer. Jot has no servers, accounts, analytics, crash reporting or ads.
- **The Android app can't use the internet.** Its manifest removes the `INTERNET` and network-state
  permissions. Anyone can confirm this with the Android SDK tool `aapt2 dump permissions Jot-1.1.apk`:
  only microphone, notification, foreground-service, wake-lock and vibrate permissions are listed
  (plus one internal permission that Android adds to every modern app for its own use).
- **No audio is kept.** Only text is saved. (The optional desktop Whisper step reads recordings you
  already have; it doesn't make any.)
- **Your files, your choice.** Transcripts are ordinary files in the folder you chose. They're only
  shared if you share them or point a sync app at the folder.

## Keeping transcripts private

- Use a screen lock on your phone; anyone who can unlock it can read `Documents/Jot`.
- **Documents/Jot** is visible to apps you've given file access to. If you'd rather keep notes
  private to Jot, choose **App folder only**, but then they're deleted if Jot is uninstalled, and
  harder to get at.
- Sync apps copy notes to wherever they sync. Syncthing keeps them on your own devices; cloud drives
  put a copy on that company's servers.
- Pasting a transcript into an online AI service sends it to that service. Check its privacy terms,
  and whether what was said is yours to share (some courses and employers forbid uploading their
  material). A local AI on your own computer avoids this.
- Delete transcripts you no longer need.

## Recording people: know the rules where you are

Jot writes down everything it hears, including other people. The law treats a written transcript
much like a recording.

- **One-party consent:** in many places, including most US states, the UK, Canada and Australia
  (varies by state or territory), you may record a conversation **you are part of** without telling
  others.
- **All-party consent:** some US states, for example **California, Florida, Illinois, Maryland,
  Massachusetts, Montana, New Hampshire, Pennsylvania and Washington**, and some countries require
  **everyone's** consent.
- **Conversations you're not part of** generally may not be recorded anywhere.
- **Schools, universities, workplaces, courts, hospitals and therapy settings** often have their own
  rules, and many lecturers set rules about recording their classes. Lecture content may also be
  protected by copyright: notes for your own study are usually fine, but redistributing them may not be.

This is general information, not legal advice. When in doubt, ask.

## Disability accommodations

If you have a disability, a recording or note-taking aid is often available as a **formal
accommodation**:

- **US:** through your school's disability services office, under the ADA and Section 504.
- **UK:** through your university's disability or inclusion service (reasonable adjustments under the
  Equality Act 2010), sometimes funded by Disabled Students' Allowance.
- **Elsewhere:** ask your institution's accessibility or student support office.

An agreed accommodation means your use of Jot is officially allowed, even where recording would
otherwise be restricted. You can still use it discreetly; the accommodation is between you and the
institution, not announced to the class.

## Use it kindly

Jot is meant to help people take part on equal terms, not to spy on anyone. Don't use it to record
people in private situations without their knowledge, and treat what others said in confidence as
confidential.
