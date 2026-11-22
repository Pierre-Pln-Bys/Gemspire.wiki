# Installation

**Sans rien installer** : jouez dans le navigateur (ordinateur ou téléphone tenu à l'horizontale) sur https://splendor.epsilon-forge.fr/play/.

## Télécharger (recommandé)

Sur la page [Releases](https://github.com/Pierre-Pln-Bys/ProjectSplendor/releases/latest),
téléchargez directement le fichier de votre système (pas de zip, rien à
installer) :

| Fichier | Système | Contenu |
|---|---|---|
| `splendor-windows.exe` | Windows | **jeu graphique** ; double-cliquez pour jouer |
| `splendor-linux` | Linux x86_64 | **jeu graphique** |
| `splendor-console-windows.exe` | Windows | version console |
| `splendor-console-linux` | Linux x86_64 | version console |

Sous Linux, rendez le fichier exécutable une fois, puis lancez-le :

```bash
chmod +x splendor-linux
./splendor-linux
```

> Windows peut afficher « Windows a protégé votre ordinateur » pour un
> programme non signé : cliquez sur « Informations complémentaires » puis
> « Exécuter quand même ».

La sauvegarde (`partie.splendor`) est écrite dans le dossier d'où le jeu est
lancé.

## Compiler depuis les sources

raylib est incluse dans le dépôt (`third_party/raylib`) et compilée au premier
`make`. Sous Linux (Debian/Ubuntu) :

```bash
git clone https://github.com/Pierre-Pln-Bys/ProjectSplendor.git
cd ProjectSplendor
sudo apt install build-essential libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev libgl1-mesa-dev
make          # ./splendor-gui et ./splendor
make test     # tests de la logique
```

Sous Windows : installer [MSYS2](https://www.msys2.org/), puis dans le
terminal UCRT64 :

```bash
pacman -S make mingw-w64-ucrt-x86_64-gcc
make
```

`make splendor` construit seulement la version console (aucune dépendance).
