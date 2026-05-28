# 04 · Probar el endpoint en Swagger

> **Trigger**: paso 03 dejó endpoint nuevo o extendido.
> **Si no se tocó backend** → saltar este paso.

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

### 4. Casos a probar

| Caso | Esperado |
|---|---|
| Happy path | 200 / 201 con la forma de la respuesta esperada |
| DTO inválido (campo faltante / tipo incorrecto) | 400 con mensaje de `class-validator` |
| Sin token cuando se requiere | 401 |
| Token válido + rol incorrecto | 403 |
| Recurso inexistente (en GET/:id) | 404 |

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

```
✅ Paso 04 completado.

🧪 Endpoints probados:
   - <verbo> <ruta> → <status>
📐 Shape de respuesta: <…>
⚠️ @Public() temporal: <quitado | pendiente>

Decime GO para avanzar al paso 05 (modelar el frontend).
```
