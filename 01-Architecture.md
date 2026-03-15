# Architecture du monorepo

Le projet utilise un monorepo `pnpm` + `turbo` avec deux zones principales:

- `apps/`: applications deployables
- `packages/`: bibliotheques et configurations partagees

## Structure haut niveau

```text
apps/
  web/
  api/
  auth/
  communication/
  core/
  files/
  gateway/

packages/
  api/
  commun/
  entities/
  eslint-config/
  jest-config/
  models/
  nest-service/
  rabbitmq-config/
  redis-config/
  typescript-config/
  ui/
```

## Apps

- `web`: frontend Next.js
- `api`: service NestJS
- `auth`: service d'authentification
- `communication`: service de communication
- `core`: logique metier centrale
- `files`: gestion de fichiers
- `gateway`: point d'entree/orchestration (inclut cache Redis)

## Convention d'organisation

- Chaque app NestJS suit la structure standard (`src/`, `test/`, `tsconfig*`, `jest.config.ts`).
- Les bibliotheques internes sont publiees en workspace sous le scope `@repo/*`.
- La construction globale passe par les scripts racine (`turbo run ...`).

## Flux de dependances (vue simplifiee)

- Les apps consomment des packages partages (`@repo/models`, `@repo/entities`, `@repo/rabbitmq-config`, etc.).
- Le frontend consomme `@repo/ui` et `@repo/api`.
- Les services backend reposent sur NestJS, TypeORM, et parfois RabbitMQ/Redis.

## Qualité de code

- Tests unitaires/integration: Jest
- Lint statique: ESLint
- Type checking: TypeScript
- Securite: TruffleHog, Semgrep, `pnpm audit`
- Performance frontend: Lighthouse
- Regression visuelle: BackstopJS