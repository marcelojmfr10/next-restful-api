# 03-admin-todos

Administrador de tareas con Prisma/PostgreSQL, REST y Server Actions; carrito con cookies.

## Stack

- Next.js 16.2.9
- React 19.2.4
- TypeScript 5
- Tailwind CSS 4
- Prisma 7.8.0
- Yup 1.7.1

## Arquitectura

- Dos vías de mutación comparables: route handlers (REST) y Server Actions.
- Validación con Yup.

### Estructura

| Ruta | Contenido |
|---|---|
| `app/dashboard/` | rest-todos, server-todos, cookies, products, cart |
| `app/api/` | todos (REST), seed |
| `app/todos/` | actions, helpers, componentes |
| `app/shopping-cart/` | Carrito en cookies |
| `lib/prisma.ts` | Cliente Prisma |
| `prisma/` | Esquema, migraciones, seed |

## Puesta en marcha

```bash
pnpm install
pnpm exec prisma migrate dev
pnpm run dev
```

### Variables de entorno

Usadas por el código:

- `DATABASE_URL`

## Scripts

| Comando | Ejecuta |
|---|---|
| `pnpm run dev` | `next dev` |
| `pnpm run build` | `next build` |
| `pnpm start` | `next start` |
| `pnpm run lint` | `eslint` |
| `pnpm run postinstall` | `prisma generate` |

## Extras

- Crear migración: `pnpm exec prisma migrate dev --name <nombre>`
- Generar cliente: `pnpm exec prisma generate`

## Notas

- No hay `.env.template`: definir `DATABASE_URL` en `.env` de acuerdo con `docker-compose.yaml`.
- Seed: `http://localhost:3000/api/seed`.
