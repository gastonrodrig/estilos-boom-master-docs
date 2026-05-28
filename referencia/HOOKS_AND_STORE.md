# HOOKS_AND_STORE.md

> Triángulo central del frontend: **Store (Redux) ↔ Hook ↔ Vista**.
> La vista nunca habla con la API. Habla con el hook. El hook habla con la API y con el store.

---

## 1. Flujo conceptual

```
   Vista (.tsx)                Hook                       Store (slice)
 ──────────────         ────────────────────         ──────────────────────
   useXxxStore()  ──►   dispatch(action)      ──►    reducer actualiza state
                        clientApi.get/post/…
                        mapper(formValues)
                        dispatch(setXxx(data)) ◄──   state vuelve a la vista
```

Reglas:
- **Vista**: solo consume `loading`, `data` y funciones del hook. Cero `fetch`/`axios`.
- **Hook**: orquesta. Llama API, aplica mappers, dispara `setLoading` / `setData` / `stopLoading`.
- **Slice**: define `initialState`, `reducers` y `actions`. No conoce la API.

---

## 2. `src/store/`

```
store/
├─ auth/
│   ├─ auth-slice.ts
│   └─ index.ts
├─ cart/
│   ├─ cart-slice.ts
│   └─ index.ts
├─ category/
│   ├─ category-slice.ts
│   └─ index.ts
├─ client/
│   ├─ client-company-slice.ts
│   ├─ client-person-slice.ts
│   ├─ client-profile-slice.ts
│   └─ index.ts
├─ product/
│   ├─ product-slice.ts
│   └─ index.ts
├─ production/
│   ├─ workshop-slice.ts
│   └─ index.ts
├─ hooks/
│   └─ index.ts         ← `useAppDispatch`, `useAppSelector` tipados
├─ store.ts             ← configureStore({ reducer: { … } })
└─ index.ts
```

### Patrón de un slice (`<modulo>-slice.ts`)

```ts
import { createSlice, PayloadAction } from "@reduxjs/toolkit";

interface ClientProfileState {
  loading: boolean;
  photoURL: string | null;
}

const initialState: ClientProfileState = {
  loading: false,
  photoURL: null,
};

export const clientProfileSlice = createSlice({
  name: "clientProfile",
  initialState,
  reducers: {
    setLoading(state, action: PayloadAction<boolean>) {
      state.loading = action.payload;
    },
    setPhotoURL(state, action: PayloadAction<string | null>) {
      state.photoURL = action.payload;
    },
  },
});

export const { setLoading, setPhotoURL } = clientProfileSlice.actions;
```

### Ensamblado en `store.ts`

```ts
import { configureStore } from "@reduxjs/toolkit";
import { clientProfileSlice } from "./client";

export const store = configureStore({
  reducer: {
    clientProfile: clientProfileSlice.reducer,
    // …el resto de slices
  },
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

---

## 3. `src/hooks/`

Convención de archivo: `use-<modulo>-store.ts` dentro de `hooks/<modulo>/`.

```
hooks/
├─ auth/use-auth-store.ts
├─ cart/use-cart-store.ts
├─ category/use-category-store.ts
├─ client/use-client-company-store.ts
├─ client/use-client-person-store.ts
├─ extra/use-screen-sizes.ts
├─ product/use-product-store.ts
├─ production/use-production-store.ts
└─ user/use-user-store.ts
```

### Patrón de un hook (thunk + mapper + API)

```ts
"use client";

import { useAppDispatch, useAppSelector } from "@store";
import { setLoading, setPhotoURL } from "@store/client/client-profile-slice";
import { clientApi } from "@api";
import { getAuthConfig } from "@utils";
import { getFirebaseAuthToken } from "@helpers";
import { updateClientDataToApi } from "@models";

export const useClientProfileStore = () => {
  const dispatch = useAppDispatch();
  const { loading, photoURL } = useAppSelector((s) => s.clientProfile);

  const startUploadPhoto = async (uid: string, file: File): Promise<boolean> => {
    dispatch(setLoading(true));
    try {
      const token = await getFirebaseAuthToken();
      const formData = new FormData();
      formData.append("file", file);

      const { data } = await clientApi.patch(
        `/upload-photo/${uid}`,
        formData,
        getAuthConfig({ token }),
      );

      dispatch(setPhotoURL(data.profile_picture));
      return true;
    } catch {
      return false;
    } finally {
      dispatch(setLoading(false));
    }
  };

  return { loading, photoURL, startUploadPhoto };
};
```

Pasos típicos dentro de un hook:
1. Tomar `dispatch` y leer estado con `useAppSelector`.
2. `dispatch(setLoading(true))`.
3. Conseguir token de Firebase si el endpoint lo pide.
4. Aplicar el **mapper** (`xxxToApi`) sobre los `formValues`.
5. Llamada con `clientApi`/`authApi`/etc. + `getAuthConfig`.
6. `dispatch(setXxx(data))` con la respuesta.
7. `try/catch/finally` → `setLoading(false)`.

---

## 4. Uso desde la vista

```tsx
"use client";
import { useClientProfileStore } from "@hooks";

export default function ClientProfileMiniView() {
  const { loading, photoURL, startUploadPhoto } = useClientProfileStore();

  return (
    <div>
      <h3>Perfil</h3>
      <p>Foto actual: {photoURL ?? "Sin foto"}</p>
      <button onClick={() => /* …open file picker… */ undefined} disabled={loading}>
        {loading ? "Subiendo..." : "Subir foto"}
      </button>
    </div>
  );
}
```

La vista **no** importa `clientApi` ni `dispatch` directamente. Solo el hook.

---

## 5. Checklist para agregar un módulo nuevo

1. Crear `store/<modulo>/<modulo>-slice.ts` con `initialState`, `reducers`, `actions`.
2. Crear `store/<modulo>/index.ts` re-exportando.
3. Registrar el reducer en `store/store.ts`.
4. Crear `hooks/<modulo>/use-<modulo>-store.ts`.
5. Crear `core/models/<modulo>/<modulo>.models.ts` (+ `*.mappers.ts` si hay payloads).
6. Crear `api/<modulo>/<modulo>-api.ts` con la instancia Axios.
7. Consumir desde una vista en `app/...` mediante el hook.

> Ver también [`MODELS_AND_MAPPERS.md`](MODELS_AND_MAPPERS.md) y el skill [`SKILL_NUEVO_SLICE_HOOK.md`](../skills/SKILL_NUEVO_SLICE_HOOK.md).
