# 05 · Modelar el frontend (models + mappers + Axios instance)

> **Trigger**: terminó el lado backend (o se confirmó que ya existía).
> **Salida**: tipos, mappers y la instancia Axios del módulo en el frontend.

---

## 1. Crear modelos — `core/models/<x>/<x>.models.ts`

```ts
// core/models/<x>/<x>.models.ts
import { <SomeEnum> } from "@enums";

// Forma del recurso TAL COMO LO USA EL FRONTEND (camelCase)
export interface <X> {
  id: string;
  name: string;
  createdAt: string;
}

// Forma del recurso TAL COMO LO DEVUELVE/RECIBE LA API (snake_case)
export interface <X>Api {
  id: string;
  name: string;
  created_at: string;
}

// Forma del input que llega desde un formulario en el frontend
export interface <X>FormValues {
  name: string;
}

// Forma del payload que se envía al endpoint (snake_case)
export interface <X>Payload {
  name: string;
}
```

## 2. Crear mappers — `core/models/<x>/<x>.mappers.ts`

```ts
// core/models/<x>/<x>.mappers.ts
import { <X>, <X>Api, <X>FormValues, <X>Payload } from "./";

// API → Frontend (snake → camel)
// Se usa después de cualquier GET/POST/PATCH que devuelva el recurso
export const <x>FromApi = (raw: <X>Api): <X> => ({
  id: raw.id,
  name: raw.name,
  createdAt: raw.created_at,
});

// Frontend → API (camel → snake)
// Se usa antes de cualquier POST/PATCH/PUT que envíe el recurso
export const <x>ToApi = (form: <X>FormValues): <X>Payload => ({
  name: form.name,
});
```

## 3. Re-exportar — `core/models/<x>/index.ts`

```ts
// core/models/<x>/index.ts
// Permite importar todo con: import { ... } from "@models";
export * from "./<x>.models";
export * from "./<x>.mappers";
```

## 4. Crear instancia Axios — `api/<x>/<x>-api.ts`

```ts
// api/<x>/<x>-api.ts
import axios from "axios";
import { serverEnv } from "@config-server";

// Una instancia por módulo. baseURL apunta al recurso del backend.
// Todos los métodos del módulo cuelgan de ./, ./:id, ./acciones, etc.
export const <x>Api = axios.create({
  baseURL: `${serverEnv.BASE_URL}/<x>s`,
});
```

## 5. Re-exportar — `api/<x>/index.ts` y `api/index.ts`

```ts
// api/<x>/index.ts
export * from "./<x>-api";
```

```ts
// api/index.ts (agregar la línea)
export * from "./<x>";
```

---

## Reglas

- ✅ Si la API ya devuelve **exactamente** el shape que necesita el frontend (cosa rara), igual definir el mapper aunque sea una función identidad — facilita futuros cambios.
- ✅ Si hay enums compartidos, importarlos desde `@enums`, **no re-definirlos**.
- ❌ Nunca usar `any` en `<X>Api` ni en la respuesta del backend.
- ❌ Nunca importar `axios` directo desde un hook/vista; siempre la instancia `<x>Api`.

---

## Resumen a anexar

```markdown
## Paso 05 · Modelar el frontend
- **Estado**: hecho
- **Archivos creados**:
  - `eb-front/src/core/models/<x>/<x>.models.ts`
  - `eb-front/src/core/models/<x>/<x>.mappers.ts`
  - `eb-front/src/core/models/<x>/index.ts`
  - `eb-front/src/api/<x>/<x>-api.ts`
  - `eb-front/src/api/<x>/index.ts`
  - `eb-front/src/api/index.ts` (re-export añadido)
- **Tipos exportados**: `<X>`, `<X>Api`, `<X>FormValues`, `<X>Payload`
- **Mappers exportados**: `<x>FromApi`, `<x>ToApi`
- **Próximo paso**: 06 — esperando GO de Gastón.
```

### Cerrar el paso en el chat

```
✅ Paso 05 completado.

🧬 Tipos: <X>, <X>Api, <X>FormValues, <X>Payload
🔁 Mappers: <x>FromApi, <x>ToApi
📡 Axios instance: <x>Api

Decime GO para avanzar al paso 06 (slice + hook).
```
