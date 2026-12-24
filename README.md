# Lab 10 Git : Docker Compose — Déploiement d'une application multi-conteneurs

Dépôt : `https://github.com/lahsainiyassine/lab10-git`

Architecture multi-conteneurs (`web` Node.js/Express, `api` Python Flask `/`, `/data`, `/hello`, et `db` PostgreSQL 15 avec volume `pgdata` sur réseau bridge `appnet`) orchestrée via `docker-compose.yml`.

## Commandes principales

```bash
docker compose config --services
docker compose up --build -d
docker compose up -d --scale web=3
```

## Captures d'écran d'exécution

<img width="983" height="399" alt="03-api-flask-postgresql" src="https://github.com/user-attachments/assets/8b244e74-e9fb-4f85-9c37-1a6f94f2ef8e" />
<img width="983" height="399" alt="02-docker-compose-validation" src="https://github.com/user-attachments/assets/a3aec2f0-c66d-4546-8104-3ae7b05b0b76" />
<img width="1280" height="800" alt="01-service-web-live-8080" src="https://github.com/user-attachments/assets/44d46295-cc91-4d32-8820-1468a268fa90" />
