# 01 · Analizar el pedido (feat / change / fix)

> **Trigger**: Gastón dijo `GO` después del paso 00 + envió tipo de tarea + descripción + (opcional) imágenes + ruta del archivo.
> **Salida**: carpeta `sesiones/<YYYY-MM-DD>-<slug>/` con `APP_MANIFEST.md`, `FLOWS.md`, `DISEÑO.md` (si hay imágenes) y `RESUMEN.md` arrancado.

---

## Tipos de tarea

| Tipo | Significado | Implica |
|---|---|---|
| **feat** | Funcionalidad **nueva** | Probablemente toca backend + front. Vista nueva en App Router. |
| **change** | Cambio/ajuste sobre algo **ya hecho** | Tocar archivos existentes. Reutilizar endpoint y/o slice. |
| **fix** | Corrección de un **bug** existente | Investigar primero el comportamiento actual antes de modificar. |

Para `change` y `fix` el paso 02 (buscar endpoint existente) es **especialmente importante**: lo más probable es que no se cree nada nuevo en el back y se trabaje solo en el front.

---

## Inputs esperados de Gastón

1. **Tipo**: `feat` / `change` / `fix`.
2. **Descripción** de qué hay que hacer / cambiar / corregir.
3. **Hasta 5 imágenes** (opcional). Dos categorías posibles, **pueden mezclarse**:
   - 🎨 **Figma / diseño**: pantalla objetivo (típico de `feat` o `change` visual).
   - ✏️ **Anotadas**: capturas del proyecto actual con marcas (flechas, círculos, notas) señalando qué hay que tocar (típico de `change` y `fix`).
4. **Ruta del archivo en App Router** (ej. `src/app/admin/wishlist/page.tsx`):
   - Para `feat`: ruta **destino** donde va a vivir la nueva vista.
   - Para `change` / `fix`: ruta del archivo **existente** que hay que tocar.

Si falta algo crítico (especialmente la ruta), la IA **pregunta antes** de generar artefactos.

---

## Qué hace la IA

### 1. Crear la carpeta de la tarea

```bash
mkdir -p eb-master-docs/sesiones/<YYYY-MM-DD>-<tipo>-<slug>/
```

Slug en kebab-case + prefijo del tipo. Ejemplos:
- `2026-05-27-feat-wishlist`
- `2026-05-27-change-checkout-stepper`
- `2026-05-27-fix-login-redirect`

### 2. Si hay imágenes → guardarlas y describirlas en `DISEÑO.md`

```
sesiones/<fecha>-<tipo>-<slug>/img/
  ├─ 01-figma-pantalla.png      ← prefijar "figma-" si es diseño
  ├─ 02-anotada-error-modal.png ← prefijar "anotada-" si tiene marcas
  └─ ...
```

`DISEÑO.md`:

```markdown
# DISEÑO — <Nombre>

## Imágenes de referencia

### 🎨 Figma / diseño objetivo
1. ![](img/01-figma-pantalla.png) — <…>
   - Estructura visible: <header / lista / CTA / …>
   - Estados representados: <vacío / cargado / error / …>

### ✏️ Anotadas (qué cambiar en lo existente)
2. ![](img/02-anotada-error-modal.png) — <…>
   - 🔴 Flecha 1 → "Cambiar texto del botón a 'Confirmar pago'".
   - 🔴 Círculo 2 → "Quitar este campo del formulario".
   - 🔴 Nota 3 → "Acá debería abrirse el modal X".

## Estado actual vs deseado (solo para change/fix)

| Elemento | Hoy | Debería |
|---|---|---|
| Botón "Pagar" | Texto "Pagar ahora" | Texto "Confirmar pago" |
| Campo "Apellido2" | Visible | Oculto |
| Acción del CTA | navega a /home | abre modal X |

## Componentes ya existentes a reutilizar
- atoms: <…>
- molecules: <…>
- organisms: <…>

## Componentes nuevos a crear (solo feat o change importante)
- atoms: <…>
- molecules: <…>
- organisms: <…>

## Tokens visuales detectados (si aplica)
- Colores / tipografías / spacing.
```

> Si no hay imágenes, omitir `DISEÑO.md` y dejar en `RESUMEN.md`: "sin material visual; cambios inferidos de la descripción".

### 3. Generar `APP_MANIFEST.md`

```markdown
# APP_MANIFEST — <Nombre>

- **Tipo**: feat | change | fix
- **Objetivo**: <una línea>
- **Ruta App Router**: `src/app/<rol>/<segmento>/page.tsx`
- **URL final**: `/<rol>/<segmento>`
- **Actor / rol**: admin | client | public

- **Estado actual** (solo change/fix):
  <Resumen de cómo se comporta hoy lo que hay que tocar>
- **Estado deseado**:
  <Cómo debería quedar>

- **Módulos backend impactados**: <…> | ninguno
- **Módulos frontend impactados**: <store/hooks/api/components>
- **Archivos existentes a modificar**:
  - `eb-front/src/...` (qué cambia)
  - `eb-back/src/...` (qué cambia)
- **Archivos nuevos a crear**:
  - <…>
- **Dependencias externas**: <Firebase Storage / Mercado Pago / Twilio / …>
- **Decisiones clave**: <…>
- **Fuera de alcance**: <…>
```

### 4. Generar `FLOWS.md`

Para `feat`: solo el flujo objetivo.
Para `change` / `fix`: **dos flujos en paralelo** (actual vs deseado).

```markdown
# FLOWS — <Nombre>

## Flujo actual (solo change/fix)
1. <paso a paso de cómo funciona hoy lo que está mal o se va a cambiar>

## Flujo deseado
1. Usuario entra a `<URL>`.
2. Vista `<archivo>.tsx` invoca `use<Modulo>Store().<accion>(input)`.
3. Hook:
   - dispatch(setLoading(true))
   - mapper IN: `<recurso>ToApi(input)`
   - `<modulo>Api.<verbo>(<ruta>, payload, getAuthConfig({ token }))`
   - mapper OUT: `<recurso>FromApi(data)`
   - dispatch(setData(...))
4. Backend `<X>Controller.<accion>` → `<X>Service.<accion>` → Mongo.
5. UI refresca con el nuevo estado.

## Flujos alternativos / errores
- Validación RHF inválida → no se llama a la API.
- 401/403 → redirigir / mostrar mensaje.
- 500 → toast de error, `loading` vuelve a false.

## Hipótesis del bug (solo fix)
- <Por qué creemos que pasa lo que pasa, antes de tocar código>
```

### 5. Crear `RESUMEN.md`

```markdown
# Resumen de la tarea: <Nombre>
**Tipo**: feat | change | fix

## Paso 00 · Leer el master-docs
- **Estado**: hecho
- (copiar resumen del paso 00)

## Paso 01 · Analizar el pedido
- **Estado**: hecho
- **Tipo de tarea**: feat | change | fix
- **Archivos creados**:
  - `sesiones/<…>/APP_MANIFEST.md`
  - `sesiones/<…>/FLOWS.md`
  - `sesiones/<…>/DISEÑO.md` (si aplicó)
  - `sesiones/<…>/img/*.png` (si aplicó)
- **Ruta App Router**: `<…>`
- **Imágenes recibidas**: <N Figma · M anotadas · 0 si no hay>
- **Decisiones**: <…>
- **Próximo paso**: 02 — esperando GO de Gastón.
```

### 6. Cerrar el paso en el chat

```
✅ Paso 01 completado.

🏷️  Tipo: <feat | change | fix>
📄 Artefactos: APP_MANIFEST.md, FLOWS.md, DISEÑO.md (<N> imágenes: <X Figma · Y anotadas>)

🛣️  Ruta App Router: src/app/<rol>/<segmento>/page.tsx
🌐 URL final: /<rol>/<segmento>

<Para change/fix:>
🔍 Estado actual: <resumen 1 línea>
🎯 Estado deseado: <resumen 1 línea>

Revisalos y decime GO para avanzar al paso 02 (buscar endpoint existente),
o pedime ajustes y los aplico.
```

---

## Reglas

- ✅ Si Gastón no especificó tipo, **inferirlo** de la descripción y dejarlo explícito en el resumen para que confirme.
- ✅ Si Gastón no dio la ruta del App Router → preguntarla antes de generar artefactos.
- ✅ Para `change` y `fix`: **leer primero el archivo existente** (paso interno antes de armar el `FLOWS.md`), para describir bien el estado actual.
- ✅ Si las imágenes muestran componentes que ya existen → listarlos como "a reutilizar" en `DISEÑO.md`.
- ✅ Para `fix`: incluir hipótesis del bug en `FLOWS.md`, no asumir la causa.
- ❌ No avanzar al paso 02 sin `GO`.
- ❌ No inventar campos/endpoints que no estén en la descripción, las imágenes o el código existente — preguntar.
