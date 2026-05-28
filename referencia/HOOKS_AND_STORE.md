# HOOKS_AND_STORE.md

> Triangulo central del frontend: Store (Redux) -> Hook -> Vista.
> La vista consume hooks; el hook orquesta API, mapper y store.

---

## 1. Flujo conceptual

```text
Vista (.tsx)
  -> useXxxStore()
    -> API / mapper / dispatch
      -> slice actualiza estado
        -> vista re-renderiza
```

Reglas:
- La vista no llama Axios directamente si ya existe un hook del modulo.
- El hook contiene la orquestacion asincrona.
- El slice contiene estado y reducers, no llamadas HTTP.
- Los mappers viven en `core/models`.

---

## 2. `src/store/`

```text
store/
├─ auth/auth-slice.ts
├─ cart/cart-slice.ts
├─ category/category-slice.ts
├─ client/
│  ├─ client-company-slice.ts
│  ├─ client-person-slice.ts
│  └─ client-profile-slice.ts
├─ extra/
│  ├─ checkout-slice.ts
│  └─ mock-cart-slice.ts
├─ hooks/index.ts
├─ management/management-slice.ts
├─ product/product-slice.ts
├─ production/production-slice.ts
├─ storehouse/storehouse-slice.ts
├─ supplie/supplie-slice.ts
├─ store.ts
└─ index.ts
```

Reducers registrados en `store/store.ts`:

| Key Redux | Slice / reducer |
|---|---|
| `auth` | `authSlice.reducer` |
| `clientCompany` | `clientCompanySlice.reducer` |
| `clientPerson` | `clientPersonSlice.reducer` |
| `clientProfile` | `clientProfileSlice.reducer` |
| `product` | `productSlice.reducer` |
| `category` | `categorySlice.reducer` |
| `cart` | `cartSlice.reducer` |
| `storehouse` | `storehouseSlice.reducer` |
| `checkout` | `checkoutReducer` |
| `mockCart` | `mockCartReducer` |
| `management` | `managementSlice.reducer` |
| `supply` | `supplySlice.reducer` |
| `production` | `productionSlice.reducer` |

`store/hooks/index.ts` expone `useAppDispatch` y `useAppSelector`.

---

## 3. `src/hooks/`

```text
hooks/
├─ auth/use-auth-store.ts
├─ cart/use-cart-store.ts
├─ category/use-category-store.ts
├─ client/use-client-company-store.ts
├─ client/use-client-person-store.ts
├─ extra/use-checkout-store.ts
├─ extra/use-screen-sizes.ts
├─ product/use-product-store.ts
├─ production/use-production-store.ts
├─ storehouse/use-storehouse-store.ts
├─ supplie/use-supplie-store.ts
└─ user/
   ├─ use-management-store.ts
   └─ use-user-store.ts
```

`hooks/index.ts` re-exporta: `user`, `auth`, `client`, `extra`, `cart`, `product`, `storehouse`, `category`, `supplie`, `production`.

---

## 4. Patron de slice

```ts
import { createSlice, PayloadAction } from "@reduxjs/toolkit";

interface ExampleState {
  loading: boolean;
}

const initialState: ExampleState = {
  loading: false,
};

export const exampleSlice = createSlice({
  name: "example",
  initialState,
  reducers: {
    setLoading(state, action: PayloadAction<boolean>) {
      state.loading = action.payload;
    },
  },
});

export const { setLoading } = exampleSlice.actions;
```

---

## 5. Patron de hook

```ts
"use client";

import { useAppDispatch, useAppSelector } from "@store";
import { getAuthConfig } from "@utils";
import { getFirebaseAuthToken } from "@helpers";
import { productApi } from "@api";

export const useProductStore = () => {
  const dispatch = useAppDispatch();
  const state = useAppSelector((s) => s.product);

  const startLoadProducts = async () => {
    try {
      const token = await getFirebaseAuthToken();
      const { data } = await productApi.get("/", getAuthConfig({ token }));
      return data;
    } finally {
      // limpiar loading si el slice lo maneja
    }
  };

  return { ...state, startLoadProducts };
};
```

Pasos comunes:
1. Leer estado con `useAppSelector`.
2. Obtener `dispatch`.
3. Setear loading si aplica.
4. Obtener token si el endpoint lo requiere.
5. Mapear datos con `xxxToApi` / `xxxFromApi`.
6. Llamar la instancia Axios del modulo.
7. Actualizar slice y limpiar loading en `finally`.

---

## 6. Checklist para agregar modulo frontend

1. Revisar si ya existe API/hook/store/model para ese dominio.
2. Crear o extender `api/<modulo>/<modulo>-api.ts`.
3. Crear modelos/mappers en `core/models/<modulo>/`.
4. Crear slice en `store/<modulo>/` y exportarlo.
5. Registrar reducer en `store/store.ts`.
6. Crear hook en `hooks/<modulo>/` y exportarlo en `hooks/index.ts`.
7. Consumir desde `app/...` mediante el hook.

Ver tambien [`MODELS_AND_MAPPERS.md`](MODELS_AND_MAPPERS.md).
