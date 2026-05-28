# MODELS_AND_MAPPERS.md

> Ubicación: **`eb-front/src/core/models/<modulo>/`**.
> Misión: que el frontend (camelCase) y el backend (snake_case) hablen sin pisarse.

---

## 1. Estructura por módulo

```
core/models/
├─ auth/
│   ├─ auth.models.ts
│   └─ index.ts
├─ cart/
│   ├─ cart.model.ts
│   └─ index.ts
├─ category/
│   ├─ category.mappers.ts
│   ├─ category.model.ts
│   └─ index.ts
├─ client/
│   ├─ client.mappers.ts
│   ├─ client.models.ts
│   └─ index.ts
├─ error/
│   ├─ error.models.ts
│   └─ index.ts
├─ product/
│   ├─ product.mappers.ts
│   ├─ product.model.ts
│   └─ index.ts
└─ index.ts
```

> Naming: archivo de modelos puede ser `*.model.ts` o `*.models.ts` (ambos conviven). Mappers siempre `*.mappers.ts`.

---

## 2. Models — qué definen

Tipan los datos en todas las capas:

| Tipo de modelo | Para qué |
|---|---|
| **Slice models** | Forma del estado global (`AuthState`, `ClientProfileState`). |
| **Payload models** | Tipan `PayloadAction<T>` (lo que viaja entre actions/reducers). |
| **Vista / Hook models** | Forma de `formValues`, props internas de hooks (`LoginFormValues`, `ExtraInformationValues`). |

Ejemplo (`client.models.ts`):

```ts
import { ClientType, DocumentType } from "@enums";

export interface ExtraInformationValues {
  firstName?: string;
  lastName?: string;
  companyName?: string;
  contactName?: string;
  phone: string;
  documentType: DocumentType;
  documentNumber: string;
  clientType: ClientType;
}

export interface UpdateClientDataModelInput {
  client_type: ClientType;
  first_name: string | null;
  last_name: string | null;
  company_name: string | null;
  contact_name: string | null;
  phone: string;
  document_type: DocumentType;
  document_number: string;
}
```

---

## 3. Mappers — qué hacen

Funciones puras que **transforman datos entre capas**. Dos trabajos típicos:

1. Adaptar estructura (anidados, defaults, normalizaciones).
2. Convertir `camelCase ↔ snake_case`.

Ejemplo (`client.mappers.ts`):

```ts
import { ClientType, DocumentType } from "@enums";
import { ExtraInformationValues, UpdateClientDataModelInput } from "./";

export const updateClientDataToApi = (
  data: ExtraInformationValues,
): UpdateClientDataModelInput => ({
  client_type: data.clientType as ClientType,
  first_name: data.firstName ?? null,
  last_name: data.lastName ?? null,
  company_name: data.companyName ?? null,
  contact_name: data.contactName ?? null,
  phone: data.phone,
  document_type: data.documentType as DocumentType,
  document_number: data.documentNumber,
});
```

Convención de nombres:
- `xxxToApi` → frontend → backend (camelCase → snake_case).
- `xxxFromApi` → backend → frontend (snake_case → camelCase).

---

## 4. Envío de archivos (FormData)

> **Importante**: cuando hay archivos, el "mapper" no devuelve JSON sino un `FormData`.

```ts
export const uploadPhotoToApi = (file: File): FormData => {
  const formData = new FormData();
  formData.append("file", file);
  return formData;
};
```

Y en el hook se manda con `clientApi.patch(url, formData, getAuthConfig({ token }))`.

---

## 5. Reglas rápidas

- ✅ Frontend: **camelCase** en variables, props, state, formValues.
- ✅ API/backend/DB: **snake_case** (columnas Mongo y payloads HTTP).
- ✅ Toda traducción ocurre en un **mapper**. Nunca dispersa por el hook ni en la vista.
- ✅ Tipos de enum (`ClientType`, `DocumentType`, …) viven en `core/enums/` y se importan desde `@enums`.
- ❌ Nunca tipar como `any` en hooks (especialmente lo que vuelve de la API → tiparlo con un modelo).
