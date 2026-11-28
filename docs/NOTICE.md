<div align="center">

<img src="img/banner.svg" alt="Krystal" width="100%">

# 📖 Notice d'utilisation de Krystal

**Fonctionnalités · Installation · Utilisation · Dépannage**

</div>

---

## Sommaire

1. [Présentation](#1-présentation)
2. [Fonctionnalités](#2-fonctionnalités)
3. [Installation](#3-installation)
4. [Configuration : le fichier `.env`](#4-configuration--le-fichier-env)
5. [Utilisation au quotidien](#5-utilisation-au-quotidien)
6. [Connecter tes services](#6-connecter-tes-services)
7. [La voix](#7-la-voix)
8. [Routines et tâches de fond](#8-routines-et-tâches-de-fond)
9. [Alertes mail et webhooks](#9-alertes-mail-et-webhooks)
10. [Sécurité](#10-sécurité)
11. [Sauvegarde et restauration](#11-sauvegarde-et-restauration)
12. [Dépannage](#12-dépannage)
13. [Mise à jour et désinstallation](#13-mise-à-jour-et-désinstallation)
14. [Limites connues](#14-limites-connues)

---

## 1. Présentation

Krystal est un **assistant IA personnel** qui tourne sur ton ordinateur. Tu lui parles (ou tu écris), elle agit : elle lit tes mails, gère ton agenda, manipule tes fichiers, cherche sur le web, appelle des APIs, et te répond **à voix haute** avec un pop-up adapté.

Principe de base : **le modèle propose, le code et toi décidez.** Toute action sensible (envoyer un mail, supprimer un fichier, créer un événement…) demande ton clic.

<div align="center">
<img src="img/interface.svg" alt="Interface de Krystal" width="100%">
</div>

**Lire l'interface**

| Zone | Rôle |
|---|---|
| **Panneau gauche** | Logo, horloge, boutons **Comptes**, **Voix**, **Sécurité**, **Verrouiller**, et un encart d'état (modèle actif, voix active). |
| **Orbe central** | Réagit au volume réel de ta voix et de celle de Krystal. Clique dessus (ou barre d'espace) pour couper la voix. |
| **Pop-ups** | Les réponses et les demandes de validation apparaissent ici. |
| **Barre du bas** | Micro, zone de texte, choix de la langue, case **voix** (activer/couper la lecture à voix haute), case **« Krystal »** (mot de réveil). |

---

## 2. Fonctionnalités

<div align="center">
<img src="img/features.svg" alt="Fonctionnalités" width="100%">
</div>

### 📬 Mails (Gmail)
- **Lister** les mails (par défaut : les non lus de la boîte de réception) et **lire** un mail.
- **Répondre** : Krystal rédige la réponse dans la langue de l'expéditeur ; **le corps est modifiable avant l'envoi**.
- **Archiver** un mail (il est aussi marqué comme lu).
- Chaque envoi ou archivage **demande ton clic**.

### 🗓️ Agenda (Google Calendar)
- **Lister** les événements à venir (7 jours par défaut, ou la durée de ton choix).
- **Créer** un événement, après validation.

### 📁 Fichiers
- **Lister**, **lire**, **créer** un dossier ou un fichier texte, **écrire**, **déplacer / renommer**, **supprimer**, **annuler** la dernière modification.
- Krystal n'agit **que dans les dossiers listés dans `KRYSTAL_FILE_ROOTS`** (par défaut `~/Krystal`).
- Une suppression passe par une **corbeille** : elle peut être annulée. Écraser un fichier demande une validation. Une écriture est limitée à 1 Mo.
- Les liens symboliques, les chemins avec `..` et les fichiers de clés / `.env` sont refusés.

### 🌍 Web
- Lit n'importe quelle **page web publique**. Elle ne lit **jamais** ton réseau local (adresses privées refusées).

### 🧩 Catalogue de 62 APIs
Krystal appelle ces APIs en lecture seule. **50 fonctionnent sans clé**, 12 demandent une clé gratuite (voir le tableau du [§4](#4-configuration--le-fichier-env)).

| Catégorie | Nb | Catégorie | Nb |
|---|:-:|---|:-:|
| Science | 10 | Livres | 3 |
| Divers | 7 | Musique | 3 |
| Médias | 5 | Cinéma | 3 |
| Météo | 4 | Cuisine | 3 |
| Géographie | 4 | Jeux | 3 |
| Finance | 4 | Temps | 2 |
| Dev | 4 | Art | 2 |
| France (adresses, communes, data.gouv.fr…) | 3 | Actualités | 2 |

Exemples : prévisions Open-Meteo, qualité de l'air, pays (REST Countries), géocodage OpenStreetMap, jours fériés, API Adresse et API Geo françaises, data.gouv.fr.
> 💡 Pour ajouter une API, il suffit d'une ligne dans `krystal/connectors/registry.py`.

### 👨‍💻 Développement, médias, école
- **GitHub** : notifications, dépôts récents, issues et pull requests d'un dépôt. Plusieurs comptes possibles.
- **YouTube** : recherche de vidéos (présentées dans un pop-up de liens).
- **Pronote** : devoirs, notes, emploi du temps (via la bibliothèque communautaire `pronotepy`, **non officielle**, le fonctionnement varie selon l'établissement).

### 🧠 Mémoire
- **Retenir** un fait durable que *tu* dis toi-même, **lister** tout ce qu'elle sait, **oublier** un fait.
- Elle ne retient **jamais** le contenu d'un mail, d'une page ou d'un fichier lu.

### ⏰ Autonomie
- **Routines** (quotidienne, unique, toutes les N minutes), **heures calmes**, **tâches de fond** qui reprennent après un redémarrage. Voir [§8](#8-routines-et-tâches-de-fond).

### 🪄 Les pop-ups

<div align="center">
<img src="img/popups.svg" alt="Formats de pop-up" width="100%">
</div>

| Format | Contenu |
|---|---|
| **Résumé** | Texte clair, avec des sources numérotées affichées sous la réponse. |
| **Tableau** | Colonnes et lignes, avec **export CSV**. |
| **Liens** | Seuls les liens **vérifiés** sont cliquables. |
| **Document** | Texte en Markdown, avec **impression PDF**. |
| **Image** | Générée avec Gemini. |
| **Carte mentale** | Schéma en SVG. |
| **Validation** | Demande de confirmation pour un mail, un fichier ou un événement. |

### 🌐 Interface en 10 langues
Français, anglais, espagnol, allemand, italien, portugais, néerlandais, arabe (lecture droite-gauche), chinois, japonais. Le sélecteur est dans la barre du bas ; les réponses suivent la langue de ta question.

---

## 3. Installation

<div align="center">
<img src="img/install.svg" alt="Installation en 3 étapes" width="100%">
</div>

### Ce qu'il te faut
- **Python 3.10 ou plus** ([python.org](https://www.python.org/downloads/)). Sous Windows, **coche « Add python.exe to PATH »** pendant l'installation.
- **Une connexion Internet** pour la première installation.
- **Au moins une clé de modèle** : `GEMINI_API_KEY` *ou* `ANTHROPIC_API_KEY` (Ollama peut s'y ajouter en renfort local, voir [§4](#4-configuration--le-fichier-env)).
- Un navigateur : **Chrome ou Edge** conseillés.

### Windows

1. Dézippe le dossier du projet.
2. **Double-clique sur `Krystal.bat`.**
3. Au **premier lancement**, le script :
   - crée un environnement isolé (`.venv`) ;
   - installe les dépendances (1 à 2 minutes) ;
   - crée le fichier `.env` et l'**ouvre dans le Bloc-notes**.
4. **Colle au moins une clé** (`GEMINI_API_KEY=` ou `ANTHROPIC_API_KEY=`), **enregistre** et **ferme** le Bloc-notes.
5. Krystal démarre et ouvre ton navigateur sur **http://127.0.0.1:8765**.

> Pour arrêter Krystal, **ferme la fenêtre noire**.

**Raccourci sur le Bureau (facultatif)** : double-clique sur `Krystal-Raccourci.bat`. Il crée un raccourci avec l'icône de Krystal.

### macOS / Linux

```bash
cd krystal-app
sh lancer.sh
```

Au premier lancement, le script crée `.venv`, installe les dépendances, copie `.env.example` vers `.env`, puis s'arrête : **édite `.env`** (au moins une clé) et relance `sh lancer.sh`.

### Où obtenir une clé ?

| Clé | Où |
|---|---|
| `GEMINI_API_KEY` | Google AI Studio (aistudio.google.com) |
| `ANTHROPIC_API_KEY` | Console Anthropic (console.anthropic.com) |
| `ELEVENLABS_API_KEY` *(facultative)* | elevenlabs.io → Settings → API Keys |

### Vérifier l'installation

Double-clique sur **`Krystal-Diagnostic.bat`** (macOS / Linux : `sh lancer.sh doctor`). Il indique en clair ce qui manque : version de Python, port libre, paquets, clés présentes, accès réseau. **Il n'affiche jamais tes clés.**

---

## 4. Configuration : le fichier `.env`

Le fichier `.env` (créé à partir de `.env.example`) contient tes réglages. **Ne le partage jamais** : il contient tes clés. Il est déjà exclu de Git par le `.gitignore`.

### Modèles

| Variable | Rôle |
|---|---|
| `ANTHROPIC_API_KEY` | Clé Claude. |
| `GEMINI_API_KEY` | Clé Gemini (sert aussi à la voix Gemini et à la création d'images). |
| `KRYSTAL_LLM` | Modèle préféré : `gemini` ou `claude`. Si l'un échoue, Krystal bascule sur l'autre. |
| `OLLAMA_MODEL`, `OLLAMA_URL` | Cerveau **local** de dernier recours, sans quota ni facture (voir ci-dessous). |
| `KRYSTAL_GEMINI_MODEL`, `KRYSTAL_GEMINI_FALLBACK` | Modèles Gemini principal et de repli (facultatif). |
| `KRYSTAL_IMAGE_MODEL` | Modèle de génération d'images (facultatif). |

> **Images :** la génération via Gemini demande un compte AI Studio facturé ; sinon Krystal se replie sur un service gratuit (Pollinations).

**Renfort local avec Ollama**
1. Installe Ollama (ollama.com).
2. Lance `ollama pull llama3.2`.
3. Dans `.env` : `OLLAMA_MODEL=llama3.2` (et `OLLAMA_URL=http://127.0.0.1:11434`).

Krystal l'utilise **en dernier recours**, quand les modèles Gemini / Claude ne répondent pas ou que le quota est épuisé. Garde au moins une clé cloud : le diagnostic en réclame une.

### Voix

| Variable | Rôle |
|---|---|
| `KRYSTAL_VOICE_ENGINE` | `auto` (défaut), `gemini`, `elevenlabs` ou `edge`. |
| `KRYSTAL_GEMINI_VOICE` | Voix Gemini : `Aoede`, `Kore`, `Leda`, `Zephyr`, `Puck`, `Charon`, `Fenrir`, `Orus`. |
| `ELEVENLABS_API_KEY` | Active la voix ElevenLabs. |
| `ELEVENLABS_VOICE_ID` | Voix imposée (sinon tu la choisis dans l'interface). |

Sans aucune clé vocale, Krystal utilise la **voix gratuite** (edge-tts).

### Connexions

| Variable | Service |
|---|---|
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Gmail + Agenda |
| `GITHUB_TOKEN` | GitHub |
| `YOUTUBE_API_KEY` | YouTube |
| `PRONOTE_URL`, `PRONOTE_USER`, `PRONOTE_PASSWORD` | Pronote (nécessite aussi `pip install pronotepy` dans `.venv`) |

### Clés facultatives du catalogue d'APIs

`NEWSAPI_KEY`, `OPENWEATHER_API_KEY`, `TMDB_API_KEY`, `ALPHAVANTAGE_API_KEY`, `FINNHUB_API_KEY`, `GIPHY_API_KEY`, `PEXELS_API_KEY`, `PIXABAY_API_KEY`, `UNSPLASH_ACCESS_KEY`, `WOLFRAM_APPID`, `NASA_API_KEY`. Une API dont la clé est absente reste simplement désactivée.

### Réglages

| Variable | Défaut | Rôle |
|---|---|---|
| `KRYSTAL_FILE_ROOTS` | `~/Krystal` | Dossiers où Krystal a le droit d'agir, séparés par des virgules. |
| `KRYSTAL_QUIET_HOURS` | `23:00-07:00` | Plage où rien d'automatique ne parle. |
| `KRYSTAL_PORT` | `8765` | Port local. |
| `KRYSTAL_MAX_PARALLEL` | `8` | Nombre maximal de demandes en parallèle. |

### Sécurité avancée (laisse vide sauf besoin précis)

`KRYSTAL_ALLOWED_HOSTS` (noms d'hôte supplémentaires), `KRYSTAL_ALLOW_REMOTE=1` (autorise une écoute hors `127.0.0.1`, **déconseillé**), `KRYSTAL_HOOK_HOSTS` (hôte de ton tunnel, voir [§9](#9-alertes-mail-et-webhooks)).

---

## 5. Utilisation au quotidien

### Parler ou écrire
- **Écrire** dans la barre du bas puis Entrée.
- **Parler** : clique sur le micro (●). La reconnaissance vocale utilise ElevenLabs si la clé est présente, sinon celle du navigateur.
- **Couper la voix de Krystal** : clique sur l'orbe ou appuie sur la **barre d'espace**.
- **Désactiver la lecture à voix haute** : décoche la case « voix ».
- **Changer de langue** : sélecteur dans la barre du bas.

### Exemples de demandes

| Tu dis | Krystal fait |
|---|---|
| « Qu'est-ce que j'ai reçu d'important ? » | Lit tes mails non lus et affiche un résumé. |
| « Réponds à Léa que je confirme pour jeudi. » | Rédige une réponse, **te la montre**, attend ton clic. |
| « Qu'est-ce que j'ai cette semaine ? » | Liste tes événements. |
| « Ajoute un dentiste vendredi à 9 h. » | Prépare l'événement et demande validation. |
| « Range mon dossier Téléchargements par type. » | Propose les déplacements, **valide**, puis les exécute (annulables). |
| « Quel temps fera-t-il à Lyon demain ? » | Appelle une API météo. |
| « Compare les 3 meilleurs … dans un tableau. » | Cherche, puis affiche un **tableau** exportable en CSV. |
| « Fais-moi une carte mentale de … » | Affiche une **carte mentale**. |
| « Retiens que mon dentiste s'appelle Dr Martin. » | Enregistre ce fait dans la mémoire. |
| « Qu'est-ce que tu sais sur moi ? » | Liste la mémoire. |
| « Oublie le fait n° 3. » | Supprime ce fait. |
| « Mes devoirs pour cette semaine ? » | Interroge Pronote. |

### Valider une action
Pour toute action sensible, un pop-up **« Validation requise »** s'affiche. Tu peux **Approuver** ou **Refuser**. Pour un mail, **relis le texte** : c'est toi qui engages ton nom.

### Le panneau « Comptes »
- Connecter / déconnecter **plusieurs comptes Google** et **comptes GitHub**.
- Créer des **webhooks** (voir [§9](#9-alertes-mail-et-webhooks)).
- Régler les **alertes mail**.

### Le panneau « Voix »
Choisir ta voix ElevenLabs (**▶ Écouter** pour essayer, **Choisir** pour la mémoriser).

### Le panneau « Sécurité »
Diagnostic en direct et **journal d'audit** de ce que Krystal a fait.

### Le bouton « Verrouiller »
Passe en **mode verrouillé** : plus aucune action, aucune lecture privée, aucune requête sortante, **même si tu cliques sur « Approuver »**. Reclique pour déverrouiller.

---

## 6. Connecter tes services

### Google (Gmail + Agenda)
1. Va sur la **Google Cloud Console** et **crée un projet**.
2. **Active** les API **Gmail** et **Google Calendar**.
3. Crée des identifiants **OAuth de type « Application de bureau »**.
4. Mets `GOOGLE_CLIENT_ID` et `GOOGLE_CLIENT_SECRET` dans `.env`, puis **relance Krystal**.
5. Ouvre dans ton navigateur :
   `http://127.0.0.1:8765/oauth/google/start?account=perso`
   et **accepte**.
6. Pour un **second compte**, répète avec un autre nom : `…/oauth/google/start?account=travail`.

> En mode « test », Google affiche un **avertissement** : c'est normal pour un usage personnel.
> Tes jetons sont **chiffrés** sur ton disque.

### GitHub
- **Un seul compte** : mets `GITHUB_TOKEN` dans `.env`.
- **Plusieurs comptes** : bouton **Comptes → GITHUB** (le jeton est vérifié puis chiffré). Précise ensuite le compte dans ta demande (ex. « mes issues sur le compte perso »).

### YouTube
Mets `YOUTUBE_API_KEY` dans `.env`.

### Pronote
Renseigne `PRONOTE_URL` (adresse `…/pronote/eleve.html` de ton établissement), `PRONOTE_USER`, `PRONOTE_PASSWORD`, puis installe la bibliothèque :
```bash
# Windows
.venv\Scripts\python -m pip install pronotepy
# macOS / Linux
.venv/bin/python -m pip install pronotepy
```

---

## 7. La voix

<div align="center">
<img src="img/brains.svg" alt="Cerveaux, voix et connexions" width="100%">
</div>

- **Moteur automatique** : avec une clé Gemini, Krystal utilise Gemini TTS ; avec ElevenLabs, ta voix choisie ; sinon la **voix gratuite**.
- **Lecture phrase par phrase** : la phrase suivante est préparée pendant que la précédente est dite.
- **Choisir une voix ElevenLabs** : mets `ELEVENLABS_API_KEY` dans `.env`, relance, clique sur **🎙 Voix**. Une voix de la bibliothèque n'apparaît que si tu l'as d'abord ajoutée à **« My Voices »** sur le site d'ElevenLabs.
- **Mot de réveil « Krystal »** : coche la case **« Krystal »**. Il est **désactivé par défaut**. ⚠️ Il utilise la reconnaissance du navigateur : **avec Chrome, l'audio est envoyé à Google tant que c'est activé**. Krystal n'écoute que lorsqu'elle est au repos.

---

## 8. Routines et tâches de fond

### Routines
Demande-les simplement :

> « Chaque matin à 8 h 30, résume mes mails et mon agenda. »
> « Rappelle-moi demain à 18 h d'appeler le garage. »
> « Toutes les 30 minutes, regarde mes notifications GitHub. »

Types disponibles : **quotidienne** (à une heure, sur les jours choisis), **unique** (à une date et heure) et **toutes les N minutes** (avec, si tu veux, une plage horaire, par exemple de 8 h à 22 h).
Gérer : « Liste mes routines », « Supprime la routine 2 ».

### Heures calmes
Plage pendant laquelle **rien d'automatique ne parle**. Par défaut `23:00-07:00`. Modifie `KRYSTAL_QUIET_HOURS` dans `.env` ou demande-le : « Règle mes heures calmes de 22 h à 7 h ».

### Tâches de fond
Pour un travail long (recherche, comparaison…) : « Lance en tâche de fond une recherche sur … (10 minutes) ». Tu peux demander l'état (« Où en sont mes tâches ? ») ou l'arrêter. Elles **reprennent après un redémarrage**.

> Krystal doit être **lancée** (fenêtre ouverte) pour exécuter une routine.

---

## 9. Alertes mail et webhooks

### Alertes mail
**Comptes → ALERTES MAIL.** Les nouveaux mails importants sont signalés par un pop-up (**expéditeur + objet**, sans analyse du contenu par l'IA). La toute première passe mémorise l'existant **sans notifier**.

### Webhooks entrants signés
Pour brancher un outil externe (script, service d'automatisation…) :

1. **Comptes → WEBHOOKS → Créer**, donne un nom (ex. `mon-outil`). Le **secret n'est affiché qu'une seule fois** : copie-le.
2. L'outil envoie une requête `POST /hook/mon-outil` avec deux en-têtes :
   - `X-Krystal-Timestamp` : l'heure Unix en secondes ;
   - `X-Krystal-Signature` : HMAC-SHA256 (en hexadécimal) de `timestamp.corps`, avec ton secret.
3. Règles : tolérance de **5 minutes**, **rejeu refusé**, corps de **64 Ko maximum**.

Exemple de signature en Python :
```python
import hmac, hashlib, time, requests
secret = "TON_SECRET"
ts = str(int(time.time()))
body = b'{"event":"deploy","status":"ok"}'
sig = hmac.new(secret.encode(), ts.encode() + b"." + body, hashlib.sha256).hexdigest()
requests.post("http://127.0.0.1:8765/hook/mon-outil", data=body,
              headers={"X-Krystal-Timestamp": ts, "X-Krystal-Signature": sig})
```
> Le contenu reçu est toujours traité comme **non fiable** : toute action sensible qui en découle demande ta validation.

### Joindre Krystal depuis Internet (tunnel)
Avec un tunnel (cloudflared, ngrok…), mets son nom d'hôte dans `KRYSTAL_HOOK_HOSTS`. Cet hôte n'atteindra **que** `/hook/<nom>` en POST : **l'interface reste inaccessible de l'extérieur**.

---

## 10. Sécurité

<div align="center">
<img src="img/security.svg" alt="Modèle de sécurité" width="100%">
</div>

Trois défenses écrites dans le code (`krystal/core/policy.py`), **indépendantes du modèle** :

1. **Action sensible** (envoyer, supprimer, déplacer, écraser, créer un événement) → **toujours ton clic**.
2. **Contenu externe lu** (mail, page, fichier, issue…) → **toute modification** demande ton clic. Un mail piégé ne peut pas lui faire écrire un fichier ou changer sa mémoire.
3. **Données privées lues** (mails, fichiers, agenda, notes…) → **toute requête vers Internet** demande ton clic, et aucune image n'est générée. Un mail piégé ne peut pas faire fuir ton contenu vers un site.

Le **mode verrouillé** coupe tout.

**Autour de ces défenses :**
- Écoute **locale uniquement** (Krystal refuse de démarrer sinon) ; en-tête `Host` et origine vérifiés ; **secret de session** exigé pour toute écriture ; débit et tailles limités ; en-têtes stricts (CSP, anti-iframe…).
- Jetons Google **chiffrés au repos** (Fernet). La clé maîtresse va dans le trousseau du système si `keyring` est installé, sinon dans `data/.master.key`.
- Secrets **masqués** dans les réponses, erreurs et journaux.
- **Journal d'audit à chaîne de hachage** (`data/audit.log`) : modifier ou effacer une ligne est détecté.
- Web : adresses privées refusées, connexion épinglée sur l'IP vérifiée, redirections revérifiées, taille bornée.
- Fichiers : confinés aux dossiers choisis, corbeille annulable.

**Ce que ça ne couvre pas :**
- un programme malveillant **déjà présent** sur ton ordinateur ;
- les données que tu **envoies volontairement** à Claude, Gemini, ElevenLabs ou Google pour qu'ils répondent ;
- un modèle qui rédigerait un texte trompeur : **relis les pop-ups de validation avant de cliquer.**

---

## 11. Sauvegarde et restauration

La sauvegarde regroupe `data/` : mémoire, comptes, routines, clé maîtresse, journal. Elle est **chiffrée** avec une **phrase secrète d'au moins 10 caractères**.

> ⚠️ **Sans cette phrase, la sauvegarde est irrécupérable. Ne la perds pas.**

**Windows** : double-clique sur `Krystal-Sauvegarde.bat`, puis choisis `1` (sauvegarder) ou `2` (restaurer, il te demande le fichier `.krbk`).

**En ligne de commande** (toutes plateformes) :
```bash
python -m krystal.backup save                 # crée un fichier .krbk
python -m krystal.backup save ma-sauvegarde.krbk
python -m krystal.backup restore ma-sauvegarde.krbk
python -m krystal.backup restore ma-sauvegarde.krbk --into autre-dossier
```
(Dans l'environnement : `.venv\Scripts\python` sous Windows, `.venv/bin/python` ailleurs.)

---

## 12. Dépannage

Premier réflexe : lance **`Krystal-Diagnostic.bat`** (ou `sh lancer.sh doctor`).

| Symptôme | Cause probable | Solution |
|---|---|---|
| « Python est introuvable » | Python absent ou pas dans le PATH | Réinstalle Python en cochant **Add python.exe to PATH**, puis **ferme et rouvre** la fenêtre. |
| « Python est trop ancien » | Version < 3.10 | Installe Python 3.10 ou plus. |
| « Installation impossible » | Pas d'Internet pendant l'installation | Vérifie ta connexion et relance `Krystal.bat`. |
| Le navigateur ne s'ouvre pas | Démarrage lent | Ouvre toi-même **http://127.0.0.1:8765**. |
| Port déjà utilisé | Une autre application (ou une autre Krystal) | Change `KRYSTAL_PORT` dans `.env`, ou ferme l'autre programme. |
| Krystal ne répond pas / erreur de modèle | Clé absente ou invalide, quota dépassé | Vérifie `.env`. Krystal bascule sur l'autre modèle si les deux clés sont là ; sinon utilise Ollama. |
| Pas de voix | Case « voix » décochée, ou navigateur muet | Coche « voix » ; clique une fois sur la page (les navigateurs bloquent le son avant un clic). |
| Micro inactif | Autorisation refusée | Autorise le micro pour `127.0.0.1` dans le navigateur. Utilise Chrome ou Edge. |
| La voix ElevenLabs que tu veux n'apparaît pas | Voix pas dans « My Voices » | Ajoute-la d'abord sur elevenlabs.io. |
| Google affiche un avertissement | Application en mode « test » | Normal pour un usage personnel : continue. |
| Une API du catalogue échoue | Adresse ou clé à corriger | Lance `python -m krystal.connectors.selfcheck` pour voir lesquelles échouent. |
| Pronote ne marche pas | `pronotepy` absent, ou ENT particulier | Installe `pronotepy` ; le fonctionnement varie selon l'établissement. |
| Une action « ne part pas » | Mode verrouillé actif | Reclique sur **Verrouiller** pour déverrouiller. |

---

## 13. Mise à jour et désinstallation

**Mettre à jour** : remplace les fichiers du projet par la nouvelle version **en gardant** `.env` et le dossier `data/`. Au prochain lancement, les dépendances sont réinstallées automatiquement si `requirements.txt` a changé.

**Désinstaller** : ferme Krystal, puis supprime le dossier du projet (et le raccourci du Bureau). Pense à **sauvegarder** `data/` avant si tu veux conserver ta mémoire et tes comptes, et à **révoquer** l'accès de l'application dans ton compte Google.

**Lancer les tests (facultatif)** :
```bash
.venv\Scripts\python -m pytest tests      # Windows
.venv/bin/python -m pytest tests          # macOS / Linux
```
Ils couvrent la logique interne et ne nécessitent pas de réseau.

---

## 14. Limites connues

Krystal est un projet en construction. Pour rester transparent :

- Les **lanceurs `.bat`** ont été relus avec soin mais **n'ont pas encore été exécutés sous Windows** pendant le développement. En cas d'erreur, lance `Krystal-Diagnostic.bat`.
- **Gmail, Agenda, GitHub, YouTube, Pronote, ElevenLabs, la création d'images, les 62 APIs, le mot de réveil** et le serveur web sont écrits d'après leur documentation mais **pas encore éprouvés en conditions réelles**. Si un service renvoie une erreur au premier essai, c'est probablement un détail d'API à ajuster.
- Restent à faire : un **test de bout en bout** dans un vrai navigateur et un **installeur unique**.

Un problème ? Ouvre une *issue* sur GitHub avec le résultat de `Krystal-Diagnostic.bat` (il ne contient jamais tes clés).

---

<div align="center">
<sub>💎 Krystal — le modèle propose, toi et le code décidez.</sub>
</div>
