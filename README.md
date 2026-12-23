<p align="center"><img src="dettai-logo.png" width="128" alt="DettAI"></p>

# DettAI

🇬🇧 English · 🇮🇹 [Italiano](README.it.md) · 🇫🇷 [Français](README.fr.md) · 🇩🇪 [Deutsch](README.de.md) · 🇪🇸 [Español](README.es.md)

Records, transcribes and summarizes meetings and calls **on your Windows PC**. Audio and text leave the computer only
if you choose so: to your phone or in the remote backup, always encrypted, or text only to an AI assistant. Voiceprints never do.

> The app is available in **English, Italian, French, German and Spanish** (Settings → General → Language and appearance).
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

- **Records** the microphone, the PC audio (even several outputs together, such as headset and speakers) or calls,
  with you and the others on separate channels. You choose the sources before recording; while recording, the
  microphone and the PC audio can be muted and the video turned off and on again. It can start by itself when a call
  begins on Teams, Zoom, Webex and others. Recording always comes first: the other tasks run one at a time, at low
  priority, and stop instantly when a call starts.
- **Transcribes** while people speak, separates the voices and, if you turn it on, recognizes who is who. A
  vocabulary writes names and acronyms the way you want them.
- **Summarizes** with an AI model that runs on the computer: title, summary, key points, decisions and action items
  with who has to do them. The numbers in decisions are checked against the transcript; decisions inferred without
  an explicit "we decided" are left for you to confirm with one click. The AI can be turned off; the models page
  shows the one recommended for your PC.
- **Today and Week**: the day's recordings and your own open action items to tick off as done (other people's stay
  in the summaries, to read), plus the summary of the week. Calendar, map of places, folders and filters by tag and
  person.
- **Ask DettAI**: questions about one recording or the whole archive, with tables and charts when you ask for them,
  and commands in plain words (open, export, review, set...).
- **AI assistants** (optional, off by default): a connector lets Claude, ChatGPT and other MCP-compatible
  assistants read the text of your recordings (never audio or voiceprints), check the summaries and propose
  corrections, which you accept or reject in DettAI. Every read is logged.
- **During the recording** an overlay shows the last sentences, with buttons to add a **note** or take a
  **screenshot** at that exact point and buttons for the sources (microphone, PC audio, video, slides) in the same
  colors as the app. It is not visible when you share your screen.
- **Video and slides**, if you want them: the video of the meeting (fixed on the call window, or on the source you
  choose), the shared slides saved automatically, with their text read by Windows OCR (searchable too) and an AI
  description on request.
- **Review in full screen**: the video, the slides in a small movable window, the subtitles with who is speaking,
  notes, actions and decisions at their moment, the summary at the side.
- **Export** to Markdown, text, VTT subtitles and Word or PDF minutes, and **in DettAI format** to hand a complete
  recording to a colleague, without voiceprints. **Import** Teams recordings (MP4 with the VTT transcript) and
  DettAI files.
- **Email draft** with the recap: you reread it, correct it and open it in your mail program. DettAI sends nothing.
- **With the phone** (Android app, in testing): record with the phone and find everything on the PC, which tells the
  speakers apart and sends back summary, decisions and action items. You link it by scanning a code, from Settings → Phone.
- **Backup** every day in the folder you choose and, if you like, an encrypted copy in your OneDrive or Google Drive
  (Google Drive is still being tested). It can be restored on a new PC too.
- Optional **profanity filter**: *** in the text and in exports, a beep when listening.
- Translates, searches the archive, cuts and improves the audio. In Italian, English, French, German and Spanish.

## Privacy

Transcription, voices, AI and translation run on the computer. The only network traffic is the model download, the
first time, and the update check: an anonymous request to GitHub asking for the latest version.

Only if you turn on the map (optional), map tiles and the coordinates of recordings (never their content) go to
OpenStreetMap.

Only if you connect the phone (optional), recordings travel between phone and PC, encrypted with a key that stays on
those two devices only: directly on your network, or through your Google Drive or OneDrive if you choose so.

Only if you turn on the encrypted remote backup (optional), audio, screenshots and text go to your OneDrive or Google Drive, encrypted
on the PC with a key only you have: the service cannot read them, and neither can the developer.

Only if you turn on the connector for AI assistants (optional), the text of the recordings the assistant reads goes
to that assistant's service (for example Anthropic or OpenAI), under its terms. Turning the connector off deletes the
copy kept for assistants.

### Voice recognition

DettAI tells the voices in a recording apart (“Person 1”, “Person 2”). Recognizing the people you have named is **off by default**: you turn it on in Settings → Data and privacy → Voiceprints → “Recognize people by their voice”, only after a consent sheet.

- **What is created**: for each recognized voice a “voiceprint”, a sequence of numbers that describes the voice, not the audio. It is biometric data.
- **Where it stays**: only on your PC; computing and matching happen on the PC and the developer never receives them.
- **How long**: as long as the person is among the known voices; in Settings → Data and privacy → Voiceprints you choose after how long a person not heard is forgotten (7 days by default, 30 days, 3 months, 12 months) and how long the voiceprints of unnamed voices are kept (Right away, 1 day, 7 days by default, 30 days), so you can recognize them and name them in "To identify". A consolidated recording immediately loses all the voiceprints of its voices.
- **How to delete**: Voices → “Forget” (recordings included) or “Forget all voices”; turning recognition off deletes them all.
- **What we do not do**: no other use, no inference of emotions, age or sex, no model training.
- **Consent**: before naming another person's voice you need their consent (at work, your organization's too). Inform the participants that you are recording.

## Comments and suggestions

- Ideas, questions and comments: [Discussions](https://github.com/adefelici/dettai/discussions). Every release has
  its own thread under Announcements.
- Something is broken: [Issues](https://github.com/adefelici/dettai/issues), with the version (Settings →
  Help and updates) and what you were doing. Please don't attach recordings or transcripts of real meetings.
- From the app: Settings → **Report or suggest**: with **Send** it reaches the DettAI developers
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

© 2026 Andrea De Felici. All rights reserved.
