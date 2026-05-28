# 02 · Buscar si el endpoint / schema ya existe

> **Trigger**: OK al `APP_MANIFEST` del paso 01.
> **Regla de oro**: **antes de crear un endpoint o un schema nuevo, asumimos que ya existe y demostramos lo contrario**. Reutilizar es la opción por defecto.

---

## Orden de búsqueda (de barato a caro)

### A. Primero los índices (siempre)

1. **`referencia/ENDPOINTS.md`** — tabla maestra de todos los endpoints HTTP. Buscar por:
   - Recurso aproximado (`users`, `cart`, `wishlist`, …).
   - Verbo + ruta parecida.
   - Resumen/descripción.

2. **`referencia/DATA_MODEL.md`** — colecciones Mongo y sus campos. Buscar por:
   - Entidad aproximada (`Product`, `ClientCompany`, …).
   - Campo que ya pueda servir para guardar lo que se necesita.

> Estos archivos pueden estar **desactualizados** (los mantiene el paso 09). Si encontrás algo parecido, verificalo en el código antes de decidir.

### B. Si los índices no alcanzan → código real

```bash
# Backend: controllers que ya manejan ese recurso
grep -rni "@Controller(" eb-back/src/modules/

# Backend: por verbo + ruta
grep -rni "@Get\|@Post\|@Patch\|@Put\|@Delete" eb-back/src/modules/<modulo>/controllers/

# Backend: por keyword del nombre del método
grep -rni "<keyword>" eb-back/src/modules/

# Backend: schemas
grep -rni "@Schema\|collection:" eb-back/src/modules/

# Frontend: instancias Axios ya creadas
ls eb-front/src/api/

# Frontend: usos de la instancia desde hooks
grep -rn "<modulo>Api" eb-front/src/hooks/
```

---

## Decisión a tomar (escribir en `RESUMEN.md`)

| Resultado | Qué hacer |
|---|---|
| **a) Existe y sirve tal cual** | Saltar al paso 05 (modelar frontend). |
| **b) Existe pero hay que extender** (nuevo campo, validación, rol, endpoint nuevo del mismo módulo) | Ir al paso 03 **modificando** lo existente, no duplicar. |
| **c) No existe** | Ir al paso 03 a crearlo desde cero. |

Si la tarea es `change` o `fix` (paso 01): **casi siempre cae en (a) o (b)**. Si caés en (c), reconfirmar con Gastón.

---

## Caso especial: schema

Si la funcionalidad pide guardar **datos nuevos**, antes de crear un schema:

1. ¿Ya existe una colección con la misma entidad? (`DATA_MODEL.md`)
2. ¿Se puede agregar un campo a un schema existente en vez de crear una colección nueva?
3. ¿Se relaciona con una existente vía `ObjectId`?

Si la respuesta a (1) o (2) es sí → preferir **agregar campo / sub-doc** antes que crear colección nueva.

---

## Resumen a anexar

```markdown
## Paso 02 · Buscar endpoint/schema existente
- **Estado**: hecho
- **Consulta a índices**:
  - `referencia/ENDPOINTS.md` → <encontrado | nada relevante>
  - `referencia/DATA_MODEL.md` → <encontrado | nada relevante>
- **Búsquedas en código** (si hubo):
  - grep "<patrón>" en `eb-back/src/modules/`
  - revisión de `eb-front/src/api/`
- **Endpoints relevantes encontrados**:
  - `<verbo> <ruta>` (archivo:línea) — sirve para X
- **Schemas relevantes encontrados**:
  - `<Schema>` (archivo:línea) — campos relacionados: <…>
- **Decisión**:
  - Backend: usar existente | extender existente | crear nuevo | no aplica
  - Schema: usar existente | agregar campo | crear nuevo | no aplica
- **Justificación**: <…>
- **Próximo paso**:
  - a (todo existente) → 05
  - b / c → 03
```

### Cerrar el paso en el chat

```
✅ Paso 02 completado.

🔎 Endpoints:
   - Decisión: <usar | extender | crear>
   - Relevantes: <verbo> <ruta> (archivo:línea)

🗄️  Schemas:
   - Decisión: <usar | extender | crear>
   - Relevantes: <Schema> (archivo)

Decime GO para avanzar al paso <03 | 05>.
```

---

## Reglas

- ✅ **Siempre** abrir primero `ENDPOINTS.md` y `DATA_MODEL.md`. No hacer `grep` antes de leer los índices.
- ✅ Listar todos los candidatos encontrados aunque parezcan no servir — sirve de contexto.
- ✅ Si un endpoint parece duplicado de algo (mismo recurso, distinta semántica) → reportarlo.
- ✅ Si los índices no mencionan algo que sí existe en el código → **anotarlo como "índice desactualizado"** y arreglarlo en el paso 09.
- ❌ No crear endpoints duplicados. Si dudás → preguntar a Gastón antes de pasar al 03.
- ❌ No crear una colección nueva si un campo extra en una existente resuelve.
