# Guion de la presentación

[← Home](Home) · Demo el dom 15 de noviembre, ensayo el lun 16.

| # | Paso | Quién | Depende de |
|---|---|---|---|
| 1 | Qué es QuickDish y su stack (wiki Home) | Karen | Nada |
| 2 | Board (PBIs → stories → tareas) y estrategia de ramas | Karen | Nada |
| 3 | Cambio visible en `feature/<issue>-<slug>` y PR (texto del badge o del menú) | Karen | Nada |
| 4 | Revisar y aprobar el PR; merge a `main` | Ale | Paso 3 |
| 5 | Pipeline de Dev: pruebas unitarias y cobertura en el run | Alex | api#8 y #9, frontend#5 mergeados |
| 6 | Ver el cambio en la URL de Dev del frontend | Karen | Deploy del frontend a Dev |
| 7 | Aprobar el deploy a Prod en `Review deployments` | Ale | Environment Production con reviewers |
| 8 | Ver el cambio en la URL pública de Prod | Ale | Paso 7 y deploy del frontend a Prod |
| 9 | APM: un error, una traza y un mensaje en Sentry | Alex | Sentry en la API (#2, pendiente) |
| 10 | Métricas de CPU, memoria y requests en Cloudflare | Alex | Tráfico generado y #2 |
| 11 | Repo de Terraform (`quickdish-infra`) y el resultado de `apply` | Alex | Nada |

## Antes de presentar

- [ ] Sesiones abiertas en GitHub (run del pipeline), Cloudflare, Sentry y HCP Terraform.
- [ ] Tráfico generado unos 30 minutos antes (paso 10).
- [ ] La rama del cambio lista para el paso 3, sin push previo.
- [ ] Los tres conectados para aprobar en el paso 7.

## Ensayo (lun 16)

- [ ] Ensayar el guion completo dos veces con cronómetro.
- [ ] Anotar qué paso se sale del tiempo y recortarlo.

## Pendientes que bloquean el guion

- Primer deploy del frontend a Dev y Prod (pasos 6 y 8): el pipeline ya tiene los jobs de deploy; falta confirmar que las URLs responden.
- Sentry y métricas (pasos 9 y 10): historia #2, pendiente.
