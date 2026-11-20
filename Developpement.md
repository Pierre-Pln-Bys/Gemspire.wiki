# Développement

## Architecture

La **logique du jeu** ne fait aucune entrée/sortie. Les deux interfaces
l'utilisent sans la modifier.

| Fichier | Rôle |
|---|---|
| `src/types.hpp` | `Gem`, `Resources`, `Card`, `Noble` |
| `src/data.cpp` | les 90 cartes et 10 nobles (ne pas modifier) |
| `src/rules.cpp` | fonctions pures : score, bonus, coût à payer, validité d'une prise |
| `src/game.cpp` | `class Game` : état complet, actions et **enchaînement du tour** (`TurnStep`), historique (`Event`) |
| `src/ai.cpp` | adversaires ordinateur (facile, moyen) |
| `src/save.cpp` | sauvegarde texte `.splendor` |
| `src/display.cpp`, `src/main.cpp` | version console |
| `src/gui.hpp`, `src/gui_draw.cpp`, `src/gui_main.cpp` | version graphique (raylib) |
| `src/gui_font.c`, `src/font_*.h` | police DejaVu Sans intégrée (générée par `tools/make_font.c`) |
| `third_party/` | raylib 5.5 et polices (ne pas modifier) |
| `src/version.hpp` | numéro de version |
| `tests/test_rules.cpp` | tests de la logique |

`Game` enchaîne lui-même les étapes d'un tour : Action → Discard (plus de 10
jetons) → ChooseNoble (plusieurs nobles) → joueur suivant, en faisant passer
ceux qui ne peuvent rien faire. Les interfaces regardent `step()`, appellent
l'action correspondante et affichent les événements (`describe_event`).

Dans la version graphique, tout est placé dans un repère virtuel de
1280 × 800 mis à l'échelle de la fenêtre. Les fonctions `*_rect` servent à
la fois au dessin et à la détection des clics.

## Compiler et tester

```bash
make            # splendor-gui + splendor (compile raylib la première fois)
make splendor   # console seule
make test       # tests : règles, déroulement du tour, 300 parties simulées,
                # tournoi de 1 000 parties IA, sauvegarde
make font       # régénère les polices intégrées
make clean      # make clean-all supprime aussi la raylib compilée
```

## Règles de code

- C++17, `-Wall -Wextra -Werror -pedantic` : aucun warning toléré.
- La CI compile et teste chaque push sous Linux et Windows.
- La console et la logique n'utilisent que la bibliothèque standard, et
  doivent compiler sous Windows (MinGW).
- Code simple et lisible, commentaires en français, identifiants en anglais.
- Pas de variables globales mutables : tout l'état est dans `Game`.

Les consignes complètes pour les contributeurs (et pour Claude Code) sont
dans `CLAUDE.md`.
