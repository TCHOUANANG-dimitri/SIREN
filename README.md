# SIREN — application mobile et serveur

Protection des enfants contre les enlèvements : un boîtier porté par l'enfant envoie
position, vitesse, accélération et batterie ; le serveur calcule un score de risque ;
l'application est le poste de commande du parent (carte, alertes, urgence, partage).

| Dossier | Contenu |
|---|---|
| `src/` | Application Expo (React Native, TypeScript, Expo Router) |
| `server/` | API FastAPI, worker et beat Celery (voir `server/README.md`) |
| `data/` | Base reconstituée : `schema.sql` (PostgreSQL/PostGIS) et [`SCHEMA.md`](data/SCHEMA.md) ; sauvegardes hors Git |
| `scripts/db/` | Régénération reproductible du schéma (`rebuild-schema.sh`) |
| `docs/` | Contrats d'interface, contradictions entre CDC, traçabilité, risques, rapports |
| `RAPPORT_SERVICES_ET_COUTS_SIREN.docx` | Services gratuits/payants, fonctionnalités manquantes, coûts (2 pages) |

## Démarrer

```bash
cp .env.example .env      # mode mock par défaut : aucun serveur ni clé nécessaire
npm ci
npx expo run:android      # development build (MapLibre et NetInfo sont natifs)
```

Mode live (serveur réel) : voir [`docs/INTEGRATION-SERVEUR.md`](docs/INTEGRATION-SERVEUR.md).

Pour se connecter au serveur de production déployé sur VPS Contabo, créez un fichier `.env` à la racine de l'app :

```bash
EXPO_PUBLIC_API_MODE=live
EXPO_PUBLIC_API_BASE_URL=https://siren-app.duckdns.org
EXPO_PUBLIC_WS_URL=wss://siren-app.duckdns.org/ws
```

## Conteneurs (Docker Compose)

```bash
cp server/.env.docker.example server/.env   # remplacer chaque « a-remplacer » (aucun secret dans Git)
docker compose up -d --build                # API, worker, beat, PostgreSQL/PostGIS, Redis, Caddy
curl http://localhost:8000/health
docker compose --profile mobile run --rm mobile-checks   # lint, types, i18n, tests de l'application
docker compose --profile mobile up mobile-dev            # Metro pour Expo Go (port 8081)
```

La base est initialisée depuis `data/schema.sql` au premier démarrage, puis le
service `migration` applique les migrations manquantes (`server/migrations/apply.py`).

## Déploiement de production — VPS Contabo

L'application serveur est déployée sur VPS Contabo (Ubuntu 24.04) avec Docker Compose, Caddy (HTTPS Let's Encrypt), PostgreSQL/PostGIS, Redis et Celery.

| Élément | Valeur |
|---|---|
| Adresse IP VPS | `77.216.226.166` |
| Domaine public | `https://siren-app.duckdns.org` |
| Contrôle de santé | `https://siren-app.duckdns.org/health` |
| Utilisateur d'exploitation | `siren` (SSH par clé uniquement, membre du groupe docker) |

### Structure du déploiement

- `deploy/contabo/install.sh` — préparation du serveur (une fois, en root) : utilisateur `siren`, durcissement SSH, UFW (22/80/443), fail2ban, Docker Engine, sauvegardes programmées.
- `deploy/contabo/.env.prod` — variables de production (chmod 600, jamais commité).
- `deploy/contabo/docker-compose.prod.yml` — surcouche de production (images épinglées par digest, aucun port publié sauf le proxy, réseaux internes, conteneurs sécurisés).
- `deploy/contabo/Caddyfile.prod` — reverse proxy HTTPS avec en-têtes de sécurité (HSTS, CSP, X-Frame-Options DENY, retrait des tokens WebSocket des logs).
- `deploy/contabo/deploy.sh` — déploiement d'une version avec sauvegarde pré-déploy, migrations, rôle applicatif `siren_app`, contrôle de santé et retour automatique en cas d'échec.
- `deploy/contabo/rollback.sh` — retour à la version précédente.
- `deploy/contabo/backup.sh` / `restore.sh` / `verify-restore.sh` — sauvegardes et restauration chiffrées (`age`).

### Déployer une nouvelle version

```bash
# Sur le VPS, en tant qu'utilisateur siren
cd ~/siren
PULL=0 deploy/contabo/deploy.sh v1.0.0
```

Le script :
1. Fait une sauvegarde `pre-deploy` de la base
2. Télécharge les images de la version
3. Applique les migrations (rôle propriétaire du schéma)
4. Crée/met à jour le rôle applicatif `siren_app` (DML uniquement, pas de DDL)
5. Démarre les services (Caddy, API, worker, beat)
6. Vérifie `https://siren-app.duckdns.org/health` (code 200 + version attendue)
7. Inscrit la version dans `.env.prod` uniquement si tout est vert
8. En cas d'échec : retour automatique à la version précédente

### Qualité

```bash
npm run lint && npm run typecheck && npm run i18n:check && npm test   # application
cd server && python -m pytest                                          # serveur (sans base ni Redis)
# serveur sur vraie base PostGIS : voir l'en-tête de server/tests/test_database.py
```

## Documentation

- [Rapport de mise à niveau](docs/RAPPORT-FINAL.md)
- [Contrat app ↔ serveur v1](docs/contrats/api-app-serveur-v1.md)
- [Contrat dispositif ↔ serveur (proposition)](docs/contrats/dispositif-serveur-v1.md)
- [Contrats IA et entrées manquantes](docs/contrats/ia-v1.md)
- [Contradictions entre CDC](docs/CDC-CONTRADICTIONS.md)
- [Traçabilité CDC → code → tests](docs/TRACABILITE.md)
- [Risques](docs/RISQUES.md)
