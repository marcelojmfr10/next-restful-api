# AGENTS.md — 03-admin-todos

Administrador de tareas con Prisma/PostgreSQL, REST y Server Actions; carrito con cookies.

## Stack

- Next.js 16.2.9
- React 19.2.4
- TypeScript 5
- Tailwind CSS 4
- Prisma 7.8.0
- Yup 1.7.1

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm run dev` | `next dev` |
| `pnpm run build` | `next build` |
| `pnpm start` | `next start` |
| `pnpm run lint` | `eslint` |
| `pnpm run postinstall` | `prisma generate` |

## Estructura

| Ruta | Contenido |
|---|---|
| `app/dashboard/` | rest-todos, server-todos, cookies, products, cart |
| `app/api/` | todos (REST), seed |
| `app/todos/` | actions, helpers, componentes |
| `app/shopping-cart/` | Carrito en cookies |
| `lib/prisma.ts` | Cliente Prisma |
| `prisma/` | Esquema, migraciones, seed |

## Arquitectura

- Dos vías de mutación comparables: route handlers (REST) y Server Actions.
- Validación con Yup.

## Convenciones

- App Router: carpetas = rutas (`page.tsx`, `layout.tsx`).
- Server Components por defecto; `"use client"` solo si hay estado/eventos.
- Tailwind 4.

## Precauciones

- No hay `.env.template`: definir `DATABASE_URL` en `.env` de acuerdo con `docker-compose.yaml`.
- Seed: `http://localhost:3000/api/seed`.
- Variables de entorno: `DATABASE_URL`. No versionar valores reales.

Más detalle en [README.md](./README.md).

<!-- docs:arquitectura -->

# AGENTS.md — 03-admin-todos

Administrador de tareas con Prisma/PostgreSQL, REST y Server Actions; carrito con cookies.

## Stack

- Next.js 16.2.9
- React 19.2.4
- TypeScript 5
- Tailwind CSS 4
- Prisma 7.8.0
- Yup 1.7.1

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm run dev` | `next dev` |
| `pnpm run build` | `next build` |
| `pnpm start` | `next start` |
| `pnpm run lint` | `eslint` |
| `pnpm run postinstall` | `prisma generate` |

## Estructura

| Ruta | Contenido |
|---|---|
| `app/dashboard/` | rest-todos, server-todos, cookies, products, cart |
| `app/api/` | todos (REST), seed |
| `app/todos/` | actions, helpers, componentes |
| `app/shopping-cart/` | Carrito en cookies |
| `lib/prisma.ts` | Cliente Prisma |
| `prisma/` | Esquema, migraciones, seed |

## Arquitectura

- Dos vías de mutación comparables: route handlers (REST) y Server Actions.
- Validación con Yup.

## Convenciones

- App Router: carpetas = rutas (`page.tsx`, `layout.tsx`).
- Server Components por defecto; `"use client"` solo si hay estado/eventos.
- Tailwind 4.

## Precauciones

- No hay `.env.template`: definir `DATABASE_URL` en `.env` de acuerdo con `docker-compose.yaml`.
- Seed: `http://localhost:3000/api/seed`.
- Variables de entorno: `DATABASE_URL`. No versionar valores reales.

Más detalle en [README.md](./README.md).
