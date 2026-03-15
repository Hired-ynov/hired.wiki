# Pipeline CI/CD

Reference: `.github/workflows/main.yml`

## Evenements declencheurs

- `push` sur `dev`, `staging`, `main`, `feat/HIR-25-CICD`
- `pull_request` vers `dev`, `staging`, `main`
- `schedule` quotidien a 02:00
- `workflow_dispatch` manuel

## Jobs principaux

### Build

- Installe les dependances (`pnpm install --frozen-lockfile`)
- Lance `pnpm run build`
- Publie les artefacts build (web)

### Lint

- Lance `pnpm run lint` de manière globale sur tout le projet

### Test

- Depend de `lint`
- Lance `pnpm run test`
- Publie les rapports coverage `apps/*/coverage/lcov.info`

### Security

- `secret_detection`: TruffleHog
- `semgrep_sast`: Semgrep (security + secrets + owasp + js/ts/react/nextjs)
- `dependency_scanning`: `pnpm audit --audit-level=moderate`

Ces jobs tournent sur schedule ou sur branche/PR ciblee `main` (et branche feature CI/CD).

### Analyse qualite frontend

- `lighthouse`: generation d'un rapport perf
- `backstopjs_reference`: image de reference depuis commit precedent
- `backstopjs_test`: comparaison visuelle sur version courante

### Publication GitHub Pages

- Job `pages` (branche `main`, hors schedule)
- Agrege:
  - Lighthouse
  - rapport visuel Backstop
  - couverture (HTML via `lcov/genhtml`)
- Deploie le dossier final via `actions/deploy-pages`

## Artefacts produits

- `build-artifacts`
- `coverage-reports`
- `lighthouse-report`
- `backstop-reference`
- `backstop-test-results`
