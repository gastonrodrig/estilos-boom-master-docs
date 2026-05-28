# MODELS_AND_MAPPERS.md

> Ubicacion: `eb-front/src/core/models/<modulo>/`.
> Mision: tipar datos del frontend y centralizar conversiones entre frontend (camelCase) y API/backend (snake_case).

---

## 1. Estructura actual

```text
core/models/
├─ auth/
│  ├─ auth.models.ts
│  └─ index.ts
├─ cart/
│  ├─ cart.model.ts
│  └─ index.ts
├─ category/
│  ├─ category.mappers.ts
│  ├─ category.model.ts
│  └─ index.ts
├─ checkout/
│  ├─ checkout.models.ts
│  └─ index.ts
├─ client/
│  ├─ client.mappers.ts
│  ├─ client.models.ts
│  └─ index.ts
├─ error/
│  ├─ error.models.ts
│  └─ index.ts
├─ product/
│  ├─ product.mappers.ts
│  ├─ product.model.ts
│  └─ index.ts
├─ storehouse/
│  ├─ storehouse.mappers.ts
│  ├─ storehouse.moduls.ts
│  └─ index.ts
└─ index.ts
```

Notas:
- Conviven `*.model.ts`, `*.models.ts` y el typo historico `storehouse.moduls.ts`.
- `core/models/index.ts` actualmente re-exporta `client`, `auth`, `error`, `product`, `category`, `cart`, `storehouse`.
- `checkout` existe pero no esta re-exportado desde `core/models/index.ts` al momento de esta revision.

---

## 2. Que va en models

Los archivos de modelos definen:

| Tipo | Para que |
|---|---|
| Estado de slice | Forma del estado Redux (`AuthState`, `CartState`, etc.). |
| Payloads | Tipos de actions, requests y responses. |
| Form values | Datos tal como los maneja React Hook Form. |
| View models | Datos ya adaptados para componentes. |

Mantener nombres frontend en camelCase cuando el tipo represente datos internos de UI. Mantener snake_case cuando el tipo represente payload exacto del backend.

---

## 3. Que va en mappers

Los mappers son funciones puras para:

1. Convertir `camelCase` <-> `snake_case`.
2. Normalizar defaults.
3. Armar `FormData`.
4. Adaptar respuestas anidadas a modelos de vista.

Convencion de nombres:
- `xxxToApi` -> frontend a backend.
- `xxxFromApi` -> backend a frontend.
- `xxxToFormData` -> payload multipart.

Ejemplo:

```ts
export const updateClientDataToApi = (data: ExtraInformationValues) => ({
  client_type: data.clientType,
  first_name: data.firstName ?? null,
  last_name: data.lastName ?? null,
  phone: data.phone,
});
```

---

## 4. Modulos sin carpeta de models

Hay dominios con API/hook/store pero sin carpeta propia en `core/models`:

| Dominio | Estado actual |
|---|---|
| `supplier` | Tiene API y pantallas; sin `core/models/supplier`. |
| `workshop` | Tiene API y pantallas; sin `core/models/workshop`. |
| `supplie` | Tiene API/hook/store; sin `core/models/supplie`. |
| `production` | Tiene API/hook/store; sin `core/models/production`. |
| `management/user roles` | Tiene store/hook; usa modelos dispersos o inline. |

Si se toca uno de estos dominios, crear modelos/mappers solo si reduce `any`, duplicacion o conversiones inline.

---

## 5. FormData

Cuando hay archivos, el mapper debe construir `FormData`:

```ts
export const productToFormData = (data: ProductFormValues): FormData => {
  const formData = new FormData();
  formData.append("name", data.name);
  data.files.forEach((file) => formData.append("files", file));
  return formData;
};
```

El hook envia ese `FormData` con la instancia Axios correspondiente.

---

## 6. Reglas rapidas

- Frontend interno: camelCase.
- API/backend/DB: snake_case salvo excepciones ya existentes documentadas en [`DATA_MODEL.md`](DATA_MODEL.md).
- La conversion vive en mappers, no repartida por vistas.
- Evitar `any` en hooks cuando la respuesta sea modelable.
- Antes de crear un modelo nuevo, revisar si ya existe en este archivo y en `core/models/index.ts`.
