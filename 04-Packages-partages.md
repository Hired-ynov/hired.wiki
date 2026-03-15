# Packages partages

Les packages internes vivent dans `packages/` sous le scope `@repo/*`.

## Packages metier et techniques

### @repo/api

- Contrats/ressources partages cote API
- Build TypeScript avec sortie `dist`

### @repo/models

- Modeles, DTOs, validations (`class-validator`, `class-transformer`)

### @repo/entities

- Entites et structures orientees persistence/ORM

### @repo/commun

- Composants communs backend
- Depend de `@repo/models`

### @repo/nest-service

- Utilitaires communs NestJS
- Cible TypeORM + microservices

### @repo/rabbitmq-config

- Configuration RabbitMQ partagee

### @repo/redis-config

- Configuration Redis partagee
- Utilise `keyv` + `@keyv/redis`

### @repo/ui

- Bibliotheque UI React partagee
- Consommee par `apps/web`

## Packages de configuration

### @repo/eslint-config

- Configs ESLint centralisees (`base`, `library`, `nest-js`, `next-js`, etc.)

### @repo/jest-config

- Configs Jest partagees (`base`, `nest`, `next`)

### @repo/typescript-config

- Bases `tsconfig` mutualisees

## Workflow de build package

Exemple sur un package:

```bash
pnpm --filter @repo/models run build
```
