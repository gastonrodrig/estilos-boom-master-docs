# CONVENTIONS.md

Convenciones obligatorias para `eb-front` y `eb-back`.

---

## 1. Naming

| Elemento | Convención | Ejemplo |
|---|---|---|
| Variables | camelCase | `firstName`, `photoURL` |
| Funciones | camelCase | `setClientData()`, `startUploadPhoto()` |
| Clases | PascalCase | `AuthService`, `UserController` |
| Interfaces | PascalCase | `AuthState`, `ExtraInformationValues` |
| Types | PascalCase | `LoginPayload`, `UserDocument` |
| Enums (y miembros) | PascalCase | `ClientType.Persona`, `Roles.ADMIN` |
| Archivos | kebab-case | `auth-slice.ts`, `checkout-stepper.tsx` |
| Carpetas | lowercase / kebab-case | `auth/`, `client-company/` |
| Columnas DB / payloads HTTP | snake_case | `first_name`, `document_number` |
| Estados string | kebab-case | `"not-authenticated"`, `"checking"` |
| Variables de entorno | SCREAMING_SNAKE_CASE | `BASE_URL`, `FIREBASE_API_KEY` |

> Frontend → **camelCase** internamente.
> API/Backend/DB → **snake_case**.
> El puente entre los dos vive en los **mappers** (`*.mappers.ts` en `core/models/`).

---

## 2. Imports

- Usar aliases TS, no rutas relativas largas:
  `@api`, `@store`, `@hooks`, `@models`, `@utils`, `@helpers`, `@components/atoms|molecules|organisms`, `@enums`, `@config-server`.
- Si el alias no existe → agregar el `path` en `tsconfig.json` antes de inventar imports.

---

## 3. Frontend — patrones obligatorios

- **Vista jamás llama a la API ni a `dispatch`**. Solo consume hooks.
- **Hook**: orquesta API + mapper + slice.
- **Slice**: solo estado puro.
- **React Hook Form** para todos los formularios (`useForm`, `register`, `handleSubmit`, `errors`, `isSubmitting`).
- **Atomic Design** estricto: `atoms` simples, `molecules` combinan atoms, `organisms` son bloques grandes.
- **`"use client"`** al tope de cualquier archivo que use hooks de React/Redux.
- **Axios**: una instancia por módulo, no llamar a `axios` directo.
- Estados booleanos de carga viven en el slice, no en la vista.

---

## 4. Backend — patrones obligatorios

- Cada módulo dentro de `src/modules/<dominio>/`.
- Carpetas estándar dentro de un módulo: `controllers/`, `services/`, `dto/`, `schemas/`, `enums/` (si aplica) y `<modulo>.module.ts`.
- DTOs validados con `class-validator` (`@IsEmail`, `@IsEnum`, `@IsString`, etc.).
- Schemas Mongoose con `timestamps: { createdAt: 'created_at', updatedAt: 'updated_at' }` y `collection` explícito en snake_case plural.
- Endpoints decorados con `@ApiTags`, `@ApiOperation`, `@ApiBearerAuth('firebase-auth')` cuando aplique.
- `@Public()` para endpoints abiertos (necesario para probar local desde Swagger sin token).
- `@AuthRoles(Roles.X)` para restringir por rol.
- Lógica de negocio en `services/`. Los `controllers/` solo orquestan.
- Tareas asíncronas (mail, etc.) van en `processor/` con BullMQ.

---

## 5. Errores

- **Backend**: usar filtros HTTP en `core/filters/` y códigos en `core/common/`. No retornar strings sueltos.
- **Frontend**: `try/catch/finally` en hooks; setear `loading: false` siempre en `finally`; mapear errores conocidos en `core/models/error/`.

---

## 6. Commits / branches (sugerido)

- Prefijos: `feat:`, `fix:`, `refactor:`, `docs:`, `chore:`.
- Branches: `feat/<modulo>-<descripcion-corta>`, `fix/<bug>`.

---

## 7. Lo que **nunca** se hace

- ❌ Llamar `axios` directo desde una vista o componente.
- ❌ Poner reglas de negocio en `atoms` o `molecules`.
- ❌ Definir `useState` para `loading`/`data` cuando ya hay un slice del módulo.
- ❌ Usar `any` en payloads/responses tipables.
- ❌ Mezclar camelCase y snake_case en un mismo objeto del frontend.
- ❌ Crear endpoints sin decorador de auth (`@Public` o `@AuthRoles`).
- ❌ Commit de `.env` / `.env.local`.
