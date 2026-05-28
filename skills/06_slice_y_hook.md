# 06 · Slice + Hook (estado + orquestación)

> **Trigger**: el frontend ya tiene models, mappers y la instancia Axios (paso 05).
> **Salida**: slice Redux + hook `useXxxStore` + reducer registrado en `store.ts`.

---

## 1. Slice — `store/<x>/<x>-slice.ts`

```ts
// store/<x>/<x>-slice.ts
import { createSlice, PayloadAction } from "@reduxjs/toolkit";
import { <X> } from "@models";

// Forma del estado global de este módulo
interface <X>State {
  loading: boolean;          // true mientras hay una request en vuelo
  items: <X>[];              // lista (si aplica)
  selected: <X> | null;      // detalle seleccionado (si aplica)
}

// Valores iniciales — usados al hidratar el store en bootstrap
const initialState: <X>State = {
  loading: false,
  items: [],
  selected: null,
};

export const <x>Slice = createSlice({
  name: "<x>",
  initialState,
  reducers: {
    // Cambia el flag de carga (lo dispara el hook arriba y abajo de cada request)
    setLoading(state, action: PayloadAction<boolean>) {
      state.loading = action.payload;
    },
    // Reemplaza la lista entera (típico tras un GET)
    setItems(state, action: PayloadAction<<X>[]>) {
      state.items = action.payload;
    },
    // Selecciona/limpia el detalle
    setSelected(state, action: PayloadAction<<X> | null>) {
      state.selected = action.payload;
    },
    // Agrega un item nuevo a la lista (típico tras un POST exitoso)
    appendItem(state, action: PayloadAction<<X>>) {
      state.items.push(action.payload);
    },
  },
});

// Re-export ergonómico para usar desde el hook
export const { setLoading, setItems, setSelected, appendItem } = <x>Slice.actions;
```

## 2. Re-export — `store/<x>/index.ts`

```ts
// store/<x>/index.ts
export * from "./<x>-slice";
```

## 3. Registrar reducer — `store/store.ts`

```ts
// store/store.ts (snippet)
import { <x>Slice } from "./<x>";

export const store = configureStore({
  reducer: {
    // …otros slices
    <x>: <x>Slice.reducer, // ← nuevo
  },
});
```

## 4. Hook — `hooks/<x>/use-<x>-store.ts`

```ts
// hooks/<x>/use-<x>-store.ts
"use client";

import { useAppDispatch, useAppSelector } from "@store";
import { setLoading, setItems, appendItem } from "@store/<x>/<x>-slice";
import { <x>Api } from "@api";
import { getAuthConfig } from "@utils";
import { getFirebaseAuthToken } from "@helpers";
import { <x>FromApi, <x>ToApi, <X>Api, <X>FormValues } from "@models";

// Hook único que la vista consume. Encapsula:
//  - lectura del estado global
//  - llamadas a la API (con token y mappers)
//  - dispatches al slice
export const use<X>Store = () => {
  const dispatch = useAppDispatch();
  const { loading, items, selected } = useAppSelector((s) => s.<x>);

  // GET /<x>s → llena la lista
  const startFetchAll = async (): Promise<boolean> => {
    dispatch(setLoading(true));
    try {
      const token = await getFirebaseAuthToken(); // omitir si el endpoint es @Public
      const { data } = await <x>Api.get<<X>Api[]>("/", getAuthConfig({ token }));
      // Mapper OUT: snake_case → camelCase antes de meterlo al store
      dispatch(setItems(data.map(<x>FromApi)));
      return true;
    } catch {
      return false;
    } finally {
      dispatch(setLoading(false));
    }
  };

  // POST /<x>s → crea y agrega a la lista
  const startCreate = async (form: <X>FormValues): Promise<boolean> => {
    dispatch(setLoading(true));
    try {
      const token = await getFirebaseAuthToken();
      // Mapper IN: camelCase del form → snake_case del payload
      const payload = <x>ToApi(form);
      const { data } = await <x>Api.post<<X>Api>("/", payload, getAuthConfig({ token }));
      dispatch(appendItem(<x>FromApi(data)));
      return true;
    } catch {
      return false;
    } finally {
      dispatch(setLoading(false));
    }
  };

  return { loading, items, selected, startFetchAll, startCreate };
};
```

## 5. Re-export del hook — `hooks/<x>/index.ts`

```ts
// hooks/<x>/index.ts
export * from "./use-<x>-store";
```

Y agregar la línea en `hooks/index.ts`:

```ts
// hooks/index.ts (agregar)
export * from "./<x>";
```

---

## Reglas

- ✅ `try / catch / finally`: el `finally` siempre setea `loading=false`.
- ✅ El hook **siempre** usa los mappers (`...FromApi`, `...ToApi`), aunque la API devuelva poco.
- ✅ El hook se ocupa del token; la vista no lo ve.
- ❌ Nada de `useState` para `loading`/`items` — vive en el slice.
- ❌ Nada de `dispatch` desde la vista.

---

## Resumen a anexar

```markdown
## Paso 06 · Slice + Hook
- **Estado**: hecho
- **Archivos creados**:
  - `eb-front/src/store/<x>/<x>-slice.ts`
  - `eb-front/src/store/<x>/index.ts`
  - `eb-front/src/store/store.ts` (reducer registrado)
  - `eb-front/src/hooks/<x>/use-<x>-store.ts`
  - `eb-front/src/hooks/<x>/index.ts`
  - `eb-front/src/hooks/index.ts` (re-export añadido)
- **Acciones expuestas**: `startFetchAll`, `startCreate`, …
- **Próximo paso**: 07 — esperando GO de Gastón.
```

### Cerrar el paso en el chat

```
✅ Paso 06 completado.

🧠 Slice: <x>Slice (registrado en store.ts)
🪝 Hook: use<X>Store → { loading, items, selected, startFetchAll, startCreate, … }

Decime GO para avanzar al paso 07 (componente + formulario).
```
