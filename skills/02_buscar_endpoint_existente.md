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

| Resultado | Qué hacer | Próximo paso |
|---|---|---|
| **a) Existe y sirve tal cual** | Usar el endpoint como está. | **Saltar 03 y 04** → ir directo al **05** (modelar frontend). |
| **b) Existe pero hay que extender** (nuevo campo, validación, rol, endpoint adicional del mismo módulo) | Ir al **03** y **modificar** lo existente, no duplicar. Después **04** (probar). | 03 → 04 → 05 |
| **c) No existe** | Ir al **03** a crearlo desde cero. Después **04**. | 03 → 04 → 05 |

> 🟢 Regla: si **toda** la decisión es "usar existente" (endpoint Y schema), los pasos 03 y 04 se marcan `no aplica` en el resumen y se salta directo al 05.
>
> Si la tarea es `change` o `fix` (paso 01): **casi siempre cae en (a) o (b)**. Si caés en (c), reconfirmar con Gastón.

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

El mensaje tiene que ser **explícito**: qué se buscó, qué se encontró, qué se va a hacer y cuál es el próximo paso. Nada de "Ninguno" suelto sin contexto.

**Plantilla:**

```
✅ Paso 02 completado.

🔎 Búsqueda realizada:
   - referencia/ENDPOINTS.md  → <qué se buscó>
   - referencia/DATA_MODEL.md → <qué se buscó>
   - grep en eb-back/src/modules (si hizo falta)

📡 Endpoints
   - Necesario:   <verbo> <ruta>  (ej. POST /wishlist)
   - Encontrado:  <fila de ENDPOINTS.md | "no existe nada parecido en el proyecto">
   - Decisión:    usar existente | extender existente | crear nuevo
   - Razón:       <una línea>

🗄️  Schemas
   - Necesario:   <Entidad> con campos <…>
   - Encontrado:  <Schema de DATA_MODEL.md | "no existe ninguna colección que sirva">
   - Decisión:    usar existente | agregar campo | crear nuevo
   - Razón:       <una línea>

🛣️  Plan resultante (elegir UNA):
   → Todo existente. Salto 03 y 04, voy directo al paso 05 (modelar frontend).
   → Necesito tocar backend. Voy al paso 03 (crear/extender), después 04, después 05.
   → Solo schema o solo endpoint requiere cambios. Voy al paso 03 a tocar lo mínimo.

Decime GO para avanzar.
```

**Ejemplos concretos:**

> **Caso "todo existe"** — la funcionalidad reutiliza endpoint y schema:
> ```
> 📡 Endpoints
>    - Necesario:   GET /products
>    - Encontrado:  GET /products (modules/product/controllers/product.controller.ts) — 🔓 Public, paginado.
>    - Decisión:    usar existente
>    - Razón:       Devuelve el shape que necesita la nueva vista.
>
> 🗄️  Schemas
>    - Necesario:   Product con name, price, images
>    - Encontrado:  Product (modules/product/schemas/product.schema.ts) ya cubre esos campos.
>    - Decisión:    usar existente
>    - Razón:       100% de lo que pide el manifest.
>
> 🛣️  Plan resultante:
>    → Todo existente. Salto 03 y 04, voy directo al paso 05 (modelar frontend).
> ```

> **Caso "no existe nada"** — recurso nuevo:
> ```
> 📡 Endpoints
>    - Necesario:   POST /wishlist, GET /wishlist, DELETE /wishlist/:id
>    - Encontrado:  no existe nada parecido en el proyecto.
>    - Decisión:    crear nuevo (módulo wishlist)
>    - Razón:       Recurso nuevo, no encaja en ningún módulo existente.
>
> 🗄️  Schemas
>    - Necesario:   Wishlist con id_user, items[]
>    - Encontrado:  no existe ninguna colección que sirva.
>    - Decisión:    crear nuevo schema Wishlist
>    - Razón:       Entidad nueva.
>
> 🛣️  Plan resultante:
>    → Necesito tocar backend. Voy al paso 03 (crear módulo wishlist), después 04, después 05.
> ```

---

## Reglas

- ✅ **Siempre** abrir primero `ENDPOINTS.md` y `DATA_MODEL.md`. No hacer `grep` antes de leer los índices.
- ✅ Listar todos los candidatos encontrados aunque parezcan no servir — sirve de contexto.
- ✅ Si un endpoint parece duplicado de algo (mismo recurso, distinta semántica) → reportarlo.
- ✅ Si los índices no mencionan algo que sí existe en el código → **anotarlo como "índice desactualizado"** y arreglarlo en el paso 09.
- ❌ No crear endpoints duplicados. Si dudás → preguntar a Gastón antes de pasar al 03.
- ❌ No crear una colección nueva si un campo extra en una existente resuelve.
