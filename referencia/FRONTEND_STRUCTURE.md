# FRONTEND_STRUCTURE.md

> Proyecto `eb-front` - Next.js App Router + Tailwind + Redux Toolkit + Axios + Firebase + React Hook Form.

---

## 1. Raiz del proyecto

```text
eb-front/
├─ public/               assets servidos por Next
├─ src/                  codigo fuente
├─ components.json       config de componentes
├─ eslint.config.mjs
├─ next.config.ts
├─ package.json / package-lock.json
├─ postcss.config.mjs
├─ tsconfig.json
└─ README.md
```

No documentar como fuente de verdad carpetas generadas (`.next/`, `node_modules/`) ni secretos locales (`.env.local`).

---

## 2. `src/`

```text
src/
├─ api/          instancias Axios por modulo
├─ app/          rutas App Router
├─ components/   atoms, molecules, organisms y features
├─ core/         config, constants, data, enums, helpers, lib, models, utils
├─ guards/       role-guard, user-flow-guard
├─ hooks/        hooks de orquestacion por modulo
├─ providers/    auth-provider, redux-provider
└─ store/        slices Redux + store.ts
```

---

## 3. `src/api/`

Cada carpeta expone una instancia Axios. Algunas apuntan a una base especifica y otras al `BASE_URL` general para consumir varios recursos.

| Modulo | Archivo | Base URL |
|---|---|---|
| `auth` | `auth-api.ts` | `/auth` |
| `cart` | `cart-api.ts` | `/cart` |
| `category` | `category-api.ts` | `/categories` |
| `client` | `client-api.ts` | `/client` |
| `product` | `product-api.ts` | `/products` |
| `production` | `production-api.ts` | `${BASE_URL}` |
| `storehouse` | `storehouse-api.ts` | `${BASE_URL}` |
| `supplie` | `supplie-api.ts` | `/supplies` |
| `supplier` | `supplier-api.ts` | `/suppliers` |
| `workshop` | `workshop-api.ts` | `/workshops` |

`src/api/index.ts` re-exporta todos esos modulos.

---

## 4. `src/app/`

Rutas actuales relevantes:

```text
app/
├─ (public)/
│  ├─ auth/{login,register,reset-password}
│  ├─ cart
│  ├─ catalogue/[type]
│  ├─ checkout
│  ├─ forgot-password
│  ├─ home
│  └─ product/[id]
├─ admin/
│  ├─ categories
│  ├─ clients/{companies,persons}
│  ├─ invoice
│  ├─ movements
│  ├─ orders/{finished,in-progress,recents}
│  ├─ payments
│  ├─ production/{create,details,plan,complete}
│  ├─ products/{create,[id]}
│  ├─ quotations/{add,edit}
│  ├─ reviews
│  ├─ storehouse/{create,details,complete}
│  ├─ suppliers/[id]
│  ├─ supplies
│  ├─ users-roles
│  └─ workshops
├─ client/
│  └─ settings
└─ storekeeper/
   ├─ inventory
   └─ supply/id
```

La ruta se define por carpetas. Los grupos entre parentesis no agregan segmento a la URL.

---

## 5. `src/components/`

```text
components/
├─ atoms/        botones, inputs, modal/drawer base, skeleton, iconos
├─ molecules/    cards, carousel, stepper, modal-footer
├─ organisms/    layouts grandes, checkout, nav, footer, modales, tablas
├─ features/     vistas complejas de dominio (production, pre-production, storehouse)
└─ index.ts
```

Regla practica:
- `atoms`: piezas simples y reusables.
- `molecules`: combinan atoms sin manejar flujos grandes.
- `organisms`: bloques de UI de pantalla.
- `features`: componentes de dominio con comportamiento denso.

---

## 6. `src/core/`

```text
core/
├─ config/      env client/server
├─ constants/   datos constantes (`colors`, `variants`, Peru data)
├─ data/        contenido estatico para UI
├─ enums/       enums compartidos
├─ helpers/     funciones de dominio puntual
├─ lib/         setup de librerias externas
├─ models/      modelos y mappers
└─ utils/       utilidades transversales
```

Ver [`MODELS_AND_MAPPERS.md`](MODELS_AND_MAPPERS.md) para el detalle de `core/models`.

---

## 7. Guards y providers

`guards/`
- `role-guard.tsx`
- `user-flow-guard.tsx`

`providers/`
- `auth-provider.tsx`
- `redux-provider.tsx`

---

## 8. Hooks y store

Ver [`HOOKS_AND_STORE.md`](HOOKS_AND_STORE.md).

Modulos con hook/store actuales: `auth`, `cart`, `category`, `client`, `extra`, `product`, `production`, `storehouse`, `supplie`, `user/management`.

---

## 9. Aliases TS

Definidos en `tsconfig.json`:

| Alias | Apunta a |
|---|---|
| `@/*` | `src/*` |
| `@config-client` | `core/config/env.client.ts` |
| `@config-server` | `core/config/env.server.ts` |
| `@constants` | `core/constants/index.ts` |
| `@enums` | `core/enums/index.ts` |
| `@helpers` | `core/helpers/index.ts` |
| `@lib` | `core/lib/index.ts` |
| `@models` | `core/models/index.ts` |
| `@utils` | `core/utils/index.ts` |
| `@api` | `api/index.ts` |
| `@hooks` | `hooks/index.ts` |
| `@store` | `store/index.ts` |
| `@components` | `components/index.ts` |
| `@data` | `core/data/index.ts` |

Nota: no existen aliases especificos `@components/atoms`, `@components/molecules` o `@components/organisms`; usar `@components` o `@/...` segun corresponda.
