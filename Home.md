# QuickDish: Restaurant Ordering Platform

**Instituto Tecnológico y de Estudios Superiores de Occidente (ITESO)**
Propuesta del proyecto final — Infraestructura para el Desarrollo Continuo

**Alumnos:**
- Karen Elizabeth González Santana
- Alejandra Sarahí González Rayas
- Guillermo Alejandro Romero Vázquez

**Docente:** Luis Eduardo Estrada Rodríguez
**Fecha:** 04 de octubre de 2026, Guadalajara, Jalisco

---

## Descripción del proyecto

QuickDish es una aplicación web que digitaliza la toma de pedidos de un restaurante. Los clientes consultan el menú por categorías, agregan platillos a un carrito y generan su pedido sin intervención de un mesero. El personal del restaurante administra desde un panel el menú (categorías, productos y disponibilidad) y da seguimiento a cada pedido. El estado del pedido avanza de pendiente a en preparación, luego a listo y finalmente a entregado.

El sistema maneja dos roles, cliente y administrador, con autenticación. No incluye pagos reales para mantener el alcance dentro de dos meses.

## Componentes

| Componente | Responsabilidad |
|---|---|
| Usuario | Registro, inicio de sesión y rol (cliente o admin) |
| Categoría | Agrupa los productos del menú (bebidas, postres…) |
| Producto | Platillo con precio, imagen y disponibilidad |
| Carrito / ItemCarrito | Productos que el cliente va a pedir |
| Pedido / DetallePedido | Orden generada a partir del carrito y su seguimiento |
| EstadoPedido | Ciclo de vida del pedido |

## Métodos (CRUD)

| Componente | Create | Read | Update | Delete | Rol |
|---|---|---|---|---|---|
| Usuario | `registrar()` | `obtenerPerfil()`, `listar()` | `actualizar()` | `eliminar()` | Cliente / Admin |
| Usuario (auth) | `iniciarSesion()` | | | `cerrarSesion()` | Todos |
| Categoría | `crear()` | `listar()`, `obtenerPorId()` | `actualizar()` | `eliminar()` | Lectura pública, escritura Admin |
| Producto | `crear()` | `listar(filtros)`, `obtenerPorId()` | `actualizar()`, `cambiarDisponibilidad()` | `eliminar()` | Lectura pública, escritura Admin |
| Carrito | `agregarItem()` | `obtener()`, `calcularTotal()` | `actualizarCantidad()` | `quitarItem()`, `vaciar()` | Cliente |
| Pedido | `crearDesdeCarrito()` | `listarPorUsuario()`, `listarTodos(estado)`, `obtenerPorId()` | `cambiarEstado()` | `cancelar()` | Cliente crea y cancela, Admin cambia estado |

**Reglas de negocio:**
- Un pedido solo se puede cancelar mientras esté en `PENDIENTE`.
- `DetallePedido` guarda el `precioUnitario` del momento de la compra. Así, si después cambia el precio del producto, los pedidos anteriores no se alteran.
- No se pueden agregar al carrito productos con `disponible = false`.

### Diagrama de clases

![Diagrama de clases](diagrama_clases.png)

## Stack de Tecnologías

| Component | Technology |
|---|---|
| Frontend | React + TypeScript + Vite |
| Styling | Tailwind CSS |
| Backend | Cloudflare Workers + Hono |
| Language | TypeScript |
| Database | Cloudflare D1 (SQLite) |
| ORM | Prisma ORM |
| Validation | Zod |
| Authentication | JWT |
| Testing | Vitest |
| API testing | Hono testing utilities / Vitest |
| Containerization | Docker |
| Container Registry | Docker Hub |
| CI/CD | GitHub Actions |
| Frontend hosting | Cloudflare Pages |
| Backend hosting | Cloudflare Workers |
| Database hosting | Cloudflare D1 |
| Infrastructure as Code | Terraform |
| Code quality | ESLint + Prettier |
| Version control | Git + GitHub |

### Diagrama de Arquitectura

![Diagrama de arquitectura](diagrama_arquitectura.png)

### Diagrama de CI/CD

![Diagrama de CI/CD](diagrama_cicd.png)

## Plan de trabajo

### Estrategia de ramas

El repositorio sigue un flujo de dos ramas largas más ramas cortas de trabajo:

| Rama | Propósito | Reglas |
|---|---|---|
| `main` | Código en producción (Cloudflare Pages/Workers de prod) | Protegida. Solo recibe merges vía PR desde `develop` o `hotfix/*`. Requiere CI en verde y 1 aprobación. Cada merge genera un tag `vX.Y.Z`. |
| `develop` | Integración continua del sprint actual (staging) | Protegida. Solo recibe merges vía PR desde `feature/*`. Requiere CI en verde y 1 aprobación. |
| `feature/<issue>-<slug>` | Una funcionalidad o issue del board (p. ej. `feature/8-registro-login`) | Nace de `develop`, se fusiona a `develop` y se borra al mergear. |
| `hotfix/<slug>` | Corrección urgente en producción | Nace de `main`, se fusiona a `main` y luego se sincroniza a `develop`. |

**Reglas de Pull Request:**
- Todo cambio a `main` o `develop` pasa por PR; no se permite push directo (branch protection).
- El PR debe pasar el workflow de CI (lint, pruebas unitarias con Vitest, build) antes de poder fusionarse.
- Requiere al menos 1 aprobación de otro integrante del equipo.
- El PR referencia el issue que resuelve (`Closes #N`) para que el item del board pase automáticamente a **Done**.
- Los PR a `main` solo se abren desde `develop` (fin de sprint) o desde `hotfix/*`.

### Sprints

Proyecto de 8 semanas dividido en 4 sprints de 2 semanas, con 3 integrantes (Backend/BD, Frontend/Docs, DevOps/QA):

| Sprint | Fechas | Enfoque |
|---|---|---|
| Sprint 1 | 5 oct – 18 oct 2026 | Setup e infraestructura base |
| Sprint 2 | 19 oct – 1 nov 2026 | Autenticación y menú |
| Sprint 3 | 2 nov – 15 nov 2026 | Carrito y pedidos |
| Sprint 4 | 16 nov – 29 nov 2026 | Panel administrativo y despliegue |

### GitHub Project Board

El backlog completo (30 issues) vive en el GitHub Project: **[QuickDish](https://github.com/users/mrcarpinchoo/projects/2)**, vinculado directamente al repositorio [iteso-devops-restaurant-ordering-system](https://github.com/mrcarpinchoo/iteso-devops-restaurant-ordering-system).

- **Status:** Backlog · Todo (sprint actual) · In Progress · In Review · Done.
- **Campos:** Sprint (iteración), Prioridad (Alta/Media/Baja), Estimación (story points), Área (Backend, Base de datos, Frontend, DevOps, QA, Docs) y Responsable.
- **Etiquetas:** backend, database, frontend, devops, testing, docs, auth, enhancement, nice-to-have.
- **Vistas:** Board (por Status), Por sprint (tabla agrupada por Sprint), Por persona (tabla agrupada por Responsable).

<img width="1365" height="634" alt="image" src="https://github.com/user-attachments/assets/0f1b2fe1-aafa-4c5c-92e1-e3baf59fde94" />

