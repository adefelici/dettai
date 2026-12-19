<p align="center"><img src="dettai-logo.png" width="128" alt="DettAI"></p>

# DettAI

🇬🇧 English · 🇮🇹 [Italiano](README.it.md) · 🇫🇷 [Français](README.fr.md) · 🇩🇪 [Deutsch](README.de.md) · 🇪🇸 [Español](README.es.md)

Records, transcribes and summarizes meetings and calls **on your Windows PC**. Audio, text and voiceprints never
leave the computer.

> The app is available in **English, Italian, French, German and Spanish** (Settings → Appearance → App language).
> Transcription, translation and summaries handle several languages too.

## Download

From the [Releases](https://github.com/adefelici/dettai/releases/latest) page:

- **DettAI-x.y.z-installazione.exe**: installs for your user, no administrator rights needed, and updates itself.
- **DettAI-x.y.z-portabile.zip**: unzip and run `dettai.exe`. It tells you when a new version is out.

Requires Windows 10 or 11, 64-bit. On first start the app downloads its models: about 700 MB for transcription, the
others when needed.

### Verify the file

Every release has a `SHA256SUMS` file with the checksums of its files. In PowerShell:

```powershell
Get-FileHash .\DettAI-x.y.z-installazione.exe -Algorithm SHA256
```

The hash must match the one written in `SHA256SUMS`.

### Windows warning

The installer is not digitally signed, so on first run Windows may show "Windows protected your PC". Click
**More info**, then **Run anyway**.

## What it does

- Records the microphone, the PC audio or calls, with you and the others on separate channels. It can start by
  itself when a call begins on Teams, Zoom, Webex and others.
- Transcribes while people speak, recognizes voices and prepares title, summary, key points and action items with an
  AI model that runs on the computer.
- Puts recording first: refining, video, summaries and the other after-call tasks run one at a time, at low
  priority and with a CPU limit, and stop instantly when a new call starts.
- During a recording, a movable overlay shows the last sentences, with buttons to add a **note** or take a
  **screenshot** at that exact point. Neither is visible when you share your screen.
- Organizes recordings in folders and subfolders; notes and screenshots are marked on the player bar and listed
  beside the transcript.
- Optionally records a video of the meeting or of a window you choose (a few frames per second, MP4 with audio, to
  watch in the app alongside the transcript), notes where recordings were made, saves shared slides by
  itself and describes screenshots with AI. Exports minutes to Word, filters by tag and by person.
- Translates, searches the archive, answers questions about your recordings and lets you cut the audio.

## Privacy

Transcription, voices, AI and translation run on the computer. The only network traffic is the model download, the
first time, and the update check: an anonymous request to GitHub asking for the latest version.

Only if you turn on the map (optional), map tiles and the coordinates of recordings (never their content) go to
OpenStreetMap.

### Voice recognition

DettAI tells the voices in a recording apart (“Person 1”, “Person 2”). Recognizing the people you have named is **off by default**: you turn it on in Settings → Transcription and voices → Voices → “Recognize people by their voice”, only after a consent sheet.

- **What is created**: for each recognized voice a “voiceprint”, a sequence of numbers that describes the voice, not the audio. It is biometric data.
- **Where it stays**: only on your PC; computing and matching happen on the PC and the developer never receives them.
- **How long**: as long as the person is among the known voices; in Settings → Transcription and voices → Voices you choose after how long a person not heard is forgotten (7 days by default, 30 days, 3 months, 12 months) and how long the voiceprints of unnamed voices are kept (Right away, 1 day, 7 days by default, 30 days), so you can recognize them and name them in "To identify". A consolidated recording immediately loses all the voiceprints of its voices.
- **How to delete**: Voices → “Forget” (recordings included) or “Forget all voices”; turning recognition off deletes them all.
- **What we do not do**: no other use, no inference of emotions, age or sex, no model training.
- **Consent**: before naming another person's voice you need their consent (at work, your organization's too). Inform the participants that you are recording.

## Comments and suggestions

- Ideas, questions and comments: [Discussions](https://github.com/adefelici/dettai/discussions). Every release has
  its own thread under Announcements.
- Something is broken: [Issues](https://github.com/adefelici/dettai/issues), with the version (Settings →
  Help and updates) and what you were doing. Please don't attach recordings or transcripts of real meetings.
- From the app (since 0.8.14): Settings → Help and updates → **Report or suggest**: with **Send** it reaches the DettAI developers
  privately, with no account and no name; or it opens the page here on GitHub, already filled in.

## Disclaimer

Everything stays on your computer: the developer does not receive or process your recordings and is neither the
controller nor the processor of that data. Whoever records is responsible for informing the people involved, obtaining
their consent where the law requires it (voiceprints, created only if you turn on people recognition, are biometric data) and complying with the GDPR and local laws on
recording conversations. Transcripts and summaries are generated by AI and may contain errors. The software is
provided free of charge “as is”, without warranty; to the extent permitted by law the developer is not liable for
damages or loss of data. The full text is in the app, under Settings → Data and privacy → Notices and terms of use.

## Credits

Idea and original app: VerbaAI Recorder by Nico Emanuelli, for iPhone, iPad and Mac. Windows version: Andrea De
Felici. Components and licenses are listed in the app, under About.

The source code is not public: this repository only hosts the releases.
