# 🔒 Confidentialité

*Mise à jour : 3 décembre 2026. Cette page concerne l'application LogiServ et le bot Discord LogiServ.*

## En bref

- Pas de publicité et pas de vente de données.
- Ton mot de passe Discord n'est jamais demandé.
- Les textes des messages de ton serveur ne sont pas enregistrés.
- Si le bot quitte ton serveur, les données liées à ce serveur sont effacées de la base de LogiServ.

## Quand tu te connectes

Discord te demande ton accord pour deux choses : **ton identité** (identifiant, pseudo, informations publiques du profil) et **la liste de tes serveurs**. LogiServ ne demande ni ton email, ni tes messages privés, ni tes amis.

| Donnée | Pourquoi | Durée |
|---|---|---|
| Identifiant et pseudo Discord | Savoir qui est connecté | Connexion de 30 jours maximum, puis effacement |
| Autorisation de connexion Discord | Vérifier les serveurs que tu peux gérer | Pareil, ou dès que tu te déconnectes |

## Ce que le bot voit

- **La liste des rôles, salons et membres** du serveur, dont les arrivées et les départs.
- **Le signal qu'un message est posté** (qui, dans quel salon), pour le salon piège. Le bot n'a pas demandé à Discord l'accès au texte des messages. Discord le transmet quand même dans quelques cas, par exemple si un message mentionne le bot. LogiServ ne s'en sert pas et ne l'enregistre pas.
- **Les clics sur ses boutons** et ce que tu écris dans ses formulaires.

L'AutoMod est celui de Discord : les messages y sont analysés par Discord.

## Ce qui est enregistré pour un serveur

| Fonction | Données |
|---|---|
| Réglages | Identifiants du serveur, des salons, des rôles, et les textes que tu as choisis |
| Alertes | Chaînes suivies. Pour Twitch, aussi l'identifiant Discord du membre |
| Tickets ouverts | Identifiant de la personne, salon et date. Effacé à la fermeture |
| Avis | Identifiant, note et date. Le texte est publié sur Discord, pas gardé dans la base |
| Codes et clés VIP / Partenaire | Empreinte du code, qui l'a créé, qui l'a utilisé et quand, date de fin. Si la personne quitte le Discord officiel, la clé est marquée perdue. Effacé quand le fondateur supprime la ligne |
| Statistiques | Des nombres par jour, sans liste de personnes |
| Bot streaming (Twitch) | Ta chaîne Twitch (identifiant et pseudo), l'autorisation donnée à LogiServ pour nommer le bot modérateur et voir qui est abonné à ta chaîne, tes réglages, et les 200 dernières sanctions (pseudo, règle, sanction, date). Le texte des messages du chat n'est pas enregistré. Tout est effacé quand tu déconnectes ta chaîne |
| Rôle des abonnés Twitch | Quand un membre clique sur « Lier mon compte Twitch » : son identifiant Discord, son identifiant et son pseudo Twitch, et la date. LogiServ ne reçoit aucun autre droit sur son compte Twitch. Effacé si le bot quitte le serveur |
| Présence sur le Discord officiel | La date où LogiServ a vu que tu n'y étais pas, pour compter les jours de délai |
| Accès donné au créateur | Date et actions effectuées, visibles par le propriétaire |

Des journaux techniques peuvent contenir des identifiants Discord, par exemple quand le salon piège sanctionne quelqu'un.

Ce que le bot publie (bienvenue, avis, tickets, logs…) reste sur Discord, selon les réglages de ton serveur.

## Sur ton PC

- Ta connexion, protégée par ton compte Windows.
- Tes réglages, et un petit fichier de diagnostic avec les noms des rôles.
- Tes sauvegardes, dans `Documents\LogiServ`. Elles ne sont pas envoyées à LogiServ et restent après une désinstallation.

À la désinstallation, tu choisis si les réglages et la connexion sont aussi effacés.

## Avec qui c'est partagé

- **Discord**, pour faire fonctionner le bot.
- **Twitch, Kick et YouTube**, pour consulter les chaînes suivies, et Twitch pour le bot streaming.
- **L'hébergeur** du service, qui stocke les données pour le compte de LogiServ.
- **GitHub**, si tu télécharges l'application ici.

## Effacer tes données

- **Te déconnecter** dans l'appli efface ta connexion.
- **Expulser le bot** efface les données de ce serveur dans la base.
- **Statistiques et avis** : le propriétaire peut les remettre à zéro dans l'appli.
- **Autre demande** (voir, corriger ou effacer tes données) : ouvre un **ticket privé** sur le [Discord officiel](https://discord.gg/FcjNTTEDVP). En Europe, tu peux aussi contacter l'autorité de protection des données de ton pays, comme la CNIL en France.

Retire aussi l'autorisation de LogiServ dans *Discord → Paramètres → Applications autorisées* si tu ne l'utilises plus.

## Responsable et changements

LogiServ est créé et géré par FALKO, joignable par ticket sur le Discord officiel. Si une nouvelle fonction utilise d'autres données, cette page sera mise à jour.
