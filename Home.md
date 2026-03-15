# Hired - Wiki Technique

Bienvenue sur le wiki technique du projet Hired.

Ce wiki couvre:

- l'architecture du monorepo
- le demarrage local
- les services applicatifs
- les packages partages
- la CI/CD, les tests et la qualite

## Sommaire

- [Architecture du monorepo](01-Architecture)
- [Demarrage local](02-Demarrage-local)
- [Apps et services](03-Apps-et-services)
- [Packages partages](04-Packages-partages)
- [Pipeline CI/CD](05-Pipeline-CI-CD)
- [Tests et qualite](06-Tests-et-qualite)

## Stack principale

- Monorepo: Turborepo + pnpm workspaces
- Frontend: Next.js 16 (app `web`)
- Backend: NestJS 11 (apps `api`, `auth`, `communication`, `core`, `files`, `gateway`)
- Base de donnees: PostgreSQL (TypeORM)
- Messaging/cache: RabbitMQ, Redis

## Raccourcis utiles

- Installer les dependances: `pnpm install`
- Lancer tous les services en dev: `pnpm run dev`
- Lancer lint global: `pnpm run lint`
- Lancer les tests globaux: `pnpm run test`
