# QuickDish: Restaurant Ordering Platform

**Instituto Tecnológico y de Estudios Superiores de Occidente (ITESO)**
Proyecto final — Infraestructura para el Desarrollo Continuo

**Alumnos:**
- Karen Elizabeth González Santana (Frontend y Docs)
- Alejandra Sarahí González Rayas (Backend y BD)
- Guillermo Alejandro Romero Vázquez (DevOps y QA)

**Docente:** Luis Eduardo Estrada Rodríguez
**Propuesta:** 04 de octubre de 2026 · **Versión final:** 16 de noviembre de 2026, Guadalajara, Jalisco

---

## Páginas de la wiki

| Página | Qué encuentras |
|---|---|
| [Infraestructura](Infraestructura) | Ambientes Dev y Prod, recursos de Cloudflare, Terraform |
| [Deployment y pipelines](Deployment-y-pipelines) | Ramas, PRs, CI, deploy a Dev, aprobación y deploy a Prod |
| [API](API) | Endpoints, roles y ejemplos de request y response |
| [Pruebas y observabilidad](Pruebas-y-observabilidad) | Cómo correr las pruebas, cobertura, APM y métricas |
| [Guion de la presentación](Guion-de-la-presentacion) | Pasos de la demo y quién los hace |

---

## Descripción del proyecto

QuickDish es una aplicación web que digitaliza la toma de pedidos de un restaurante. Los clientes consultan el menú por categorías, agregan platillos a un carrito y generan su pedido sin intervención de un mesero. El personal del restaurante administra desde un panel el menú (categorías, productos y disponibilidad) y da seguimiento a cada pedido. El estado del pedido avanza de pendiente a en preparación, luego a listo y finalmente a entregado.

El sistema maneja dos roles, cliente y administrador, con autenticación. No incluye pagos reales para mantener el alcance dentro del tiempo del curso.

## Componentes

| Componente | Responsabilidad |
|---|---|
| Usuario | Registro, inicio de sesión y rol (cliente o admin) |
| Categoría | Agrupa los productos del menú (tacos, bowls, bebidas, postres) |
| Producto | Platillo con precio en centavos, imagen y disponibilidad |
| Carrito / ItemCarrito | Productos que el cliente va a pedir |
| Pedido / DetallePedido | Orden generada a partir del carrito y su seguimiento |
| EstadoPedido | Ciclo de vida del pedido |

## Métodos (CRUD)

| Componente | Create | Read | Update | Delete | Rol |
|---|---|---|---|---|---|
| Usuario | `POST /auth/register` | `GET /users/me`, `GET /users` | `PATCH /users/me` | `DELETE /users/:id` | Cliente / Admin |
| Usuario (auth) | `POST /auth/login` | | | `POST /auth/logout` | Todos |
| Categoría | `POST /categories` | `GET /categories`, `GET /categories/:id` | `PUT /categories/:id` | `DELETE /categories/:id` | Lectura pública, escritura Admin |
| Producto | `POST /products` | `GET /products`, `GET /products/:id` | `PUT /products/:id`, `PATCH /products/:id` (disponibilidad) | `DELETE /products/:id` | Lectura pública, escritura Admin |
| Carrito | `POST /cart/items` | `GET /cart` | `PATCH /cart/items/:id` | `DELETE /cart/items/:id`, `DELETE /cart` | Cliente |
| Pedido | `POST /orders` | `GET /orders/mine`, `GET /orders/:id`, `GET /orders` (admin) | `PATCH /orders/:id/status` (admin) | `POST /orders/:id/cancel` | Cliente crea y cancela, Admin cambia estado |

El detalle de cada endpoint está en [API](API).

**Reglas de negocio:**
- Un pedido solo se puede cancelar mientras esté en `PENDING`.
- Los estados avanzan de uno en uno: `PENDING` → `IN_PREPARATION` → `READY` → `DELIVERED`. `CANCELLED` es el único salto fuera de esa secuencia.
- `DetallePedido` guarda el precio unitario del momento de la compra. Si después cambia el precio del producto, los pedidos anteriores no se alteran.
- No se pueden agregar al carrito productos con `available = false`.
- El dinero se guarda en centavos enteros (`priceCents`, `totalCents`, `unitPriceCents`).
- Crear un pedido es atómico: se hace con un `batch` de D1. Si el carrito cambió entre la lectura y la escritura, la API responde `409 CART_CHANGED`.

### Diagrama de clases

![Diagrama de clases](diagrama_clases.png)

## Stack de tecnologías

| Componente | Tecnología |
|---|---|
| Frontend | React 19 + TypeScript + Vite |
| Estilos | Tailwind CSS v4 |
| Backend | Cloudflare Workers + Hono |
| Base de datos | Cloudflare D1 (SQLite) |
| ORM | Prisma 7 con el adaptador de D1 |
| Validación | Zod |
| Autenticación | JWT (HS256, 8 horas) con contraseñas en PBKDF2 |
| Pruebas | Vitest (API con `app.request()`, frontend con Testing Library) |
| Calidad de código | ESLint + Prettier |
| Contenedores | Docker: entorno aislado para pruebas y desarrollo local de la API (no se publica en Docker Hub) |
| CI/CD | GitHub Actions |
| Hosting del frontend | Cloudflare Pages |
| Hosting de la API | Cloudflare Workers |
| Base de datos hospedada | Cloudflare D1 |
| Infraestructura como código | Terraform (repo `quickdish-infra`) |
| Observabilidad | Sentry (APM) y métricas de Cloudflare |
| Control de versiones | Git + GitHub |

### Diagrama de arquitectura

![Diagrama de arquitectura](diagrama_arquitectura.png)

### Diagrama de CI/CD

La imagen siguiente es de la propuesta del 4 de octubre y ya no es exacta: usaba `develop` y `staging`. El flujo vigente está en [Deployment y pipelines](Deployment-y-pipelines).

![Diagrama de CI/CD (propuesta)](diagrama_cicd.png)

## Plan de trabajo

### Repositorios

| Repositorio | Contenido |
|---|---|
| [iteso-devops-restaurant-ordering-system](https://github.com/mrcarpinchoo/iteso-devops-restaurant-ordering-system) | Issues, board y wiki (este repo, sin código) |
| [quickdish-api](https://github.com/mrcarpinchoo/quickdish-api) | API en Hono sobre Cloudflare Workers |
| [quickdish-frontend](https://github.com/mrcarpinchoo/quickdish-frontend) | Aplicación React |
| [quickdish-infra](https://github.com/mrcarpinchoo/quickdish-infra) | Terraform de Cloudflare (D1 y Pages por ambiente) |

Los PRs de código referencian los issues con la referencia completa, por ejemplo `mrcarpinchoo/iteso-devops-restaurant-ordering-system#19`, porque los issues viven en este repo.

### Estrategia de ramas

El proyecto usa GitHub Flow con promoción a dos ambientes.

| Rama | Propósito | Reglas |
|---|---|---|
| `main` | Código que se despliega a Dev y, con aprobación, a Prod | Protegida. Solo recibe PRs. Requiere 1 aprobación de otro integrante y los checks `Test` y `Build` en verde. |
| `feature/<issue>-<slug>` | Un cambio o story del board | Nace de `main` y se borra al mergear. |

**Reglas de PR:**
- No hay push directo a `main` desde el 10 de noviembre.
- Cada PR necesita 1 aprobación de otra persona.
- Los PRs intermedios usan `Refs #N` y el último `Closes #N`, para que el board y los commits queden ligados.
- Un PR apilado (que apunta a la rama de otro PR) se cambia a `main` después de mergear el de abajo.

### Plan final de una semana

El proyecto tuvo 8 semanas en la propuesta. El plan final cubrió del 10 al 16 de noviembre de 2026, con 3 PBIs y 13 stories.

| PBI | Responsable | Stories | Puntos |
|---|---|---|---:|
| [#4](https://github.com/mrcarpinchoo/iteso-devops-restaurant-ordering-system/issues/4) Backend y BD | Ale | #5, #8, #11, #18 | 35 |
| [#20](https://github.com/mrcarpinchoo/iteso-devops-restaurant-ordering-system/issues/20) Frontend y Docs | Karen | #13, #19, #25, #7 | 36 |
| [#21](https://github.com/mrcarpinchoo/iteso-devops-restaurant-ordering-system/issues/21) DevOps y QA | Alex | #3, #14, #27, #2, #15 | 38 |

El board del proyecto está en [QuickDish (Project #2)](https://github.com/users/mrcarpinchoo/projects/2). Estados: Todo, In Progress, In Review, Done.

---

## Lo que cambió desde la propuesta

- Se eliminó `develop` y GitFlow. Hay `main` y ramas `feature/*`.
- El ambiente de integración se llama **Dev**, no staging.
- El proyecto pasó de monorepo a tres repositorios (API, frontend, infra).
- Los PRs de código se revisan con 1 aprobación y los checks de CI son obligatorios.
- Docker se usa para el entorno de pruebas de la API, no como imagen publicada.
