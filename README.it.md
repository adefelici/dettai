<p align="center"><img src="dettai-logo.png" width="128" alt="DettAI"></p>

# DettAI

🇬🇧 [English](README.md) · 🇮🇹 Italiano · 🇫🇷 [Français](README.fr.md) · 🇩🇪 [Deutsch](README.de.md) · 🇪🇸 [Español](README.es.md)

Registra, trascrive e riassume riunioni e call **sul tuo PC Windows**. Audio e testi escono dal computer solo se lo
scegli tu: verso il tuo telefono o nella copia di sicurezza in remoto, sempre cifrati, oppure i soli testi verso un assistente AI.
Le impronte vocali mai.

## Scaricare

Dalla pagina [Releases](https://github.com/adefelici/dettai/releases/latest):

- **DettAI-x.y.z-installazione.exe**: si installa per il tuo utente, senza permessi di amministratore, e si
  aggiorna da sola.
- **DettAI-x.y.z-portabile.zip**: si estrae e si avvia `dettai.exe`. Avvisa quando esce una versione nuova.

Serve Windows 10 o 11 a 64 bit. Al primo avvio l'app scarica i modelli: circa 700 MB per la trascrizione, gli altri
quando servono.

### Verificare il file

Ogni versione ha un file `SHA256SUMS` con le impronte dei file. In PowerShell:

```powershell
Get-FileHash .\DettAI-x.y.z-installazione.exe -Algorithm SHA256
```

L'impronta deve essere uguale a quella scritta in `SHA256SUMS`.

### Avviso di Windows

L'installatore non è firmato digitalmente, quindi al primo avvio Windows può mostrare «Windows ha protetto il PC».
Fai clic su **Ulteriori informazioni**, poi su **Esegui comunque**.

## Cosa fa

- **Registra** il microfono, l'audio del PC (anche più uscite insieme, per esempio cuffie e casse) o le call, con te
  e gli altri su canali separati. Prima di registrare scegli le fonti; durante la registrazione microfono e audio del
  PC si mettono in muto e il video si spegne e si riaccende. Parte anche da sola quando inizia una call su Teams,
  Zoom, Webex e altri. La registrazione ha sempre la precedenza: gli altri lavori girano uno alla volta, a bassa
  priorità, e si fermano all'istante quando parte una call.
- **Trascrive** mentre si parla, separa le voci e, se lo accendi, riconosce le persone. Un vocabolario scrive nomi e
  sigle come vuoi tu.
- **Riassume** con un modello AI che gira sul computer: titolo, riassunto, punti chiave, decisioni e azioni con chi
  le deve fare. I numeri delle decisioni sono controllati sulla trascrizione; quelle dedotte senza un «abbiamo
  deciso» restano da confermare con un clic. L'AI si può spegnere; nella pagina dei modelli c'è quello consigliato
  per il tuo PC.
- **Oggi e Settimana**: le registrazioni del giorno e le tue azioni aperte da segnare come fatte (quelle degli
  altri restano nei riassunti, da leggere), la sintesi della settimana. Calendario, mappa dei luoghi, cartelle e
  filtri per tag e persone.
- **Chiedi a DettAI**: domande su una registrazione o su tutto l'archivio, con tabelle e grafici quando li chiedi,
  e comandi a parole (apri, esporta, rivedi, imposta…).
- **Assistenti AI** (facoltativo, spento di partenza): un connettore permette a Claude, ChatGPT e altri assistenti
  compatibili con MCP di leggere i testi delle registrazioni (mai audio né impronte vocali), di controllare i
  riassunti e di proporre correzioni, che accetti o scarti in DettAI. Ogni lettura resta in un registro.
- **Durante la registrazione** una sovrimpressione mostra le ultime frasi, con i pulsanti per aggiungere una **nota**
  o fare una **schermata** in quel punto preciso e quelli delle fonti (microfono, audio del PC, video, slide), con
  gli stessi colori della pagina. Non si vede quando condividi lo schermo.
- **Video e slide**, se vuoi: il video della riunione (fisso sulla finestra della call, o sulla sorgente che scegli),
  le slide condivise salvate da sole, con il testo letto dall'OCR di Windows (si cerca anche quello) e una
  descrizione dell'AI su richiesta.
- **Rivedi a schermo intero**: il video, le slide in una finestrella spostabile, i sottotitoli con chi parla, note,
  azioni e decisioni al loro momento, il riassunto a lato.
- **Esporta** in Markdown, testo, sottotitoli VTT e verbale Word o PDF, e **in formato DettAI** per passare una
  registrazione completa a un collega, senza impronte vocali. **Importa** le registrazioni di Teams (MP4 con la
  trascrizione VTT) e i file DettAI.
- **Bozza di mail** con il riepilogo: la rileggi, la correggi e la apri nel tuo programma di posta. DettAI non spedisce
  niente.
- **Col telefono** (app per Android, in prova): registri col telefono e ritrovi tutto sul PC, che distingue chi parla e
  rimanda riassunto, decisioni e azioni. Si collega inquadrando un codice, da Impostazioni → Telefono.
- **Copia di sicurezza** ogni giorno nella cartella che scegli e, se vuoi, una copia cifrata nel tuo OneDrive o Google
  Drive (Google Drive è ancora in prova). Si ripristina anche su un PC nuovo.
- **Filtro parolacce** facoltativo: *** nel testo e nelle esportazioni, un bip all'ascolto.
- Traduce, cerca nell'archivio, taglia e migliora l'audio. In italiano, inglese, francese, tedesco e spagnolo.

## Privacy

Trascrizione, voci, AI e traduzione girano sul computer. In rete vanno solo lo scarico dei modelli, la prima volta,
e il controllo degli aggiornamenti: una richiesta anonima a GitHub per sapere qual è l'ultima versione.

Solo se accendi la mappa (facoltativa), vanno a OpenStreetMap i riquadri della mappa e le coordinate delle
registrazioni, mai il loro contenuto.

Solo se colleghi il telefono (facoltativo), le registrazioni passano tra telefono e PC, cifrate con una chiave che sta
solo sui due: direttamente sulla tua rete, o attraverso il tuo Google Drive o OneDrive se lo scegli tu.

Solo se attivi la copia cifrata in remoto (facoltativa), audio, schermate e testi vanno nel tuo OneDrive o Google Drive, cifrati sul
PC con una chiave che hai solo tu: il servizio non li può leggere, e nemmeno lo sviluppatore.

Solo se accendi il connettore per gli assistenti AI (facoltativo), i testi delle registrazioni che l'assistente
legge vanno al servizio di quell'assistente (per esempio Anthropic o OpenAI), secondo le sue condizioni. Spegnendo
il connettore la copia per gli assistenti si cancella.

### Riconoscimento delle voci

DettAI separa le voci di una registrazione («Persona 1», «Persona 2»). Il riconoscimento delle persone a cui dai un nome è **spento di partenza**: si accende da Impostazioni → Dati e privacy → Impronte vocali → «Riconosci le persone dalla voce», solo dopo un foglio di consenso.

- **Cosa si crea**: per ogni voce riconosciuta un'«impronta vocale», una sequenza di numeri che descrive la voce, non l'audio. Sono dati biometrici.
- **Dove restano**: solo sul tuo PC; calcolo e confronto avvengono sul PC e lo sviluppatore non le riceve mai.
- **Per quanto**: finché la persona è tra le voci note; in Impostazioni → Dati e privacy → Impronte vocali scegli dopo quanto si dimentica una persona non sentita (7 giorni di partenza, 30 giorni, 3 mesi, 12 mesi) e per quanto restano le impronte delle voci senza nome (Subito, 1 giorno, 7 giorni di partenza, 30 giorni), così puoi riconoscerle e dare loro un nome in «Da riconoscere». Una registrazione consolidata perde subito tutte le impronte delle sue voci.
- **Come cancellarle**: Voci → «Dimentica» (anche dalle registrazioni) o «Dimentica tutte le voci»; spegnere il riconoscimento le cancella tutte.
- **Cosa non facciamo**: nessun altro uso, nessuna deduzione di emozioni, età o sesso, nessun addestramento di modelli.
- **Consenso**: prima di dare il nome alla voce di un'altra persona serve il suo consenso (al lavoro anche quello dell'organizzazione). Informa i partecipanti che registri.

## Commenti e suggerimenti

- Idee, domande e commenti: [Discussioni](https://github.com/adefelici/dettai/discussions). Ogni versione ha la sua
  discussione negli Annunci.
- Qualcosa non funziona: [Issue](https://github.com/adefelici/dettai/issues), con la versione (Impostazioni →
  Aiuto e aggiornamenti) e cosa stavi facendo. Non allegare registrazioni o trascrizioni di riunioni vere.
- Dall'app: Impostazioni → **Segnala o suggerisci**: con **Invia** arriva in privato a chi sviluppa DettAI,
  senza account e senza nome; oppure si apre qui su GitHub già compilata.

## Avvertenze

Tutto resta sul tuo computer: lo sviluppatore non riceve né tratta le tue registrazioni e non è titolare né
responsabile del trattamento di quei dati. Chi registra risponde dell'informativa alle persone coinvolte, del loro
consenso dove la legge lo richiede (le impronte vocali, create solo se accendi il riconoscimento delle persone, sono dati biometrici) e del rispetto del GDPR e delle leggi sulle
registrazioni delle conversazioni. Trascrizioni e riassunti sono generati dall'AI e possono contenere errori. Il
software è fornito gratuitamente «così com'è», senza garanzie; nei limiti di legge lo sviluppatore non risponde di danni
o perdite di dati. Il testo completo è nell'app, in Impostazioni → Dati e privacy → Avvertenze e condizioni d'uso.

## Crediti

Idea e app originale: VerbaAI Recorder di Nico Emanuelli, per iPhone, iPad e Mac. Versione per Windows: Andrea De
Felici. Componenti e licenze sono elencati nell'app, in Informazioni.

Il codice sorgente non è pubblico: qui ci sono solo le versioni da installare.

© 2026 Andrea De Felici. Tutti i diritti riservati.
