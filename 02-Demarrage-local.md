# Demarrage local

## Prerequis

- Node.js >= 18
- pnpm 8+
- Docker (si vous utilisez les services via compose)

## Installation

```bash
pnpm install
```

## Commandes racine

- Dev global: `pnpm run dev`
- Build global: `pnpm run build`
- Tests globaux: `pnpm run test`
- Tests e2e: `pnpm run test:e2e`
- Lint global: `pnpm run lint`
- Check types: `pnpm run check-types`
- Format: `pnpm run format`

## Lancer une app specifique

Exemples utiles:

```bash
pnpm --filter web run dev
pnpm --filter api run dev
pnpm --filter gateway run dev
```

## Services externes

Le depot contient `docker-compose.libs.yml` pour les dependances d'infra (ex: RabbitMQ/Redis/PostgreSQL selon votre configuration locale).

Exemple:

```bash
docker compose -f docker-compose.libs.yml up -d
```

## Notes pratiques

- `web` demarre en dev sur le port `3001` (script `next dev --turbopack --port 3001`).
- En cas de conflits de ports, verifier les services deja lances localement.
