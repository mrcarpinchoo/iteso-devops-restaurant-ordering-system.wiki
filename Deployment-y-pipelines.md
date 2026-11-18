# Deployment y pipelines

[← Home](Home)

## Flujo

```mermaid
flowchart LR
  F[feature/&lt;issue&gt;-slug] -->|PR| CI{CI en el PR<br/>Test y Build}
  CI -->|1 aprobación + merge| M[main]
  M --> DEV[Deploy a Development<br/>automático]
  DEV --> APR{Aprobación del<br/>environment Production}
  APR -->|Approve| PROD[Deploy a Production]
```

1. Cada cambio sale de `feature/<issue>-<slug>` y entra a `main` por PR.
2. Los checks del PR corren el CI. Ningún PR se mergea sin `Test` y `Build` en verde ni sin 1 aprobación de otro integrante.
3. Al mergear, el pipeline despliega a **Development** sin intervención.
4. Un revisor aprueba el environment **Production** en GitHub (`Review deployments` → `Approve`). Solo entonces se despliega a Prod.

## Pipeline de la API

Archivo: `.github/workflows/pipeline.yml` en [quickdish-api](https://github.com/mrcarpinchoo/quickdish-api).

| Job | Cuándo corre | Qué hace |
|---|---|---|
| **Test** | PR y push a `main` | Construye la imagen Docker y dentro de ella: `cf-typegen:check`, typecheck, lint, `format:check` y `test:ci` (pruebas con cobertura). Sube `test-report` (JUnit) y `coverage-report`. |
| **Build** | PR y push a `main` | Construye la imagen y empaqueta el Worker en `dist/`. Sube `worker-bundle`. |
| **Deploy to Development** | Solo push a `main` | Aplica migraciones de D1 en `dev`, carga `seed/seed.sql` (menú de ejemplo y usuarios de prueba), despliega `quickdish-api-dev` y comprueba `/health`. |
| **Deploy to Production** | Después de Dev y de la aprobación | Igual que Dev, pero **sin** datos de ejemplo, en `quickdish-api-prod`. |

Los pasos repetidos están en acciones compuestas dentro de `.github/actions/`: `build-image` (construcción de la imagen con caché de GitHub Actions) y `deploy-worker` (migraciones, seed opcional, deploy y smoke test).

El smoke test espera hasta 60 segundos a que `GET /health` responda `status: ok`, `db: ok`, el ambiente correcto y el SHA del commit en `version`. Si no coincide, el job falla.

## Pipeline del frontend

Archivo: `.github/workflows/pipeline.yml` en [quickdish-frontend](https://github.com/mrcarpinchoo/quickdish-frontend).

| Job | Qué hace |
|---|---|
| **Test** | Typecheck, lint, `format:check` y `test:ci` con cobertura. Sube `test-report` y `coverage-report`. |
| **Build** | `pnpm build` y sube `frontend-build`. |
| **Deploy to Development** | Solo push a `main`. Compila con las variables de Dev y publica en `quickdish-frontend-dev`. Comprueba que el sitio sirva el build nuevo. |
| **Deploy to Production** | Después de Dev y de la aprobación del environment `Production`. Compila con las variables de Prod y publica en `quickdish-frontend-prod`. |

El frontend no tiene Dockerfile: el runner de GitHub usa la versión de pnpm de `packageManager` y la de Node de `.nvmrc`. Vite fija las variables `VITE_*` al compilar, así que cada ambiente tiene su propio build. Las acciones compuestas están en `.github/actions/` (`setup` y `deploy-site`).

## Secretos y variables

Nombres solamente; los valores no se publican.

| Nombre | Dónde está | Para qué |
|---|---|---|
| `CLOUDFLARE_API_TOKEN` | Secret de cada environment | Migraciones y deploy de Wrangler |
| `CLOUDFLARE_ACCOUNT_ID` | Secret de cada environment | Cuenta de Cloudflare |
| `JWT_SECRET` | Secret de cada environment | Firma de los tokens; se sube con cada versión del Worker |

## URLs

| Servicio | Dev | Prod |
|---|---|---|
| API | `https://quickdish-api-dev.guillermo-romero.workers.dev` | `https://quickdish-api-prod.guillermo-romero.workers.dev` |
| Frontend | `https://quickdish-frontend-dev.pages.dev` | `https://quickdish-frontend-prod.pages.dev` |

> Verificado: ambas URLs del frontend responden `200`, y la API responde en `/health` con `status: ok`, `db: ok` y el `env` correcto en Dev y en Prod.

## Protección de `main`

- Un PR necesita 1 aprobación de otro integrante.
- Los checks obligatorios son `Test` y `Build`.
- No se permite push directo.
- El environment `Production` requiere aprobación antes de cada deploy.
