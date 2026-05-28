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

#### Regla de datos de prueba

> **Siempre generar datos vía POST antes de probar GET / PATCH / DELETE.**
> Si la DB está vacía, un `GET` que devuelve `[]` no prueba nada útil.
> La IA **siempre** inserta al menos 2-3 registros realistas (usando valores del dominio, no "test" ni "foo") antes de ejecutar el resto de la matriz.
> En el cierre del paso, mostrar el payload enviado y la respuesta recibida para cada caso — no solo el status code.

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

Los resultados se muestran en **dos tablas separadas**: éxitos y fallas. Cada tabla tiene columnas `Endpoint | Payload enviado | HTTP | Respuesta`. Esto hace inmediatamente visible qué funcionó y qué no, sin mezclar casos.

> **Regla de payload:** mostrar el payload concreto enviado en **todos** los casos que tengan body, incluyendo los de error. No alcanza con "tipo incorrecto" — hay que poner el valor real (ej. `order_amount:"no-numero"`). Sin body → `—`.

> **Regla de curl:** usar `-w "\nHTTP %{http_code}"` en cada llamada para que el status code quede visible en el output crudo antes de armar las tablas.

**Plantilla:**

```
✅ Paso 04 completado.

✅ Casos de éxito:
— Una fila por CADA endpoint creado en el paso 03. No omitir ninguno. —

| Endpoint | Descripción | Payload enviado | HTTP | Respuesta |
|---|---|---|---|---|
| POST /<recurso> | <para qué sirve> | `{ campo1:"valor", campo2:valor }` | 201 | `{ _id, campo1, status, created_at }` |
| GET /<recurso> | <para qué sirve> | — | 200 | `[ {…} ]` — N registros |
| GET /<recurso>/summary | <para qué sirve> | — | 200 | `{ contador1, contador2 }` |
| GET /<recurso>/:id | <para qué sirve> | — | 200 | `{ _id, campo1, … }` |
| PATCH /<recurso>/:id/<accion> | <para qué sirve> | `{ campo:"valor" }` o — | 200 | `{ …, campo_actualizado }` |
| DELETE /<recurso>/:id | <para qué sirve> | — | 200 | `{ …, is_active:false }` |

❌ Casos de falla:
— Una fila por cada combinación endpoint + condición de error relevante. —

| Endpoint | Descripción del caso | Payload enviado | HTTP | Respuesta |
|---|---|---|---|---|
| POST /<recurso> | Body vacío, sin campos requeridos | `{}` | 400 | `{ statusCode:400, message:"Bad Request Exception" }` |
| POST /<recurso> | Campo con tipo incorrecto | `{ …, campo_numerico:"texto", … }` | 400 | `{ statusCode:400, message:"Bad Request Exception" }` |
| PATCH /:id/<accion> | ID ObjectId válido pero sin match en DB | ID inexistente | 404 | `{ message:"<Recurso> … no encontrado" }` |
| PATCH /:id/<accion> | ID que no es un ObjectId válido | ID formato inválido | 400 | `{ message:"ID inválido: …" }` |

🔄 ¿Coincide con FLOWS.md?  sí | no (se actualizó)

⚠️ @Public() temporal:  quitado | pendiente quitar antes del paso 09

Decime GO para avanzar al paso 05 (modelar el frontend).
```
