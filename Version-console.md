# Version console

```bash
./splendor                  # le mode est demandé au lancement
./splendor --rapide         # partie rapide
./splendor --classique 42   # partie classique, graine 42 (rejouer la même donne)
./splendor --version
```

Le plateau tient dans un terminal de 80 colonnes. `NO_COLOR=1` désactive les
couleurs.

## Commandes

Couleurs : `1`=Blanc `2`=Bleu `3`=Vert `4`=Rouge `5`=Noir (`6`=Or, seulement
pour défausser).

| Commande | Effet |
|---|---|
| `j 1 3 5` | prendre 3 jetons de couleurs différentes |
| `j 2 2` | prendre 2 jetons de la même couleur |
| `a 2 4` | acheter la carte 4 du niveau 2 |
| `a r 1` | acheter sa carte réservée R1 (classique) |
| `r 2 4` | réserver la carte 4 du niveau 2 (classique) |
| `r 3 p` | réserver le dessus de la pioche du niveau 3 (classique) |
| `?` | aide |
| `q` | quitter |

Les cartes achetables sont marquées d'une `*`.
