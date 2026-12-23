<p align="center"><img src="dettai-logo.png" width="128" alt="DettAI"></p>

# DettAI

🇬🇧 [English](README.md) · 🇮🇹 [Italiano](README.it.md) · 🇫🇷 Français · 🇩🇪 [Deutsch](README.de.md) · 🇪🇸 [Español](README.es.md)

Enregistre, transcrit et résume réunions et appels **sur votre PC Windows**. L'audio et les textes ne quittent
l'ordinateur que si vous le choisissez : vers votre téléphone ou dans la sauvegarde à distance, toujours chiffrés, ou les seuls
textes vers un assistant IA. Les empreintes vocales, jamais.

> L'application est disponible en **anglais, italien, français, allemand et espagnol** (Paramètres → Général →
> Langue et apparence). La transcription, la traduction et les résumés gèrent aussi plusieurs langues.

## Télécharger

Depuis la page [Releases](https://github.com/adefelici/dettai/releases/latest) :

- **DettAI-x.y.z-installazione.exe** : s'installe pour votre utilisateur, sans droits d'administrateur, et se met à
  jour toute seule.
- **DettAI-x.y.z-portabile.zip** : à décompresser, puis lancez `dettai.exe`. Elle vous prévient quand une nouvelle
  version est disponible.

Windows 10 ou 11 en 64 bits requis. Au premier démarrage, l'application télécharge ses modèles : environ 700 Mo pour
la transcription, les autres au moment où ils servent.

### Vérifier le fichier

Chaque version contient un fichier `SHA256SUMS` avec les empreintes de ses fichiers. Dans PowerShell :

```powershell
Get-FileHash .\DettAI-x.y.z-installazione.exe -Algorithm SHA256
```

L'empreinte doit être identique à celle inscrite dans `SHA256SUMS`.

### Avertissement de Windows

Le programme d'installation n'est pas signé numériquement : au premier lancement, Windows peut afficher « Windows a
protégé votre ordinateur ». Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.

## Ce que fait DettAI

- **Enregistre** le microphone, l'audio du PC (même plusieurs sorties à la fois, par exemple casque et
  haut-parleurs) ou les appels, avec vous et les autres sur des canaux séparés. Vous choisissez les sources avant
  d'enregistrer ; pendant l'enregistrement, le micro et l'audio du PC se coupent et la vidéo s'arrête et reprend.
  Elle peut démarrer toute seule quand un appel commence sur Teams, Zoom, Webex et d'autres. L'enregistrement a
  toujours la priorité : les autres tâches passent une à la fois, en basse priorité, et s'arrêtent immédiatement
  quand un appel démarre.
- **Transcrit** pendant que l'on parle, sépare les voix et, si vous l'activez, reconnaît les personnes. Un
  vocabulaire écrit les noms et les sigles comme vous le voulez.
- **Résume** avec un modèle d'IA qui tourne sur l'ordinateur : titre, résumé, points clés, décisions et actions
  avec la personne qui doit les faire. Les chiffres des décisions sont vérifiés dans la transcription ; celles
  déduites sans un «nous avons décidé» restent à confirmer d'un clic. L'IA peut être désactivée ; la page des
  modèles indique celui qui est recommandé pour votre PC.
- **Aujourd'hui et Semaine** : les enregistrements du jour et vos actions ouvertes à cocher une fois faites (celles
  des autres restent dans les résumés, à lire), plus la synthèse de la semaine. Calendrier, carte des lieux,
  dossiers et filtres par tag et par personne.
- **Demander à DettAI** : des questions sur un enregistrement ou sur toute l'archive, avec des tableaux et des
  graphiques sur demande, et des commandes en langage courant (ouvrir, exporter, revoir, régler...).
- **Assistants IA** (facultatif, désactivé par défaut) : un connecteur permet à Claude, ChatGPT et aux autres
  assistants compatibles MCP de lire le texte des enregistrements (jamais l'audio ni les empreintes vocales), de
  vérifier les résumés et de proposer des corrections, que vous acceptez ou rejetez dans DettAI. Chaque lecture est
  enregistrée.
- **Pendant l'enregistrement**, une superposition affiche les dernières phrases, avec des boutons pour ajouter une
  **note** ou prendre une **capture d'écran** à cet instant précis et ceux des sources (micro, audio du PC, vidéo,
  diapositives), aux mêmes couleurs que l'app. Elle n'est pas visible quand vous partagez votre écran.
- **Vidéo et diapositives**, si vous le souhaitez : la vidéo de la réunion (fixée sur la fenêtre de l'appel, ou sur
  la source que vous choisissez), les diapositives partagées enregistrées automatiquement, avec leur texte lu par
  l'OCR de Windows (on peut aussi le rechercher) et une description par l'IA sur demande.
- **Revoir en plein écran** : la vidéo, les diapositives dans une petite fenêtre déplaçable, les sous-titres avec
  qui parle, les notes, les actions et les décisions à leur moment, le résumé sur le côté.
- **Exporte** en Markdown, texte, sous-titres VTT et compte rendu Word ou PDF, et **au format DettAI** pour transmettre un
  enregistrement complet à un collègue, sans empreintes vocales. **Importe** les enregistrements de Teams (MP4 avec
  la transcription VTT) et les fichiers DettAI.
- **Brouillon d'e-mail** avec le récapitulatif : vous le relisez, le corrigez et l'ouvrez dans votre logiciel de
  messagerie. DettAI n'envoie rien.
- **Avec le téléphone** (application Android, en test) : vous enregistrez avec le téléphone et retrouvez tout sur le PC,
  qui distingue les voix et renvoie résumé, décisions et actions. On le relie en scannant un code, depuis Paramètres →
  Téléphone.
- **Copie de sauvegarde** chaque jour dans le dossier de votre choix et, si vous voulez, une copie chiffrée dans votre
  OneDrive ou Google Drive (ce dernier encore en test). Elle se restaure aussi sur un nouveau PC.
- **Filtre des grossièretés** facultatif : *** dans le texte et dans les exportations, un bip à l'écoute.
- Traduit, recherche dans l'archive, coupe et améliore l'audio. En italien, anglais, français, allemand et
  espagnol.

## Confidentialité

La transcription, les voix, l'IA et la traduction tournent sur l'ordinateur. Le seul trafic réseau est le
téléchargement des modèles, la première fois, et la recherche de mises à jour : une requête anonyme à GitHub pour
connaître la dernière version.

Seulement si vous activez la carte (facultative), les tuiles et les coordonnées des enregistrements (jamais leur
contenu) passent par OpenStreetMap.

Seulement si vous connectez le téléphone (facultatif), les enregistrements passent entre le téléphone et le PC, chiffrés
avec une clé qui ne se trouve que sur ces deux appareils : directement sur votre réseau, ou par votre Google Drive ou
OneDrive si vous le choisissez.

Seulement si vous activez la sauvegarde chiffrée à distance (facultative), l'audio, les captures et les textes vont dans votre OneDrive ou
Google Drive, chiffrés sur le PC avec une clé que vous seul avez : le service ne peut pas les lire, le développeur non plus.

Seulement si vous activez le connecteur pour les assistants IA (facultatif), le texte des enregistrements que
l'assistant lit va au service de cet assistant (par exemple Anthropic ou OpenAI), selon ses conditions. Désactiver
le connecteur efface la copie destinée aux assistants.

### Reconnaissance des voix

DettAI sépare les voix d'un enregistrement (« Personne 1 », « Personne 2 »). La reconnaissance des personnes auxquelles vous donnez un nom est **désactivée par défaut** : on l'active dans Paramètres → Données et confidentialité → Empreintes vocales → « Reconnaître les personnes à leur voix », seulement après une feuille de consentement.

- **Ce qui est créé** : pour chaque voix reconnue, une « empreinte vocale », une suite de nombres qui décrit la voix, pas l'audio. Ce sont des données biométriques.
- **Où elles restent** : uniquement sur votre PC ; le calcul et la comparaison se font sur le PC et le développeur ne les reçoit jamais.
- **Combien de temps** : tant que la personne fait partie des voix connues ; dans Paramètres → Données et confidentialité → Empreintes vocales, vous choisissez après combien de temps une personne non entendue est oubliée (7 jours par défaut, 30 jours, 3 mois, 12 mois) et combien de temps les empreintes des voix sans nom sont gardées (Tout de suite, 1 jour, 7 jours par défaut, 30 jours), pour pouvoir les reconnaître et leur donner un nom dans « À identifier ». Un enregistrement consolidé perd tout de suite toutes les empreintes de ses voix.
- **Comment les supprimer** : Voix → « Oublier » (y compris dans les enregistrements) ou « Oublier toutes les voix » ; désactiver la reconnaissance les supprime toutes.
- **Ce que nous ne faisons pas** : aucun autre usage, aucune déduction d'émotions, d'âge ou de sexe, aucun entraînement de modèles.
- **Consentement** : avant de donner un nom à la voix d'une autre personne, il faut son consentement (au travail, aussi celui de l'organisation). Informez les participants que vous enregistrez.

## Commentaires et suggestions

- Idées, questions et commentaires : [Discussions](https://github.com/adefelici/dettai/discussions). Chaque version a
  son propre fil dans Announcements.
- Quelque chose ne fonctionne pas : [Issues](https://github.com/adefelici/dettai/issues), en indiquant la version
  (Paramètres → Aide et mises à jour) et ce que vous faisiez. Merci de ne pas joindre d'enregistrements ni de transcriptions
  de vraies réunions.
- Depuis l'application : Paramètres → **Signaler ou suggérer** : avec **Envoyer**, elle arrive en
  privé à l'équipe de DettAI, sans compte et sans nom ; ou bien la page s'ouvre ici sur GitHub, déjà remplie.

## Avertissements

Tout reste sur votre ordinateur : le développeur ne reçoit ni ne traite vos enregistrements et n'est ni responsable du
traitement ni sous-traitant de ces données. La personne qui enregistre doit informer les personnes concernées, recueillir
leur consentement lorsque la loi l'exige (les empreintes vocales, créées seulement si vous activez la reconnaissance des personnes, sont des données biométriques) et respecter le RGPD et
les lois sur l'enregistrement des conversations. Transcriptions et résumés sont générés par l'IA et peuvent contenir des
erreurs. Le logiciel est fourni gratuitement « en l'état », sans garantie ; dans les limites de la loi, le développeur
n'est pas responsable des dommages ni des pertes de données. Le texte complet se trouve dans l'application, sous Paramètres
→ Données et confidentialité → Avertissements et conditions d'utilisation.

## Crédits

Idée et application d'origine : VerbaAI Recorder de Nico Emanuelli, pour iPhone, iPad et Mac. Version Windows : Andrea
De Felici. Les composants et leurs licences sont listés dans l'application, sous À propos.

Le code source n'est pas public : ce dépôt ne contient que les versions à installer.

© 2026 Andrea De Felici. Tous droits réservés.
