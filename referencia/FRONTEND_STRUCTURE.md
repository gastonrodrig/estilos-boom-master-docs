# FRONTEND_STRUCTURE.md

> Proyecto **`eb-front`** — Next.js 15 (App Router) + Tailwind + Redux Toolkit + Axios + Firebase + React Hook Form.

---

## 1. Raíz del proyecto

```
eb-front/
├─ .github/              configs de GitHub (CI, etc.)
├─ .next/                build generado por Next
├─ node_modules/
├─ public/               estáticos servidos directo (img, íconos, pdfs)
├─ src/                  todo el código fuente
├─ .env.local            secretos (NO se commitea)
├─ .gitignore
├─ components.json       config shadcn-style
├─ eslint.config.mjs
├─ next.config.ts
├─ package.json / package-lock.json
├─ postcss.config.mjs
├─ README.md
└─ tsconfig.json
```

---

## 2. `src/` — vista de pájaro

```
src/
├─ api/          Axios instances por módulo (auth, client, product, cart…)
├─ app/          App Router (rutas + layouts)
├─ components/   Atomic Design (atoms / molecules / organisms)
├─ core/         config, constants, data, enums, helpers, lib, models, utils
├─ guards/       role-guard, user-flow-guard
├─ hooks/        useXxxStore por módulo
├─ providers/    auth-provider, redux-provider
└─ store/        slices Redux + store.ts
```

---

## 3. `src/api/<modulo>/`

Cada módulo expone una **instancia Axios** preconfigurada con `baseURL`.

```
api/
├─ auth/
│   ├─ auth-api.ts     ← export const AuthApi = axios.create({ baseURL: `${serverEnv.BASE_URL}/auth` })
│   └─ index.ts
├─ client/
│   ├─ client-api.ts
│   └─ index.ts
├─ cart/
├─ product/
└─ index.ts            ← re-exporta todo: `import { clientApi } from "@api"`
```

**Alias TS**: `@api` apunta a `src/api`.

---

## 4. `src/app/`

App Router. Estructura típica:

```
app/
├─ (public)/         agrupa rutas públicas sin agregar segmento a la URL
├─ admin/            rutas exclusivas rol Administrador
├─ client/           rutas rol Cliente
├─ globals.css
├─ layout.tsx
├─ not-found.tsx
└─ page.tsx
```

> El ruteo se basa en carpetas → cada carpeta dentro de `app/` es una ruta.

---

## 5. `src/components/`

Atomic Design:

```
components/
├─ atoms/        TextInput, PasswordInput, CTA, GoogleButton, íconos…
├─ molecules/    pequeñas combinaciones (cards, bloques funcionales)
├─ organisms/    bloques grandes (AuthSplitCard, headers, hero, modales)
└─ index.ts
```

- **atoms**: piezas simples y aisladas que mantienen las vistas limpias.
- **molecules**: encapsulan estructuras pequeñas para no repetir código entre páginas/organismos.
- **organisms**: bloques completos. No tienen que reutilizarse mucho; sirven para modularizar.

**Alias TS**: `@components/atoms`, `@components/molecules`, `@components/organisms`.

---

## 6. `src/core/`

```
core/
├─ config/      variables de entorno separadas (cliente vs servidor)
├─ constants/   constantes globales (string repetidos)
├─ data/        mocks/contenido estático para UI (benefits, new-arrivals, navbar-menu)
├─ enums/       enums compartidos por módulo
├─ helpers/     funciones que apoyan una lógica específica (ej. getFirebaseAuthToken, validación de password)
├─ lib/         configuración base de librerías externas (ej. Firebase)
├─ models/      tipos + mappers por módulo  →  ver MODELS_AND_MAPPERS.md
└─ utils/       funciones reutilizables sin dominio (axios-config.ts → getAuthConfig)
```

---

## 7. `src/guards/`

Componentes que controlan acceso/flujo según auth y rol:
- `role-guard.tsx`
- `user-flow-guard.tsx`

---

## 8. `src/providers/`

Envuelven la app para proveer estado global y config:
- `auth-provider.tsx`
- `redux-provider.tsx`

---

## 9. `src/hooks/` y `src/store/`

Tienen su propia guía detallada → ver [`HOOKS_AND_STORE.md`](HOOKS_AND_STORE.md).

```
hooks/<modulo>/use-<modulo>-store.ts
store/<modulo>/<modulo>-slice.ts
store/store.ts        ← arma el store global
```

Módulos actuales (ambos en hooks y store): `auth`, `cart`, `category`, `client`, `product`, `production`, `user`. En hooks además existe `extra/use-screen-sizes.ts`.

---

## 10. Aliases TS clave

| Alias | Apunta a |
|---|---|
| `@api` | `src/api` |
| `@store` | `src/store` |
| `@hooks` | `src/hooks` |
| `@models` | `src/core/models` |
| `@utils` | `src/core/utils` |
| `@helpers` | `src/core/helpers` |
| `@components/atoms` | `src/components/atoms` |
| `@components/molecules` | `src/components/molecules` |
| `@components/organisms` | `src/components/organisms` |
| `@config-server` | server-only env config |

> Revisar siempre `tsconfig.json` antes de inventar imports relativos.
