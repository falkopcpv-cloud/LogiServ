<p align="center"><img src="logo.png" width="120" alt="LogiServ"></p>
<h1 align="center">LogiServ</h1>
<p align="center"><b>Crée, protège et gère ton serveur Discord en quelques clics.</b><br>Application Windows gratuite, en français · Créée par FALKO</p>
<p align="center"><a href="https://github.com/falkopcpv-cloud/LogiServ/releases/latest/download/LogiServ-Setup.exe"><b>⬇️ Télécharger LogiServ pour Windows</b></a> · <a href="https://discord.gg/FcjNTTEDVP">💬 Rejoindre le Discord</a> · <a href="CONFIDENTIALITE.md">🔒 Confidentialité</a></p>

<p align="center"><img src="images/accueil.png" width="800" alt="Écran d'accueil de LogiServ"></p>

## Ce que fait LogiServ

- 🛡️ **Protège ton serveur** : AutoMod (insultes, arnaques, spam, mentions de masse), salon piège anti-bots, verrouillage d'urgence.
- 🎥 **Serveur Streamer** : choisis Twitch, YouTube, TikTok et Kick, LogiServ n'affiche que ce qui te concerne.
- 🔴 **Alertes** : lives Twitch et Kick, vidéos, shorts et lives YouTube.
- 👥 **Serveur Communauté** : rôles et salons entre amis, rôles par genre de jeu.
- 👋 **Accueil** : carte de bienvenue, rôle automatique, compteur de membres, questions à l'arrivée.
- 🎫 **Au quotidien** : tickets privés, rôles à choisir, avis, statistiques.
- 💾 **Sauvegarde** des rôles, des salons et de l'accueil, gardée sur ton PC.

## En images

| Un aperçu avant chaque modèle | Statistiques |
|---|---|
| <img src="images/apercu.png" width="400" alt="Aperçu d'un modèle"> | <img src="images/statistiques.png" width="400" alt="Statistiques"> |

| Rôles prêts à l'emploi | Carte de bienvenue |
|---|---|
| <img src="images/roles.png" width="400" alt="Rôles du modèle Streamer"> | <img src="images/bienvenue.png" width="400" alt="Carte de bienvenue"> |

*Captures en mode démo : les chiffres et les noms sont des exemples.*

## Pourquoi tu peux avoir confiance

- **Ton mot de passe Discord n'est jamais demandé.** La connexion se fait sur la page officielle de Discord, dans ton navigateur.
- **Aucun droit administrateur Windows nécessaire.** L'appli s'installe dans ton dossier utilisateur.
- **Les modèles montrent un aperçu avant de s'appliquer.**
- **Chaque mise à jour est signée.** L'appli vérifie la signature avant de l'installer.
- **Les connexions avec le service LogiServ sont chiffrées** depuis la version 1.21.1.
- **Chaque serveur est séparé** : les réglages d'un serveur ne sont pas partagés avec un autre.
- **Tu gardes la main** : expulse le bot et ses réglages pour ton serveur sont effacés.

Le détail est dans la page [🔒 Confidentialité](CONFIDENTIALITE.md).

## Installation

1. Télécharge **LogiServ-Setup.exe** avec le lien en haut de la page.
2. Ouvre-le et clique sur **⬇ Installer**.
3. Lance LogiServ et clique sur **🔑 Se connecter avec Discord**.

LogiServ se met ensuite à jour tout seul.
Pour le désinstaller : *Paramètres Windows → Applications → LogiServ → Désinstaller*.

### Windows affiche « éditeur inconnu » ?

C'est normal : LogiServ est gratuit et n'a pas de certificat Windows payant. Vérifie d'abord que tu l'as téléchargé **ici**, puis contrôle le fichier comme expliqué ci-dessous. Ensuite : **Informations complémentaires → Exécuter quand même**. Si tu as un doute, ne l'installe pas et viens nous poser la question sur Discord.

### Vérifier le fichier (facultatif)

Chaque version publiée affiche l'empreinte **SHA-256** du fichier dans ses notes. Dans PowerShell, depuis le dossier du téléchargement :

```powershell
Get-FileHash .\LogiServ-Setup.exe
```

Le résultat doit être identique, sans tenir compte des majuscules. Sinon, n'ouvre pas le fichier.
Le lien vers l'analyse **VirusTotal** de la version est aussi dans ses notes, quand elle a été faite.

## Pourquoi le bot demande « Administrateur » ?

Pour créer et ranger les rôles et les salons, régler leurs accès, et sanctionner les bots du salon piège. Seules les personnes qui ont le droit de gérer le serveur peuvent s'en servir avec LogiServ. Les actions sensibles sont réservées au propriétaire, et les changements faits avec l'appli apparaissent dans le **journal d'audit** de Discord.

Le créateur de LogiServ n'a pas de droit spécial dans l'appli sur ton serveur, sauf si le **propriétaire** lui donne l'accès lui-même. Cet accès se retire à tout moment, et ce qu'il modifie est noté.

## Aide et avis

Questions, bugs, idées ou avis : **[rejoins le Discord officiel](https://discord.gg/FcjNTTEDVP)**. Les avis y sont publiés par les membres, les bons comme les mauvais.

---

LogiServ n'est pas affilié à Discord, Twitch, YouTube, TikTok ou Kick. Les noms cités appartiennent à leurs propriétaires.
