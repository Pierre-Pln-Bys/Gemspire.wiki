# Installation

## Télécharger (recommandé)

Sur la page [Releases](https://github.com/Pierre-Pln-Bys/ProjectSplendor/releases/latest),
téléchargez directement le fichier qui correspond à votre système (pas de
zip) :

| Fichier | Système | Remarque |
|---|---|---|
| `splendor-windows.exe` | Windows | version console ; double-cliquez pour jouer |
| `splendor-linux` | Linux x86_64 | version console, aucune dépendance |
| `splendor-gui-linux` | Linux x86_64 | version graphique ; nécessite GTK 3 (présent sur la plupart des bureaux) |

Sous Linux, rendez le fichier exécutable une fois, puis lancez-le :

```bash
chmod +x splendor-gui-linux
./splendor-gui-linux
```

Si la version graphique ne démarre pas, installez GTK 3 :

```bash
sudo apt install libgtk-3-0
```

> Windows : il n'existe pas encore de version graphique en `.exe` unique
> (GTK demande trop de DLL). Elle est prévue en **v3.0** avec raylib, voir
> la [[Roadmap]].

## Compiler depuis les sources

Prérequis : `g++` (C++17), `make`, et pour la version graphique
`libgtk-3-dev`.

```bash
git clone https://github.com/Pierre-Pln-Bys/ProjectSplendor.git
cd ProjectSplendor
sudo apt install build-essential libgtk-3-dev
make          # construit ./splendor et ./splendor-gui
make test     # lance les tests
```

`make splendor` construit seulement la version console (aucune
dépendance).
