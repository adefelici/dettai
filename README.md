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
- During a recording, a movable overlay shows the last sentences, with buttons to add a **note** or take a
  **screenshot** at that exact point. Neither is visible when you share your screen.
- Translates, searches the archive, answers questions about your recordings and lets you cut the audio.

## Privacy

Transcription, voices, AI and translation run on the computer. The only network traffic is the model download, the
first time, and the update check: an anonymous request to GitHub asking for the latest version.

## Comments and suggestions

- Ideas, questions and comments: [Discussions](https://github.com/adefelici/dettai/discussions). Every release has
  its own thread under Announcements.
- Something is broken: [Issues](https://github.com/adefelici/dettai/issues), with the version (Settings →
  Updates) and what you were doing. Please don't attach recordings or transcripts of real meetings.

## Credits

Idea and original app: VerbaAI Recorder by Nico Emanuelli, for iPhone, iPad and Mac. Windows version: Andrea De
Felici. Components and licenses are listed in the app, under About.

The source code is not public: this repository only hosts the releases.
