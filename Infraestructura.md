# Infraestructura

[← Home](Home)

QuickDish tiene dos ambientes, **Dev** y **Prod**, con la misma forma: un Worker de API, una base D1 y un proyecto de Pages para el frontend. La infraestructura se define en Terraform en el repositorio [quickdish-infra](https://github.com/mrcarpinchoo/quickdish-infra).

## Diagrama

```mermaid
flowchart LR
  U[Usuario] -->|HTTPS| P[Cloudflare Pages<br/>quickdish-frontend-ENV]
  P -->|REST /api, JSON| W[Worker<br/>quickdish-api-ENV]
  W -->|Prisma + adaptador D1| D[(D1<br/>quickdish-ENV)]
  W -.->|errores y trazas| S[Sentry]
  W -.->|CPU y requests| M[Métricas de Cloudflare]
  GH[GitHub Actions] -->|migraciones y deploy de la API| W
  GH -->|deploy del frontend| P
  TF[Terraform<br/>quickdish-infra] -->|crea| D
  TF -->|crea| P
```

## Recursos por ambiente

| Recurso | Dev | Prod | Quién lo crea |
|---|---|---|---|
| Base D1 | `quickdish-dev` | `quickdish-prod` | Terraform (`cloudflare_d1_database`) |
| Proyecto de Pages | `quickdish-frontend-dev` | `quickdish-frontend-prod` | Terraform (`cloudflare_pages_project`) |
| Worker de la API | `quickdish-api-dev` | `quickdish-api-prod` | `wrangler deploy --env dev` o `--env prod` en el pipeline |
| Origen permitido por CORS | `https://quickdish-frontend-dev.pages.dev` y el Vite local | `https://quickdish-frontend-prod.pages.dev` | `CORS_ORIGINS` en `wrangler.jsonc` |
| Secretos | `JWT_SECRET` en el environment `Development` de GitHub | `JWT_SECRET` en el environment `Production` de GitHub | Alex, a mano |

Los IDs de las bases D1 vienen de la salida `d1_database_id` de Terraform y están en `wrangler.jsonc` de la API.

## Terraform

```
quickdish-infra/
├── environments/
│   ├── dev/    main.tf, variables.tf, outputs.tf, terraform.tfvars
│   └── prod/   main.tf, variables.tf, outputs.tf, terraform.tfvars
└── modules/
    └── environment/   D1 + Pages, reutilizado por los dos ambientes
```

- Un módulo (`modules/environment`) crea los recursos de un ambiente. Dev y Prod lo llaman con su propio `environment`, así los dos son iguales salvo el nombre.
- Las salidas (`outputs.tf`) entregan lo que la API y el frontend necesitan: `d1_database_id`, `d1_database_name`, `pages_project_name` y `pages_url`.
- El estado de Terraform es local, por eso el pipeline no hace `apply`: los recursos se crean una vez desde la máquina de Alex y el resto del equipo solo lee las salidas.

## Decisiones

- **Cloudflare en lugar de un proveedor de contenedores:** Workers y D1 tienen plan gratuito suficiente para el curso y no requieren administrar servidores.
- **Un Worker por ambiente con su propia base:** Dev puede romperse sin afectar a Prod, y las migraciones se prueban primero en Dev.
- **Terraform solo para lo que no cambia en cada deploy:** las bases y los proyectos de Pages. El código de la API se despliega con `wrangler` desde el pipeline.
