<p align="center"><img src="dettai-logo.png" width="128" alt="DettAI"></p>

# DettAI

🇬🇧 [English](README.md) · 🇮🇹 [Italiano](README.it.md) · 🇫🇷 [Français](README.fr.md) · 🇩🇪 Deutsch · 🇪🇸 [Español](README.es.md)

Nimmt Besprechungen und Anrufe **auf deinem Windows-PC** auf, transkribiert und fasst sie zusammen. Audio und Texte
verlassen den Computer nur, wenn du es so wählst: zu deinem Telefon oder in die Sicherung im Netz, immer verschlüsselt, oder nur
Texte zu einem KI-Assistenten. Stimmabdrücke nie.

> Die App gibt es auf **Englisch, Italienisch, Französisch, Deutsch und Spanisch** (Einstellungen → Allgemein →
> Sprache und Darstellung). Transkription, Übersetzung und Zusammenfassungen beherrschen ebenfalls mehrere Sprachen.

## Herunterladen

Auf der Seite [Releases](https://github.com/adefelici/dettai/releases/latest):

- **DettAI-x.y.z-installazione.exe**: wird für deinen Benutzer installiert, ohne Administratorrechte, und
  aktualisiert sich selbst.
- **DettAI-x.y.z-portabile.zip**: entpacken und `dettai.exe` starten. Die App meldet sich, wenn eine neue Version
  erscheint.

Voraussetzung: Windows 10 oder 11, 64 Bit. Beim ersten Start lädt die App ihre Modelle herunter: etwa 700 MB für die
Transkription, die übrigen erst bei Bedarf.

### Datei prüfen

Jede Version enthält eine Datei `SHA256SUMS` mit den Prüfsummen ihrer Dateien. In PowerShell:

```powershell
Get-FileHash .\DettAI-x.y.z-installazione.exe -Algorithm SHA256
```

Die Prüfsumme muss mit der in `SHA256SUMS` übereinstimmen.

### Windows-Warnung

Das Installationsprogramm ist nicht digital signiert; beim ersten Start kann Windows daher „Der Computer wurde durch
Windows geschützt“ anzeigen. Klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**.

## Was DettAI kann

- **Nimmt auf**: Mikrofon, PC-Ton (auch mehrere Ausgänge zusammen, etwa Headset und Lautsprecher) oder Anrufe, mit
  dir und den anderen auf getrennten Kanälen. Die Quellen wählst du vor der Aufnahme; währenddessen lassen sich
  Mikrofon und PC-Ton stummschalten und das Video aus- und wieder einschalten. Die Aufnahme kann von selbst
  starten, wenn ein Anruf in Teams, Zoom, Webex und anderen beginnt. Die Aufnahme hat immer Vorrang: Die anderen
  Aufgaben laufen nacheinander, mit niedriger Priorität, und halten sofort an, wenn ein Anruf beginnt.
- **Transkribiert**, während gesprochen wird, trennt die Stimmen und erkennt, wenn du es einschaltest, die
  Personen. Ein Vokabular schreibt Namen und Kürzel so, wie du sie willst.
- **Fasst zusammen** mit einem KI-Modell, das auf dem Computer läuft: Titel, Zusammenfassung, Kernpunkte,
  Entscheidungen und Aufgaben mit der Person, die sie erledigen muss. Die Zahlen der Entscheidungen werden am
  Transkript geprüft; Entscheidungen ohne ausdrückliches «wir haben entschieden» bestätigst du mit einem Klick. Die
  KI lässt sich ausschalten; auf der Seite der Modelle steht das für deinen PC empfohlene.
- **Heute und Woche**: die Aufnahmen des Tages und deine offenen Aufgaben, die du als erledigt abhaken kannst (die
  der anderen bleiben zum Lesen in den Zusammenfassungen), dazu die Zusammenfassung der Woche. Kalender, Ortskarte,
  Ordner und Filter nach Tag und Person.
- **DettAI fragen**: Fragen zu einer Aufnahme oder zum ganzen Archiv, mit Tabellen und Diagrammen auf Wunsch, und
  Befehle in normalen Worten (öffnen, exportieren, ansehen, einstellen ...).
- **KI-Assistenten** (optional, standardmäßig aus): Ein Connector lässt Claude, ChatGPT und andere
  MCP-kompatible Assistenten den Text der Aufnahmen lesen (nie Ton oder Stimmabdrücke), die Zusammenfassungen
  prüfen und Korrekturen vorschlagen, die du in DettAI annimmst oder ablehnst. Jeder Lesezugriff wird protokolliert.
- **Während der Aufnahme** zeigt ein Overlay die letzten Sätze, mit Schaltflächen, um an genau dieser Stelle eine
  **Notiz** hinzuzufügen oder ein **Bildschirmfoto** zu machen, und denen der Quellen (Mikrofon, PC-Ton, Video,
  Folien) in denselben Farben wie die App. Es ist nicht sichtbar, wenn du deinen Bildschirm teilst.
- **Video und Folien**, wenn du möchtest: das Video der Besprechung (fest auf dem Anruffenster oder auf der Quelle,
  die du wählst), die geteilten Folien, von selbst gespeichert, mit ihrem Text aus der Windows-Texterkennung (auch
  durchsuchbar) und einer KI-Beschreibung auf Wunsch.
- **Im Vollbild ansehen**: das Video, die Folien in einem kleinen verschiebbaren Fenster, die Untertitel mit dem
  Namen der sprechenden Person, Notizen, Aufgaben und Entscheidungen an ihrem Zeitpunkt, die Zusammenfassung an der
  Seite.
- **Exportiert** nach Markdown, Text, VTT-Untertitel und Word- oder PDF-Protokoll sowie **im DettAI-Format**, um eine
  vollständige Aufnahme ohne Stimmabdrücke an eine Kollegin oder einen Kollegen weiterzugeben. **Importiert**
  Teams-Aufnahmen (MP4 mit dem VTT-Transkript) und DettAI-Dateien.
- **Mail-Entwurf** mit der Zusammenfassung: Du liest ihn durch, korrigierst ihn und öffnest ihn in deinem Mailprogramm.
  DettAI verschickt nichts.
- **Mit dem Telefon** (Android-App, im Test): Du nimmst mit dem Telefon auf und findest alles auf dem PC, der die Stimmen
  trennt und Zusammenfassung, Entscheidungen und Aufgaben zurückschickt. Verbunden wird per Code, unter Einstellungen →
  Telefon.
- **Sicherung** jeden Tag im Ordner deiner Wahl und auf Wunsch eine verschlüsselte Kopie in deinem OneDrive oder Google
  Drive (Google Drive noch im Test). Sie lässt sich auch auf einem neuen PC wiederherstellen.
- Optionaler **Schimpfwortfilter**: *** im Text und in den Exporten, ein Piepton beim Anhören.
- Übersetzt, durchsucht das Archiv, schneidet und verbessert den Ton. Auf Italienisch, Englisch, Französisch,
  Deutsch und Spanisch.

## Datenschutz

Transkription, Stimmen, KI und Übersetzung laufen auf dem Computer. Im Netz fließen nur der Download der Modelle, beim
ersten Mal, und die Update-Prüfung: eine anonyme Anfrage an GitHub nach der neuesten Version.

Nur wenn du die Karte einschaltest (optional), gehen Kartenkacheln und die Koordinaten der Aufnahmen (nie ihr
Inhalt) an OpenStreetMap.

Nur wenn du das Telefon verbindest (optional), gehen Aufnahmen zwischen Telefon und PC hin und her, verschlüsselt mit
einem Schlüssel, der nur auf diesen beiden Geräten liegt: direkt in deinem Netz oder, wenn du es wählst, über dein Google
Drive oder OneDrive.

Nur wenn du die verschlüsselte Sicherung im Netz einschaltest (optional), gehen Audio, Bildschirmfotos und Texte in dein OneDrive oder
Google Drive, auf dem PC mit einem Schlüssel verschlüsselt, den nur du hast: Weder der Dienst noch der Entwickler kann sie lesen.

Nur wenn du den Connector für KI-Assistenten einschaltest (optional), geht der Text der Aufnahmen, die der
Assistent liest, an dessen Dienst (zum Beispiel Anthropic oder OpenAI), nach dessen Bedingungen. Schaltest du den
Connector aus, wird die Kopie für die Assistenten gelöscht.

### Stimmerkennung

DettAI trennt die Stimmen einer Aufnahme („Person 1“, „Person 2“). Das Erkennen der Personen, denen du einen Namen gibst, ist **standardmäßig aus**: Du schaltest es unter Einstellungen → Daten und Datenschutz → Stimmabdrücke → „Personen an der Stimme erkennen“ ein, erst nach einem Einwilligungsblatt.

- **Was entsteht**: für jede erkannte Stimme ein „Stimmabdruck“, eine Zahlenfolge, die die Stimme beschreibt, nicht das Audio. Das sind biometrische Daten.
- **Wo sie bleiben**: nur auf deinem PC; Berechnung und Abgleich laufen auf dem PC, und der Entwickler erhält sie nie.
- **Wie lange**: solange die Person zu den bekannten Stimmen gehört; unter Einstellungen → Daten und Datenschutz → Stimmabdrücke wählst du, nach welcher Zeit eine nicht gehörte Person vergessen wird (standardmäßig 7 Tage, 30 Tage, 3 Monate, 12 Monate) und wie lange die Stimmabdrücke von Stimmen ohne Namen bleiben (Sofort, 1 Tag, standardmäßig 7 Tage, 30 Tage), damit du sie unter „Zu erkennen“ erkennen und benennen kannst. Eine konsolidierte Aufnahme verliert sofort alle Stimmabdrücke ihrer Stimmen.
- **Wie du sie löschst**: Stimmen → „Vergessen“ (auch aus den Aufnahmen) oder „Alle Stimmen vergessen“; das Ausschalten der Erkennung löscht alle.
- **Was wir nicht tun**: keine andere Nutzung, kein Schluss auf Gefühle, Alter oder Geschlecht, kein Training von Modellen.
- **Einwilligung**: Bevor du der Stimme einer anderen Person einen Namen gibst, brauchst du ihre Einwilligung (bei der Arbeit auch die der Organisation). Informiere die Teilnehmenden, dass du aufnimmst.

## Rückmeldungen und Vorschläge

- Ideen, Fragen und Kommentare: [Discussions](https://github.com/adefelici/dettai/discussions). Jede Version hat in den
  Announcements ihren eigenen Thread.
- Etwas funktioniert nicht: [Issues](https://github.com/adefelici/dettai/issues), mit der Version (Einstellungen →
  Hilfe und Updates) und dem, was du gerade getan hast. Bitte hänge keine Aufnahmen oder Transkripte echter Besprechungen an.
- Aus der App: Einstellungen → **Melden oder vorschlagen**: mit **Senden** kommt sie privat bei den
  DettAI-Entwicklern an, ohne Konto und ohne Namen; oder die bereits ausgefüllte Seite öffnet sich hier auf GitHub.

## Hinweise

Alles bleibt auf deinem Computer: Der Entwickler erhält und verarbeitet deine Aufnahmen nicht und ist weder
Verantwortlicher noch Auftragsverarbeiter dieser Daten. Wer aufnimmt, muss die Beteiligten informieren, wo gesetzlich
nötig ihre Einwilligung einholen (Stimmabdrücke, die nur bei eingeschalteter Personenerkennung entstehen, sind biometrische Daten) und die DSGVO sowie die Gesetze zur Aufzeichnung
von Gesprächen einhalten. Transkripte und Zusammenfassungen werden von KI erzeugt und können Fehler enthalten. Die
Software wird kostenlos „wie besehen“ ohne Gewährleistung bereitgestellt; soweit gesetzlich zulässig, haftet der
Entwickler nicht für Schäden oder Datenverlust. Den vollständigen Text findest du in der App unter Einstellungen → Daten und Datenschutz → Hinweise und
Nutzungsbedingungen.

## Danksagung

Idee und ursprüngliche App: VerbaAI Recorder von Nico Emanuelli, für iPhone, iPad und Mac. Windows-Version: Andrea De
Felici. Komponenten und Lizenzen sind in der App unter Info aufgeführt.

Der Quellcode ist nicht öffentlich: Dieses Repository enthält nur die Versionen zum Installieren.

© 2026 Andrea De Felici. Alle Rechte vorbehalten.
