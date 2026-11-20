# Publier une version

Le projet suit le **versionnage sémantique** (`MAJEUR.MINEUR.CORRECTIF`).

## Étapes

1. Mettre à jour `src/version.hpp` et `CHANGELOG.md`, commiter sur `main`.
2. Créer un tag annoté et le pousser :

```bash
git tag -a v3.0.0 -m "Version 3.0.0"
git push origin main v3.0.0
```

## Releases automatiques

Le workflow `.github/workflows/release.yml` se déclenche sur les tags
**majeurs** (`vX.0.0`). Il lance les tests, compile sous Linux et Windows, et
attache à la release GitHub :

- `splendor-windows.exe` et `splendor-linux` (jeu graphique autonome)
- `splendor-console-windows.exe` et `splendor-console-linux`

Pour publier les exécutables d'une version mineure ou d'un tag existant,
lancez le workflow à la main :

```bash
gh workflow run release.yml -f tag=v2.1.0
```

(ou onglet **Actions** > **Release majeure** > **Run workflow**).
