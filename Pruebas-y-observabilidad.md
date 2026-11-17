# Pruebas y observabilidad

[← Home](Home)

## Pruebas

### API ([quickdish-api](https://github.com/mrcarpinchoo/quickdish-api))

Las pruebas corren en Node con Vitest. Las rutas se prueban con `app.request()` de Hono y Prisma se reemplaza por una base simulada (`test/fake-prisma.ts`), así que no se usa D1 en las pruebas.

```bash
pnpm test               # todas las pruebas
pnpm test:ci            # con cobertura y reporte JUnit (lo que corre el CI)
pnpm typecheck && pnpm lint && pnpm format:check
```

Cubren autenticación y roles, catálogo, carrito, creación de pedidos (incluido el `batch` atómico), cancelación y cambio de estado del admin, errores con su código y CORS.

En el CI la cobertura y el reporte JUnit aparecen en el resumen del run y como artefactos `coverage-report` y `test-report`.

> Pendiente: el porcentaje de cobertura de la historia #15 (meta ≥ 70 %). Ponerlo aquí cuando el run de `main` lo muestre.

### Frontend ([quickdish-frontend](https://github.com/mrcarpinchoo/quickdish-frontend))

```bash
pnpm test:ci            # Vitest con jsdom y Testing Library, con cobertura
pnpm typecheck && pnpm lint && pnpm format:check
```

El CI corre las mismas comprobaciones en cada PR y publica `test-report`, `coverage-report` y `frontend-build`.

## Observabilidad

| Criterio | Herramienta | Estado |
|---|---|---|
| APM: errores, trazas y mensajes | Sentry | Pendiente (#2) |
| Métricas: CPU, memoria y requests | Cloudflare (Workers) | Pendiente (#2) |
| Logs del Worker | Workers Logs (`observability.enabled` en `wrangler.jsonc`) | Activo |

Lo que ya está en el código y se va a ver en los logs:
- `login_failed` cuando falla el login. La contraseña nunca se registra.
- `order_status_changed` cuando un admin cambia el estado de un pedido.
- `/health` responde `503` con `db: "error"` si D1 no responde, para que un monitor de uptime lo detecte.

### Evidencia que falta (para la presentación)

- [ ] Sentry: un error, una traza y un mensaje de Prod, con captura.
- [ ] Cloudflare: CPU y requests del Worker de Prod después de generar tráfico.
- [ ] Captura de la cobertura en el run de `main`.
