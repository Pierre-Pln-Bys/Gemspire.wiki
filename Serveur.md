# Serveur

Le serveur (`splendor-server`) gère comptes, salons, parties et Elo. Toute
la documentation technique (compilation, variables, API, création des
applications Discord et Google) est dans
[server/README.md](https://github.com/Pierre-Pln-Bys/ProjectSplendor/blob/main/server/README.md).

## En bref

- C++17, cpp-httplib, SQLite, OpenSSL ; réutilise la logique du jeu.
- Connexion OAuth Discord / Google ; le secret ne quitte jamais le serveur ;
  les jetons de session sont stockés en empreinte SHA-256.
- Chaque joueur ne reçoit que ce qu'il a le droit de voir (pioches et
  cartes réservées des autres cachées).
- Attente longue (« long polling ») : les coups des autres arrivent sans
  interroger le serveur en boucle.
- Test complet : `make test-server`.

## Hébergement

Sur le Raspberry Pi du projet, en services systemd (serveur + bot), derrière
une adresse HTTPS (Cloudflare Tunnel ou Caddy). Procédure :
[deploy/README.md](https://github.com/Pierre-Pln-Bys/ProjectSplendor/blob/main/deploy/README.md).
