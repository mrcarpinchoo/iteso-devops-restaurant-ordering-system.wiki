# API

[← Home](Home)

Base URL en local: `http://localhost:8787`. En Dev y Prod, ver [Deployment y pipelines](Deployment-y-pipelines#urls).

Las respuestas de error tienen la forma `{ "error": { "code": "...", "message": "..." } }`. Los errores de validación usan `400`, los de autenticación `401`, los de rol `403`, los de estado o concurrencia `409`, y los no encontrados `404`.

**Autenticación:** las rutas protegidas esperan `Authorization: Bearer <token>`. El token se obtiene con `POST /auth/login` y dura 8 horas.

**Roles:** `CUSTOMER` (cliente) y `ADMIN`.

## Endpoints

| Método | Ruta | Acceso | Descripción |
|---|---|---|---|
| GET | `/health` | Público | Estado del Worker: `status`, `env`, `version` y `db` |
| POST | `/auth/register` | Público | Crea un cliente |
| POST | `/auth/login` | Público | Devuelve un token JWT |
| POST | `/auth/logout` | Autenticado | Responde `204` |
| GET | `/users/me` | Autenticado | Perfil del usuario actual |
| PATCH | `/users/me` | Autenticado | Actualiza nombre o correo |
| GET | `/users` | Admin | Lista usuarios |
| DELETE | `/users/:id` | Admin | Elimina un usuario |
| GET | `/categories` | Público | Lista categorías (opcionalmente con filtros) |
| GET | `/categories/:id` | Público | Detalle de una categoría |
| POST | `/categories` | Admin | Crea una categoría |
| PUT | `/categories/:id` | Admin | Actualiza una categoría |
| DELETE | `/categories/:id` | Admin | Elimina una categoría |
| GET | `/products` | Público | Lista productos con filtros (categoría, disponibilidad) |
| GET | `/products/:id` | Público | Detalle de un producto |
| POST | `/products` | Admin | Crea un producto |
| PUT | `/products/:id` | Admin | Actualiza un producto |
| PATCH | `/products/:id` | Admin | Cambia la disponibilidad |
| DELETE | `/products/:id` | Admin | Elimina un producto |
| GET | `/cart` | Cliente | Carrito con total |
| POST | `/cart/items` | Cliente | Agrega un producto |
| PATCH | `/cart/items/:id` | Cliente | Cambia la cantidad |
| DELETE | `/cart/items/:id` | Cliente | Quita un producto |
| DELETE | `/cart` | Cliente | Vacía el carrito |
| POST | `/orders` | Cliente | Crea un pedido desde el carrito (atómico) |
| GET | `/orders/mine` | Cliente | Pedidos del cliente |
| GET | `/orders/:id` | Dueño o admin | Detalle de un pedido |
| POST | `/orders/:id/cancel` | Dueño | Cancela si está en `PENDING` |
| GET | `/orders` | Admin | Lista todos los pedidos (filtro por estado) |
| PATCH | `/orders/:id/status` | Admin | Avanza el estado un paso |

## Ejemplos

### Login

Request:

```http
POST /auth/login
Content-Type: application/json

{ "email": "customer@quickdish.test", "password": "Customer12345" }
```

Response `200`: `{ "token": "eyJ...", "user": { ... } }`. El objeto `user` nunca incluye la contraseña.

> El usuario de prueba solo existe en Dev y en local (`seed/seed.sql`), nunca en Prod.

### Crear pedido desde el carrito

Request:

```http
POST /orders
Authorization: Bearer <token>
Content-Type: application/json

{ "notes": "Sin cebolla" }
```

Response `201`: el pedido recién creado, en estado `PENDING`, con `totalCents` en centavos y el precio de cada producto congelado en `unitPriceCents`. Ejemplo simplificado:

```json
{ "id": "9a1c...", "status": "PENDING", "totalCents": 7000, "notes": "Sin cebolla" }
```

Si el carrito cambió mientras se creaba el pedido, la respuesta es `409` con `code: "CART_CHANGED"`.

### Avanzar el estado (admin)

Request:

```http
PATCH /orders/9a1c.../status
Authorization: Bearer <token-admin>
Content-Type: application/json

{ "status": "IN_PREPARATION" }
```

Response `200` con el pedido actualizado. Si el salto no es válido (por ejemplo `PENDING` → `DELIVERED`), la respuesta es `400` con `code: "INVALID_STATUS_TRANSITION"`. Si otro admin cambió el estado antes, es `409` con `code: "ORDER_STATUS_CHANGED"`.

## Pruebas

Los endpoints se prueban con `app.request()` de Hono y una base de Prisma simulada, así que las pruebas no tocan D1. Ver [Pruebas y observabilidad](Pruebas-y-observabilidad).
