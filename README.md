<div align="center">

<img src="docs/img/banner.svg" alt="Krystal — ton assistant IA personnel" width="100%">

<br>

### 💎 Parle-lui. Elle lit tes mails, gère ton agenda, fouille le web, range tes fichiers.
### Et rien d'important ne se fait sans ton accord.

<br>

![Python](https://img.shields.io/badge/Python-3.10%2B-58e6ff?style=for-the-badge&logo=python&logoColor=white&labelColor=0b1730)
![Local](https://img.shields.io/badge/Interface-100%25%20locale-3ddc97?style=for-the-badge&labelColor=0b1730)
![Langues](https://img.shields.io/badge/Langues-10-9b7bff?style=for-the-badge&labelColor=0b1730)
![APIs](https://img.shields.io/badge/APIs-62-ffbe5a?style=for-the-badge&labelColor=0b1730)

**[⚡ Installer](#install)** &nbsp;•&nbsp; **[✨ Fonctionnalités](#features)** &nbsp;•&nbsp; **[🛡️ Sécurité](#security)** &nbsp;•&nbsp; **[📖 Notice complète](docs/NOTICE.md)**

</div>

<br>

## 🌌 Un assistant qui a une vraie présence

Krystal n'est pas une fenêtre de chat de plus. C'est un **assistant vocal** qui tourne **sur ton ordinateur**, avec un orbe lumineux qui réagit à ta voix et à la sienne, une horloge, des pop-ups élégants et une interface qui se parle dans **10 langues**.

<div align="center">
<img src="docs/img/interface.svg" alt="Aperçu de l'interface de Krystal" width="100%">
</div>

<br>

<a name="features"></a>
## ✨ Ce que Krystal sait faire

<div align="center">
<img src="docs/img/features.svg" alt="Fonctionnalités de Krystal" width="100%">
</div>

<br>

| | |
|---|---|
| 📬 **Tes mails, sans y passer ta journée** | « Qu'est-ce que j'ai reçu d'important ? » → un résumé clair. Elle rédige la réponse dans la langue de l'expéditeur, tu la modifies si tu veux, et **tu cliques pour envoyer**. |
| 🗓️ **Un agenda qui s'écrit tout seul** | « Mets un rendez-vous jeudi à 14 h » → un pop-up de validation, puis c'est dans ton calendrier Google. |
| 📁 **Des fichiers rangés par la voix** | Lire, créer, déplacer, renommer. Une suppression passe par la **corbeille** et peut être **annulée**. Krystal ne touche qu'aux dossiers que tu lui as ouverts. |
| 🌍 **Le web et 62 APIs à portée de phrase** | Météo, actualités, science, cinéma, finance, jours fériés, adresses et communes de France… **50 APIs fonctionnent sans aucune clé.** |
| ⏰ **Des routines et un travail de fond** | Un point chaque matin, un rappel unique, une vérification toutes les N minutes. Des recherches longues tournent en arrière-plan et **reprennent après un redémarrage**. « Heures calmes » incluses : la nuit, silence. |
| 🔔 **Des alertes qui te trouvent** | Nouveaux mails importants signalés en pop-up, et **webhooks signés** pour brancher tes propres outils. |
| 🧠 **Une mémoire que tu contrôles** | Elle retient ce que **toi** tu lui demandes de retenir. Tu peux tout lister et tout oublier. |
| 👨‍💻 **GitHub, YouTube, Pronote** | Notifications, dépôts, issues (plusieurs comptes), recherche de vidéos, devoirs et notes scolaires. |

<br>

## 🪄 Un pop-up pour chaque demande

Krystal choisit elle-même le **bon format de réponse** : tu poses la question, elle décide si un résumé, un tableau ou une image sera le plus utile.

<div align="center">
<img src="docs/img/popups.svg" alt="Formats de réponse" width="100%">
</div>

<br>

## 🎙️ Tu choisis le cerveau. Et la voix.

<div align="center">
<img src="docs/img/brains.svg" alt="Modèles, voix et connexions" width="100%">
</div>

- **Gemini, Claude ou Ollama** : une seule clé suffit pour démarrer. Si un modèle est indisponible, Krystal **bascule automatiquement** sur l'autre.
- Envie d'un **filet de sécurité sans quota ni facture** ? Ajoute **Ollama** : un cerveau local prend le relais en dernier recours.
- **Pas de clé vocale ?** Krystal parle quand même, avec une voix gratuite.
- Un **mot de réveil « Krystal »** est disponible (désactivé par défaut).

<br>

<a name="security"></a>
## 🛡️ Le modèle propose. Toi et le code décidez.

Un assistant qui lit tes mails doit pouvoir résister à un **mail piégé**. Krystal ne mise pas sur la sagesse du modèle : les garde-fous sont **écrits dans le code**.

<div align="center">
<img src="docs/img/security.svg" alt="Modèle de sécurité" width="100%">
</div>

- 🔒 Écoute **locale uniquement** : l'interface n'est jamais exposée sur le réseau.
- 🔑 Jetons Google **chiffrés au repos**, clés API **masquées partout**.
- 📜 Un **journal d'audit à chaîne de hachage** : toucher à une ligne est détecté.
- 🧳 **Sauvegarde chiffrée** de toutes tes données en un double-clic.

<br>

<a name="install"></a>
## ⚡ Prête en 3 étapes

<div align="center">
<img src="docs/img/install.svg" alt="Installation en 3 étapes" width="100%">
</div>

```bash
# Windows : double-clique sur Krystal.bat
# macOS / Linux :
sh lancer.sh
```

Krystal s'ouvre alors dans ton navigateur sur **http://127.0.0.1:8765** (Chrome ou Edge conseillés).

👉 **Le guide pas à pas, avec toutes les options, est dans la [notice complète](docs/NOTICE.md).**

<br>

## 🧭 Où en est le projet ?

Krystal est un projet **en construction active**. La logique interne est couverte par une centaine de tests automatiques, mais les connexions aux services externes (Gmail, Agenda, GitHub, YouTube, Pronote, ElevenLabs, génération d'images, catalogue d'APIs, mot de réveil) sont écrites d'après leur documentation officielle et **demandent encore des essais en conditions réelles**. Un souci ? Lance `Krystal-Diagnostic.bat` et ouvre une *issue* avec son résultat (il n'affiche jamais tes clés).

<br>

<div align="center">

### 💎 Donne-lui une étoile si Krystal te plaît ⭐

<sub>Fait avec soin, dans les tons cyan et violet d'un cristal.</sub>

</div>
