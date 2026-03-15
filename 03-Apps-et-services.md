# Apps et services

Cette page recense les applications de `apps/` avec leur role principal.

En pratique, les services backend partagent une base technique commune (NestJS + TypeORM + PostgreSQL) avec des variations selon leur domaine.

## Frontend

### web

- Type: Next.js 16
- Role: interface utilisateur principale de la plateforme
- Responsabilites:
  - rendu des pages applicatives
  - consommation des APIs backend via `@repo/api`
  - reutilisation de composants de `@repo/ui`
- Scripts principaux:
  - `dev`: `next dev --turbopack --port 3001`
  - `build`: `next build`
  - `start`: `next start`
  - `lint`: `eslint .`
  - `check-types`: `tsc --noEmit`

## Backend (NestJS)

Les apps backend exposent globalement les scripts:

- `dev`, `build`, `start`, `start:debug`, `start:prod`
- `test`, `test:watch`, `test:e2e`
- `lint`

### api

- Service API generique / socle backend
- Responsabilites:
  - exposition de routes HTTP (selon modules charges)
  - acces base de donnees via TypeORM
  - point de depart pour partager des patterns Nest communs
- Dependances principales: `@nestjs/*`, `typeorm`, `pg`, `@repo/api`

### auth

- Service d'authentification
- Responsabilites:
  - gestion des mecanismes JWT
  - validation des identites et emission de tokens
  - communication eventuelle avec le bus de messages
- Dependances notables: `@nestjs/jwt`, `@repo/models`, `@repo/rabbitmq-config`

### communication

- Service de communication
- Responsabilites:
  - traitement des echanges asynchrones entre services
  - integration microservices NestJS via transport messaging
  - encapsulation de la config RabbitMQ partagee
- Dependances notables: `@nestjs/microservices`, `@repo/rabbitmq-config`, `@repo/nest-service`

### core

- Coeur metier
- Responsabilites:
  - orchestration des regles metier centrales
  - manipulation des entites et modeles partages
  - logique de securite complementaire (ex: hash avec `bcrypt`)
- Dependances notables: `@repo/entities`, `@repo/models`, `bcrypt`, `@repo/nest-service`

### files

- Service lie a la gestion de fichiers
- Responsabilites:
  - gestion du cycle de vie des ressources fichiers
  - exposition d'operations de consultation / mise a jour associees
- Base technique proche des autres services NestJS (TypeORM + PostgreSQL)

### gateway

- Point d'entree/orchestration
- Responsabilites:
  - facade d'entree pour agreger plusieurs services
  - coordination des appels inter-services
  - cache applicatif pour optimiser certaines lectures
- Dependances notables: `@repo/commun`, `@repo/redis-config`, `cache-manager`
