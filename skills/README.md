# Skills · Workflow numerado con confirmación por paso

> Estos skills se ejecutan **en orden secuencial** del `00` al `09`. **La IA no avanza al siguiente paso sin un `GO` explícito de Gastón.**
>
> Cada paso produce un **resumen** que se anexa a `sesiones/<YYYY-MM-DD>-<slug>/RESUMEN.md`.

---

## Cómo arranca una conversación

1. Gastón dice algo como: **"lee el master-docs"** / **"lee el kit"**.
2. La IA ejecuta el **paso 00** (lee toda la documentación + hace inventario del repo).
3. La IA contesta con su resumen del paso 00 y **espera**.
4. Gastón dice **"GO"** + manda:
   - **Tipo de tarea**: `feat` (nueva) · `change` (modificar algo existente) · `fix` (bug).
   - **Descripción** de qué hay que hacer / cambiar / corregir.
   - Hasta **5 imágenes** opcionales:
     - 🎨 **Figma** → diseño objetivo (típico de `feat` o `change` visual).
     - ✏️ **Anotadas** → capturas del proyecto actual con marcas señalando qué cambiar (típico de `change` y `fix`).
   - **Ruta del archivo en App Router** (ej. `src/app/admin/wishlist/page.tsx`):
     - Para `feat`: ruta destino donde vivirá la nueva vista.
     - Para `change` / `fix`: ruta del archivo existente a tocar.
5. La IA ejecuta el **paso 01**, devuelve resumen, **espera GO**.
6. Y así hasta el paso 09.

> Si Gastón no dice "GO" sino que pide ajustes, la IA **modifica el paso actual** y vuelve a esperar GO. Nunca avanza por su cuenta.

---

## Orden de ejecución

| # | Paso | Cuándo se ejecuta | Salida |
|---|---|---|---|
| 00 | `00_leer_master_docs.md` | Siempre al inicio | Resumen del contexto + inventario |
| 01 | `01_analizar_pedido.md` | Tras `GO` del 00 + descripción + imágenes + ruta | `APP_MANIFEST.md` + `FLOWS.md` |
| 02 | `02_buscar_endpoint_existente.md` | Tras `GO` del 01 | Decisión: reutilizar / extender / crear |
| 03 | `03_crear_endpoint_backend.md` | Solo si 02 → "crear / extender" | Endpoint en `eb-back` |
| 04 | `04_probar_endpoint_swagger.md` | Solo si se tocó backend | Confirmación de respuestas |
| 05 | `05_modelar_frontend.md` | Tras `GO` del paso anterior | Models + mappers + Axios instance |
| 06 | `06_slice_y_hook.md` | Tras `GO` | Slice + hook + reducer registrado |
| 07 | `07_componente_y_formulario.md` | Tras `GO` | Vista en App Router + componentes |
| 08 | `08_levantar_local.md` | Tras `GO` | Front y back corriendo, pruebas manuales |
| 09 | `09_validar_y_resumir.md` | Tras `GO` | Checklist + entrada en `INDEX.md` |

---

## Regla del resumen por paso

Al terminar **cada paso**, la IA anexa al archivo `sesiones/<YYYY-MM-DD>-<slug>/RESUMEN.md`:

```markdown
## Paso NN · <Nombre del paso>
- **Estado**: hecho | saltado
- **Qué se hizo**: <…>
- **Archivos tocados**: <…>
- **Decisiones**: <…>
- **Próximo paso**: NN+1 — esperando GO de Gastón
```

Y le **muestra el resumen en chat** terminando con:

```
✅ Paso NN completado. Esperando GO para continuar con el paso NN+1.
```

---

## Reglas globales

- 🔴 **Regla de los índices** (obligatoria, sin excepción):
  Cada vez que en una sesión se **crea / modifica / elimina** un endpoint en `eb-back` o un schema/colección en Mongo, hay que **actualizar inmediatamente**:
    - `referencia/ENDPOINTS.md` (si tocó endpoints).
    - `referencia/DATA_MODEL.md` (si tocó schemas).
  El paso 09 lo verifica; si no se hizo, no se cierra la sesión. Estos índices son lo que la IA consulta primero en el paso 02 de la próxima sesión — si quedan desactualizados, todo el flujo siguiente parte de datos falsos.

- ✅ Nunca avanzar al siguiente paso sin `GO` explícito.
- ✅ Si Gastón pide ajustes en lugar de `GO`, modificar el paso actual y volver a esperar.
- ✅ Todo snippet de código que se escriba en archivos del repo lleva **comentarios** explicando qué hace cada bloque.
- ✅ El paso 02 (buscar endpoint existente) **nunca** se salta: reutilizar es la opción por defecto.
- ✅ Si el paso 02 confirma que el endpoint ya existe tal cual → marcar 03 y 04 como "no aplica" en el resumen y saltar al 05 (con un solo `GO`).
- ❌ Nunca crear endpoints duplicados.
- ❌ Nunca dejar `@Public()` "temporal" del paso 04 colgado en mergeo.
