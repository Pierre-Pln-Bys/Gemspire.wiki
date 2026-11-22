# Jouer en ligne

Depuis l'accueil du jeu graphique : **Jouer en ligne**.

## Se connecter

- **Discord** ou **Google** : le navigateur s'ouvre sur la page du
  fournisseur. Une fois accepté, revenez dans le jeu : la connexion se termine
  toute seule.
- Aucun mot de passe n'est demandé ni stocké par Splendor. Le jeu garde
  seulement un jeton de session (`session.txt`).
- Au premier login, choisissez un **pseudo** (3 à 16 caractères, unique),
  visible dans le classement.

## Jouer

| Étape | Comment |
|---|---|
| Créer une partie | choisir le mode et le nombre de joueurs, **Créer le salon** |
| Inviter | donner le **code** à 5 caractères (bouton **Copier le code**) |
| Rejoindre | taper le code puis **Rejoindre** |
| Lancer | l'hôte clique **Lancer la partie** (2 joueurs minimum) |

Pendant la partie, c'est le serveur qui vérifie chaque coup. Vous ne voyez
que vos propres cartes réservées. Si la connexion coupe, le jeu se
reconnecte tout seul ; « Menu en ligne » puis **Revenir à la partie en
cours** pour reprendre.

## Elo et classement

Chaque compte commence à **1000**. À la fin d'une partie, chaque joueur
« gagne » contre ceux qu'il devance et « perd » contre ceux qui le devancent
(égalité : match nul) ; la variation est divisée par le nombre d'adversaires.
Chaque tour dure au plus **2 minutes** (temps affiché en haut à gauche). Passé ce délai le tour passe ; après **3 tours manqués d'affilée**, ou avec le bouton **Abandonner** (deux clics), le joueur est classé dernier et perd de l'Elo, et la partie continue entre les autres.

Le **classement** (bouton du menu en ligne) montre les 50 meilleurs ; il est aussi sur https://splendor.epsilon-forge.fr/classement.

## Adresse du serveur

Par défaut, le jeu se connecte au serveur officiel
`https://splendor.epsilon-forge.fr` (Raspberry Pi du projet). Pour un autre serveur : variable `SPLENDOR_SERVER` ou fichier
`serveur.txt` contenant l'adresse, à côté du jeu.
