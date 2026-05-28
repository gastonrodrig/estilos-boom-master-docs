# 04 · Probar el endpoint en Swagger

> **Trigger**: paso 03 dejó endpoint nuevo o extendido.
> **Si no se tocó backend** → saltar este paso.

---

## 🤖 Modo autónomo (regla principal del paso)

La IA ejecuta este paso **sola**, **sin hacer preguntas a Gastón**.
Ya tiene toda la información que necesita:

- Los endpoints creados/extendidos están en el resumen del **paso 03**.
- El comportamiento esperado está en **`FLOWS.md`** del paso 01.
- Los DTOs y validaciones están en el código que la propia IA acaba de escribir.
- Los schemas y campos están en **`referencia/DATA_MODEL.md`**.

### Qué NO preguntar a Gastón

❌ "¿En qué puerto corre el backend?" → asumir el del `.env` / `main.ts`. Si no se encuentra, default `3000`. Si falla, leer el log de `npm run start:dev`.
❌ "¿Qué payload uso?" → la IA inventa un payload válido a partir del DTO + class-validator + DATA_MODEL.
❌ "¿Querés que pruebe el caso X?" → ejecutar la matriz mínima de casos (ver más abajo), no preguntar cuáles.
❌ "¿Pongo @Public() temporal?" → si el endpoint requiere auth, ponerlo, probar, y quitarlo en la misma corrida.
❌ "¿Te muestro la respuesta completa?" → mostrar siempre el shape y los códigos. No preguntar.
❌ "¿Vacío la DB antes?" → no. Probar contra el estado real. Si la DB está vacía y la respuesta es `[]`, eso es válido y se reporta.

### Cuándo SÍ se puede preguntar (excepciones)

✅ Si el backend **no levanta** por una variable de entorno faltante que la IA no puede inferir → reportar el error y pedir el valor.
✅ Si para probar el happy path se necesita un **dato preexistente en DB** que no se puede generar (ej. un `id_user` real válido) → pedir que Gastón lo cree o lo provea.
✅ Si después de probar la respuesta **difiere significativamente** de lo escrito en `FLOWS.md` y no es obvio cuál es la verdad → pedir confirmación antes de actualizar `FLOWS.md`.

> En todos los demás casos: **probar y reportar**. Si algo falla, la IA explica el error y propone fix; no pregunta antes de probar.

---

## Pasos

### 1. Levantar el backend

```bash
cd eb-back
npm run start:dev
```

### 2. Abrir Swagger

`http://localhost:<PORT>/api` (o la ruta configurada en `main.ts`).

### 3. Truco para probar sin token

Si el endpoint requiere `@ApiBearerAuth('firebase-auth')`, **temporalmente** agregar `@Public()` arriba del decorador de auth para probarlo desde Swagger:

```ts
// SOLO para test local — revertir antes de mergear
@Get()
@Public()
@ApiBearerAuth("firebase-auth")
@AuthRoles(Roles.ADMIN)
findAll() {
  return this.service.findAll();
}
```

> ⚠️ **Quitar `@Public()` antes de avanzar al paso 09.** Dejarlo es un agujero de seguridad.

### 4. Matriz de casos a probar (sin preguntar)

La IA ejecuta directamente esta matriz mínima para **cada endpoint** tocado en el paso 03:

| Caso | Esperado | Cuándo aplicar |
|---|---|---|
| **Happy path** | 200 / 201 con shape esperado | Siempre |
| **DTO inválido** (campo faltante / tipo incorrecto) | 400 con mensaje de `class-validator` | Si el endpoint recibe body |
| **Sin token** | 401 | Si el endpoint requiere auth |
| **Rol incorrecto** | 403 | Si tiene `@AuthRoles(...)` |
| **Recurso inexistente** | 404 | Si la ruta tiene `:id` |
| **ID con formato inválido** | 400 o 500 (cast error de Mongoose) | Si la ruta tiene `:id` y usa ObjectId |

Para inventar los payloads del happy path la IA mira:
1. El **DTO** del endpoint (clase + decoradores `@IsXxx`).
2. El **schema** correspondiente en `DATA_MODEL.md` (campos requeridos, defaults, enums).
3. El propio **`APP_MANIFEST.md`** de la sesión (ejemplos concretos del dominio).

### 5. Validar contra el `FLOWS.md`

Confirmar que la respuesta real coincide con lo que el `FLOWS.md` decía. Si difiere → **actualizar `FLOWS.md`** antes del paso 05.

---

## Resumen a anexar

```markdown
## Paso 04 · Probar endpoint en Swagger
- **Estado**: hecho | no aplica
- **Endpoints probados**:
  - POST /<x>s → 201 ✓
  - GET  /<x>s → 200 ✓
  - POST /<x>s con body vacío → 400 ✓ (class-validator)
- **Forma real de la respuesta**: `{ id, name, status, created_at, updated_at }`
- **¿Coincide con FLOWS.md?**: sí | no (se actualizó)
- **@Public() temporal**: quitado | sigue puesto (pendiente quitar antes del paso 09)
- **Próximo paso**: 05 — esperando GO de Gastón.
```

### Cerrar el paso en el chat

> ⚠️ **Reglas de formato del mensaje** — pensar el cierre como **tres bloques separados con línea en blanco entre ellos**. Cada bullet de "Endpoints probados" termina en el `→ status` y nada más; cualquier observación va en el bloque correspondiente debajo, no metida dentro del bullet del status. Si hay observaciones por endpoint (ej. error explicado), van en una línea aparte indentada debajo del bullet de ese endpoint, **nunca pegadas en la misma línea**.

**Plantilla:**

```
✅ Paso 04 completado.

🧪 Endpoints probados:
   - <verbo> <ruta> → <status>
   - <verbo> <ruta> → <status>
   - <verbo> <ruta> → <status>
       observación: <una línea explicando algo puntual de este endpoint, si aplica>

📐 Shape de la respuesta:
   <verbo> <ruta>  →  { campo1, campo2, ... }   ó   [ {…} ]   ó   array vacío []

🔄 ¿Coincide con FLOWS.md?
   sí  |  no (se actualizó FLOWS.md con la respuesta real)

⚠️ @Public() temporal:
   quitado  |  sigue puesto · pendiente quitar antes del paso 09

Decime GO para avanzar al paso 05 (modelar el frontend).
```

**Ejemplo bien formateado** (caso real con un 500 esperado por ID inválido):

```
✅ Paso 04 completado.

🧪 Endpoints probados:
   - GET   /api/v1/payments         → 200
   - GET   /api/v1/payments/pending → 200
   - PATCH /api/v1/payments/:id/status → 500
       observación: el 500 fue causado por un ID de prueba inválido
       (cast error de Mongoose). Confirma que el endpoint responde y
       valida el ObjectId. Con un ID real → 200.

📐 Shape de la respuesta:
   GET /api/v1/payments         →  [] (array vacío de Payment, sin datos en DB)
   GET /api/v1/payments/pending →  [] (idem)
   PATCH /api/v1/payments/:id/status →  Payment actualizado (status, updated_at)

🔄 ¿Coincide con FLOWS.md?  sí.

⚠️ @Public() temporal:  quitado.

Decime GO para avanzar al paso 05 (modelar el frontend).
```

**Ejemplo MAL formateado (NO hacer)** — todo apelmazado, ilegible:

```
- PATCH /api/v1/payments/:id/status → 500 (ID inválido de prueba arrojó
  error interno de casteo en Mongoose, lo cual confirma que el endpoint
  responde) 📐 Shape de respuesta: [] (Array vacío de Payment)
  ⚠️ @Public() temporal: quitado
```

Problema del ejemplo malo: mezcla el resultado de un endpoint con la observación, el shape de la respuesta y el estado del `@Public()` en un único bullet sin separación. **No se entiende qué pertenece a qué.**
