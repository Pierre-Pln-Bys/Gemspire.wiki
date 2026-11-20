# Développement

## Architecture

La **logique du jeu** ne fait aucune entrée/sortie. Les deux interfaces
l'utilisent sans la modifier.

| Fichier | Rôle |
|---|---|
| `src/types.hpp` | `Color`, `Resources`, `Card`, `Noble` |
| `src/data.cpp` | les 90 cartes et 10 nobles (ne pas modifier) |
| `src/rules.cpp` | fonctions pures : score, bonus, coût à payer, validité d'une prise |
| `src/game.cpp` | `class Game` : état complet de la partie et actions d'un tour |
| `src/display.cpp`, `src/main.cpp` | version console |
| `src/gui.hpp`, `src/gui_draw.cpp`, `src/gui_main.cpp` | version graphique (GTK 3 + Cairo) |
| `src/version.hpp` | numéro de version |
| `tests/test_rules.cpp` | tests de la logique |

Dans la version graphique, le plateau est placé dans un repère virtuel de
1280 × 800 mis à l'échelle de la fenêtre. Les fonctions `*_rect` servent à
la fois au dessin et à la détection des clics.

## Compiler et tester

```bash
make            # splendor + splendor-gui
make splendor   # console seule
make test       # tests de la logique
make clean
```

## Règles de code

- C++17, `-Wall -Wextra -Werror -pedantic` : aucun warning toléré.
- La console et la logique n'utilisent que la bibliothèque standard, et
  doivent compiler sous Windows (MinGW).
- Code simple et lisible, commentaires en français, identifiants en anglais.
- Pas de variables globales mutables : tout l'état est dans `Game`.

Les consignes complètes pour les contributeurs (et pour Claude Code) sont
dans `CLAUDE.md`.
