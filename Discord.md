# Discord

## Rich Presence

Quand Discord est ouvert sur l'ordinateur, votre profil affiche ce que vous
faites dans Splendor : menus, partie (mode, tour, points), salon en ligne
(places occupées). Rien à installer : le jeu parle à l'application Discord
localement.

Dans un salon qui n'est pas complet, vos amis voient **Rejoindre** sur votre
profil : un clic ouvre Splendor et les fait entrer dans le salon (ils doivent
être connectés au jeu avec un compte).

## Inviter

Dans le salon, **Copier une invitation** met dans le presse-papiers :
le code, comment rejoindre, et le lien de téléchargement. Collez-le dans
Discord.

## Salon vocal « Crée ta partie »

Sur un serveur Discord où le bot Splendor est installé :

1. Rejoignez le salon vocal **Crée ta partie** : le bot crée un salon
   « Partie de <votre nom> » et vous y déplace.
2. Si Splendor est ouvert et connecté **avec Discord**, une fenêtre s'ouvre
   dans le jeu : choisissez le mode et le nombre de joueurs.
3. Le salon vocal est limité à ce nombre de places et le code de la partie y
   est annoncé. Vos amis rejoignent le vocal puis tapent le code.
4. Quand tout le monde est parti depuis 30 secondes, le salon vocal est
   supprimé.

Commandes du bot, salon `#classement` et modération : voir
[[Serveur Discord|Serveur-Discord]].

Si le jeu n'est pas ouvert, le bot attend 2 minutes.

## Annonces

Si le serveur est configuré avec un webhook, chaque nouveau salon est annoncé
dans un salon Discord (« Pierre ouvre une partie classique (1/3) — code
K7Q2M »).

## Installer le bot

Voir [deploy/README.md](https://github.com/Pierre-Pln-Bys/ProjectSplendor/blob/main/deploy/README.md).
