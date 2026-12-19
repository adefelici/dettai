<p align="center"><img src="dettai-logo.png" width="128" alt="DettAI"></p>

# DettAI

🇬🇧 [English](README.md) · 🇮🇹 [Italiano](README.it.md) · 🇫🇷 [Français](README.fr.md) · 🇩🇪 Deutsch · 🇪🇸 [Español](README.es.md)

Nimmt Besprechungen und Anrufe **auf deinem Windows-PC** auf, transkribiert und fasst sie zusammen. Audio, Texte und
Stimmabdrücke verlassen den Computer nie.

> Die App gibt es auf **Englisch, Italienisch, Französisch, Deutsch und Spanisch** (Einstellungen → Darstellung →
> App-Sprache). Transkription, Übersetzung und Zusammenfassungen beherrschen ebenfalls mehrere Sprachen.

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

- Nimmt das Mikrofon, den PC-Ton oder Anrufe auf, mit dir und den anderen auf getrennten Kanälen. Die Aufnahme kann
  von selbst starten, wenn ein Anruf in Teams, Zoom, Webex und anderen beginnt.
- Transkribiert, während gesprochen wird, erkennt Stimmen und erstellt Titel, Zusammenfassung, Kernpunkte und
  Aufgaben mit einem KI-Modell, das auf dem Computer läuft.
- Die Aufnahme hat Vorrang: Verfeinerung, Video, Zusammenfassungen und die anderen Aufgaben nach dem Anruf laufen
  nacheinander, mit niedriger Priorität und CPU-Grenze, und halten sofort an, wenn ein neuer Anruf beginnt.
- Während der Aufnahme zeigt ein verschiebbares Overlay die letzten Sätze, mit Schaltflächen, um an genau dieser
  Stelle eine **Notiz** hinzuzufügen oder ein **Bildschirmfoto** zu machen. Beides ist beim Teilen deines Bildschirms
  nicht sichtbar.
- Ordnet Aufnahmen in Ordnern und Unterordnern; Notizen und Bildschirmfotos sind auf der Player-Leiste markiert und
  neben der Transkription aufgelistet.
- Auf Wunsch nimmt sie auch das Video der Besprechung oder eines gewählten Fensters auf (wenige Bilder pro Sekunde, MP4
  mit Ton, in der App zusammen mit dem Transkript anzusehen), merkt sich den Ort der Aufnahmen, speichert geteilte
  Folien von selbst und beschreibt Bildschirmfotos mit KI. Exportiert das Protokoll nach Word, filtert nach Tag und
  Person.
- Übersetzt, durchsucht das Archiv, beantwortet Fragen zu deinen Aufnahmen und lässt dich das Audio zuschneiden.

## Datenschutz

Transkription, Stimmen, KI und Übersetzung laufen auf dem Computer. Im Netz fließen nur der Download der Modelle, beim
ersten Mal, und die Update-Prüfung: eine anonyme Anfrage an GitHub nach der neuesten Version.

Nur wenn du die Karte einschaltest (optional), gehen Kartenkacheln und die Koordinaten der Aufnahmen (nie ihr
Inhalt) an OpenStreetMap.

### Stimmerkennung

DettAI trennt die Stimmen einer Aufnahme („Person 1“, „Person 2“). Das Erkennen der Personen, denen du einen Namen gibst, ist **standardmäßig aus**: Du schaltest es unter Einstellungen → Transkription und Stimmen → Stimmen → „Personen an der Stimme erkennen“ ein, erst nach einem Einwilligungsblatt.

- **Was entsteht**: für jede erkannte Stimme ein „Stimmabdruck“, eine Zahlenfolge, die die Stimme beschreibt, nicht das Audio. Das sind biometrische Daten.
- **Wo sie bleiben**: nur auf deinem PC; Berechnung und Abgleich laufen auf dem PC, und der Entwickler erhält sie nie.
- **Wie lange**: solange die Person zu den bekannten Stimmen gehört; unter Einstellungen → Transkription und Stimmen → Stimmen wählst du, nach welcher Zeit eine nicht gehörte Person vergessen wird (standardmäßig 7 Tage, 30 Tage, 3 Monate, 12 Monate) und wie lange die Stimmabdrücke von Stimmen ohne Namen bleiben (Sofort, 1 Tag, standardmäßig 7 Tage, 30 Tage), damit du sie unter „Zu erkennen“ erkennen und benennen kannst. Eine konsolidierte Aufnahme verliert sofort alle Stimmabdrücke ihrer Stimmen.
- **Wie du sie löschst**: Stimmen → „Vergessen“ (auch aus den Aufnahmen) oder „Alle Stimmen vergessen“; das Ausschalten der Erkennung löscht alle.
- **Was wir nicht tun**: keine andere Nutzung, kein Schluss auf Gefühle, Alter oder Geschlecht, kein Training von Modellen.
- **Einwilligung**: Bevor du der Stimme einer anderen Person einen Namen gibst, brauchst du ihre Einwilligung (bei der Arbeit auch die der Organisation). Informiere die Teilnehmenden, dass du aufnimmst.

## Rückmeldungen und Vorschläge

- Ideen, Fragen und Kommentare: [Discussions](https://github.com/adefelici/dettai/discussions). Jede Version hat in den
  Announcements ihren eigenen Thread.
- Etwas funktioniert nicht: [Issues](https://github.com/adefelici/dettai/issues), mit der Version (Einstellungen →
  Hilfe und Updates) und dem, was du gerade getan hast. Bitte hänge keine Aufnahmen oder Transkripte echter Besprechungen an.
- Aus der App (ab 0.8.14): Einstellungen → Hilfe und Updates → **Melden oder vorschlagen**: mit **Senden** kommt sie privat bei den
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
