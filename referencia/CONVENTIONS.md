# CONVENTIONS.md

Convenciones para `eb-front`, `eb-back` y `eb-master-docs`.

---

## 1. Naming

| Elemento | Convencion | Ejemplo |
|---|---|---|
| Variables / funciones | camelCase | `firstName`, `startUploadPhoto()` |
| Clases / interfaces / types | PascalCase | `AuthService`, `UserDocument` |
| Enums | PascalCase para enum; miembros segun enum existente | `ClientType`, `Roles.ADMIN` |
| Archivos frontend | kebab-case | `auth-slice.ts`, `checkout-stepper.tsx` |
| Carpetas frontend | lowercase / kebab-case | `auth/`, `storehouse/` |
| Payloads API / DB | snake_case preferente | `first_name`, `id_product` |
| Variables de entorno | SCREAMING_SNAKE_CASE | `BASE_URL`, `DATABASE_URL` |

Frontend internamente usa camelCase. Backend/API/DB usa snake_case como regla general, pero hay excepciones existentes documentadas en [`DATA_MODEL.md`](DATA_MODEL.md).

---

## 2. Imports frontend

Aliases actuales en `eb-front/tsconfig.json`:

`@/*`, `@config-client`, `@config-server`, `@constants`, `@enums`, `@helpers`, `@lib`, `@models`, `@utils`, `@api`, `@hooks`, `@store`, `@components`, `@data`.

Reglas:
- Usar aliases cuando eviten rutas relativas largas.
- No asumir aliases `@components/atoms` o similares: hoy no estan declarados.
- Si se agrega un alias, actualizar [`FRONTEND_STRUCTURE.md`](FRONTEND_STRUCTURE.md).

---

## 3. Frontend

- Vista consume hooks; evitar llamadas directas a Axios desde pages/componentes cuando exista hook del dominio.
- Hook orquesta API, mapper, token y dispatch.
- Slice contiene estado/reducers, no HTTP.
- Formularios con React Hook Form cuando sean flujos editables reales.
- Instancia Axios por dominio en `src/api`.
- Modelos/mappers en `src/core/models` cuando haya conversion de datos o tipos compartidos.
- Componentes:
  - `atoms` para piezas simples.
  - `molecules` para composiciones pequenas.
  - `organisms` para bloques grandes.
  - `features` para componentes densos de dominio.
- Archivos que usan hooks de React/Redux deben empezar con `"use client"`.

---

## 4. Backend

- Cada dominio vive en `src/modules/<dominio>/`.
- Respetar la estructura existente del modulo (`controller` vs `controllers`, `schema` vs `schemas`, `dto` vs `dtos`).
- DTOs con `class-validator` cuando reciben datos externos.
- Schemas Mongoose con `collection` explicito.
- Preferir timestamps `created_at` / `updated_at` en schemas nuevos.
- Controllers con `@ApiTags` y `@ApiOperation`.
- Todo endpoint debe tener auth clara:
  - `@Public()` para abierto.
  - `@ApiBearerAuth('firebase-auth')` + `@AuthRoles(...)` cuando sea privado por rol.
  - Si depende del guard global sin rol, documentarlo como "Default guard".
- Logica de negocio en services.
- Jobs async en `processor/` con BullMQ.

---

## 5. Documentacion

- `referencia/ENDPOINTS.md` se actualiza al tocar controladores/rutas.
- `referencia/DATA_MODEL.md` se actualiza al tocar schemas/campos.
- `referencia/FRONTEND_STRUCTURE.md`, `HOOKS_AND_STORE.md` y `MODELS_AND_MAPPERS.md` se actualizan al agregar carpetas, APIs, hooks, stores o modelos.
- `sesiones/INDEX.md` solo guarda bitacora resumida. Las carpetas de sesion quedan locales.

---

## 6. Errores

- Backend: lanzar excepciones HTTP o errores de dominio manejables, no strings sueltos.
- Frontend: `try/catch/finally` en hooks; limpiar loading en `finally`.
- Modelar errores comunes en `core/models/error` cuando se reutilicen.

---

## 7. Commits / branches sugeridos

- Commits: `feat:`, `fix:`, `refactor:`, `docs:`, `chore:`.
- Branches: `feat/<modulo>-<descripcion>`, `fix/<bug>`.

---

## 8. No hacer

- No crear endpoints duplicados sin consultar `ENDPOINTS.md`.
- No crear colecciones/campos sin consultar `DATA_MODEL.md`.
- No dejar `@Public()` temporal en endpoints privados antes de mergear a produccion.
- No commitear `.env` o `.env.local`.
- No esconder pendientes: documentarlos en la sesion y en el indice correspondiente.
