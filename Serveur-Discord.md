# Serveur Discord : le hub du jeu

Configuration conseillée du serveur Discord de Splendor, et ce que fait le
bot. À faire par un administrateur du serveur.

## 1. Réglages du serveur

- **Paramètres du serveur > Activer la communauté** : écran de règles à
  accepter, écran d'accueil, questions d'arrivée (*Onboarding*).
- **Sécurité > Niveau de vérification : Moyen** (compte Discord de plus de
  5 minutes).
- **AutoMod** : activer « spam », « spam de mentions » et le filtre de mots.
- **Onboarding** : une question « Être prévenu des nouvelles parties ? »
  qui donne le rôle `@Parties`.

## 2. Rôles (du plus haut au plus bas)

| Rôle | Qui | Pourquoi |
|---|---|---|
| `Admin` | propriétaires | tout |
| `Modérateur` | modérateurs | commandes `/mod ...` du bot, gérer les messages, exclure temporairement |
| **rôle du bot Splendor** | le bot | doit être **au-dessus** de `Joueur` pour pouvoir le donner |
| `Joueur` | donné par `/link` (`/lier`) | membres qui ont relié leur compte Splendor |
| `Parties` | au choix (onboarding) | mentionné pour les nouvelles parties |

## 3. Salons

```
📌 BIENVENUE
   #bienvenue          règles, liens (site, téléchargement) — lecture seule
   #annonces           nouvelles versions (webhook GitHub) — lecture seule
🎲 JEU
   #classement         top 10 mis à jour par le bot — lecture seule
   #annonce-parties    nouvelles parties (webhook du serveur) — lecture seule
   #cherche-partie
   #discussion
   #regles-et-aide
🔊 VOCAL
   🔊 Crée ta partie    les salons « Partie de … » apparaissent ici
   🔊 Général
🛠 SUPPORT
   #bugs-et-idees      salon forum, étiquettes : bug, idée, résolu
🔒 STAFF (visible des modérateurs seulement)
   #moderation         journal du bot : signalements, sanctions
```

« Lecture seule » : dans les permissions du salon, retirer *Envoyer des
messages* à `@everyone` et la laisser au bot (pour `#classement`) ou au
webhook. Le bot reconnaît les salons sans tenir compte des accents ni des
emojis : `🏆・classement` convient.

**Annonces des versions** : sur GitHub, *Settings > Webhooks > Add webhook*,
adresse du webhook Discord de `#annonces` suivie de `/github`, type
`application/json`, événement *Releases* seulement.

## 4. Le bot

Inviter le bot (remplacer `ID` par l'identifiant de l'application) :

```
https://discord.com/oauth2/authorize?client_id=ID&scope=bot+applications.commands&permissions=286346256
```

Aucun *Privileged Gateway Intent* n'est nécessaire : laissez-les désactivés.

Les commandes sont en anglais ; Discord les affiche en français (entre parenthèses) aux membres dont l'application est en français.

### Commandes pour tous

| Commande | Effet |
|---|---|
| `/leaderboard` (`/classement`) | top 10 |
| `/profile` (`/profil`) `[member] [username]` | Elo, rang, parties, victoires |
| `/link` (`/lier`) | vérifie que votre Discord est relié à Splendor et donne le rôle `Joueur` |
| `/play` (`/jouer`) | liens de téléchargement et du site |
| `/rules` (`/regles`) | règles en bref |
| `/report` (`/signaler`) `username reason` | prévient les modérateurs (dans `#moderation`) |

### Commandes des modérateurs (`/mod`)

Réservées au rôle `Modérateur` et aux administrateurs ; chaque action est
écrite dans `#moderation`. Elles sont masquées aux autres membres (réglable
dans *Paramètres du serveur > Intégrations > Splendor*).

| Commande | Effet |
|---|---|
| `/mod history` (`historique`) | 15 dernières parties (adversaires, Elo) et alerte si les mêmes adversaires reviennent très souvent |
| `/mod ban username days reason` | suspend le compte de jeu (0 jour = définitif) : déconnexion, abandon de ses parties en cours, retrait du classement |
| `/mod unban username` | réactive le compte |
| `/mod cancel-game` (`annuler-partie`) `number` | rend l'Elo d'une partie truquée (numéro donné par l'historique) |
| `/mod delete-account` (`supprimer-compte`) `username` | suppression à la demande du joueur (RGPD) |

Le bannissement du **jeu** est distinct du bannissement **Discord** : pour un
tricheur, faire les deux.

### Repérer la triche

Le serveur arbitre chaque coup : impossible de jouer un coup illégal, de
voir les cartes cachées ou de modifier son score. Restent :

- **multi-comptes** (un second compte qui perd exprès) : `/mod historique`
  signale les adversaires qui reviennent 5 fois ou plus en 7 jours ;
  parties très courtes, même adversaire, Elo qui monte d'un seul côté ;
- **aide d'un programme** : impossible à prouver ; ne sanctionner que sur
  signalements concordants ;
- **entente à 3-4 joueurs** : signalements et historique ;
- **abandon** pour éviter une défaite : géré automatiquement (2 minutes par
  tour, 3 tours manqués = abandon et Elo perdu).
