# 07 · Componente + Formulario (UI)

> **Trigger**: el hook del paso 06 está listo.
> **Salida**: la vista en `app/<rol>/...` y los átomos/moléculas/organismos que falten.

---

## 1. Decidir dónde va la vista

| Rol | Carpeta |
|---|---|
| Público | `eb-front/src/app/(public)/<ruta>/page.tsx` |
| Admin | `eb-front/src/app/admin/<ruta>/page.tsx` |
| Cliente | `eb-front/src/app/client/<ruta>/page.tsx` |

## 2. Revisar atoms/molecules/organisms existentes

```bash
ls eb-front/src/components/atoms
ls eb-front/src/components/molecules
ls eb-front/src/components/organisms
```

Reutilizar antes que crear. Si falta algo realmente nuevo:
- Pieza simple → `atoms/`.
- Combinación pequeña → `molecules/`.
- Bloque grande (modal, hero, section completa) → `organisms/`.

## 3. Vista con formulario (patrón canónico)

```tsx
// app/<rol>/<ruta>/page.tsx
"use client";

import { useEffect } from "react";
import { useForm } from "react-hook-form";
import { TextInput, CTA } from "@components/atoms";
import { use<X>Store } from "@hooks";
import { <X>FormValues } from "@models";

export default function <X>Page() {
  // Estado y acciones expuestas por el hook del módulo
  const { loading, items, startFetchAll, startCreate } = use<X>Store();

  // React Hook Form maneja inputs, validaciones y estado submit
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
    reset,
  } = useForm<<X>FormValues>({
    defaultValues: { name: "" },
  });

  // Al montar, traemos la lista una sola vez
  useEffect(() => {
    startFetchAll();
  }, []);

  // El submit solo invoca al hook — toda la lógica vive ahí
  const onSubmit = async (data: <X>FormValues) => {
    const ok = await startCreate(data);
    if (ok) reset();
  };

  return (
    <section className="p-6">
      <h1 className="text-2xl mb-6"><X>s</h1>

      {/* Formulario de alta */}
      <form onSubmit={handleSubmit(onSubmit)} className="mb-8">
        <TextInput
          id="name"
          label="Nombre"
          error={Boolean(errors.name)}
          helperText={errors.name?.message}
          // register inyecta name, ref, onChange/onBlur al input
          {...register("name", {
            required: "El nombre es obligatorio",
            minLength: { value: 2, message: "Mínimo 2 caracteres" },
          })}
          containerClassName="mb-4"
        />

        <CTA type="submit" className="w-full" disabled={isSubmitting}>
          Crear
        </CTA>
      </form>

      {/* Listado */}
      {loading && <p>Cargando…</p>}
      <ul>
        {items.map((item) => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
    </section>
  );
}
```

## 4. Si la funcionalidad incluye **subir archivos**

```tsx
// Dentro de la vista
const onFileChange = (e: React.ChangeEvent<HTMLInputElement>) => {
  const file = e.target.files?.[0];
  // El hook arma el FormData internamente
  if (file) startUpload(file);
};

return (
  <input
    type="file"
    accept="image/*,application/pdf"
    onChange={onFileChange}
    disabled={loading}
  />
);
```

En el hook, el método `startUpload` debe armar `FormData` (no JSON):

```ts
// dentro del hook
const startUpload = async (file: File) => {
  dispatch(setLoading(true));
  try {
    const token = await getFirebaseAuthToken();
    // FormData es la forma estándar de mandar archivos por HTTP
    const fd = new FormData();
    fd.append("file", file); // "file" debe coincidir con FileInterceptor("file") del backend
    const { data } = await <x>Api.patch("/:id/archivo", fd, getAuthConfig({ token }));
    dispatch(setSelected(<x>FromApi(data)));
  } finally {
    dispatch(setLoading(false));
  }
};
```

---

## Reglas

- ✅ La vista **solo** importa hooks y componentes (atoms/molecules/organisms). Nunca `axios`, nunca `dispatch`.
- ✅ `disabled={isSubmitting || loading}` en el botón de submit.
- ✅ Reutilizar `TextInput`, `PasswordInput`, `CTA`, `GoogleButton`, `AuthSplitCard`, etc.
- ✅ Si la pieza nueva no es realmente reutilizable, igual ubicarla bien (atom/molecule/organism) y dejarla limpia.
- ❌ Nada de `useState` para inputs controlados manualmente — `register` hace eso.

---

## Resumen a anexar

```markdown
## Paso 07 · Componente + Formulario
- **Estado**: hecho
- **Archivos creados/modificados**:
  - `eb-front/src/app/<rol>/<ruta>/page.tsx` (vista nueva)
  - `eb-front/src/components/atoms/<nuevo-atom>.tsx` (si aplicó)
  - `eb-front/src/components/molecules/<nueva-molecule>.tsx` (si aplicó)
- **Componentes reutilizados**: `TextInput`, `CTA`, …
- **Próximo paso**: 08 — esperando GO de Gastón.
```

### Cerrar el paso en el chat

```
✅ Paso 07 completado.

🖼️  Vista creada: src/app/<rol>/<ruta>/page.tsx
🧩 Componentes nuevos: <…>
♻️  Componentes reutilizados: <…>

Decime GO para avanzar al paso 08 (levantar local).
```
