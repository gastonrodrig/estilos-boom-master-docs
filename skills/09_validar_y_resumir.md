# 09 · Validar y resumir

> **Trigger**: todo levanta y se ve bien (paso 08).
> **Salida**: checklist verde + entrada nueva en `sesiones/INDEX.md`.

---

## 0. 🔴 Lo PRIMERO: actualizar los índices de referencia

Esto es **bloqueante**. Si no se hace, la sesión no se cierra.

### ¿Se tocó algún endpoint en `eb-back/src/modules/*/controllers/`?
Sí → actualizar **`referencia/ENDPOINTS.md`**:
- Endpoint nuevo → agregar fila en la tabla del módulo (verbo, ruta, auth, DTO, resumen, archivo:línea).
- Endpoint modificado → actualizar la fila existente.
- Endpoint eliminado → quitar la fila.
- Recalcular el "Resumen rápido por recurso" y el total al final del archivo.

### ¿Se tocó algún schema en `eb-back/src/modules/*/schemas/`?
Sí → actualizar **`referencia/DATA_MODEL.md`**:
- Schema nuevo → agregar bloque con tabla de campos y restricciones.
- Campo agregado/quitado → actualizar la tabla del schema correspondiente.
- Relación nueva (`Types.ObjectId`) → actualizar el diagrama "Relaciones".

> Si en el paso 02 se detectaron índices **desactualizados de sesiones anteriores**, también corregirlos acá. No dejar deuda para la próxima.

---

## 1. Checklist de calidad

### Backend
- [ ] Endpoints aparecen en Swagger con `@ApiTags` y descripciones.
- [ ] Cada endpoint tiene `@Public()` **o** `@AuthRoles(...)` (decisión consciente).
- [ ] Ningún `@Public()` "temporal" del paso 04 quedó colgado.
- [ ] DTOs validados con `class-validator`.
- [ ] Schema usa `timestamps: { createdAt: 'created_at', updatedAt: 'updated_at' }` y `collection` snake_case plural.
- [ ] Service tiene lógica; controller solo orquesta.
- [ ] Módulo registrado en `app.module.ts`.

### Frontend
- [ ] La vista **solo** consume hooks y componentes.
- [ ] `axios` no aparece importado fuera de `src/api/`.
- [ ] El slice tiene `initialState` tipado y reducers con `PayloadAction<T>`.
- [ ] Reducer registrado en `store/store.ts`.
- [ ] Hook usa `try/catch/finally` con `setLoading(false)` en `finally`.
- [ ] Mappers `xxxToApi` / `xxxFromApi` se aplican siempre.
- [ ] Aliases TS (`@api`, `@store`, `@hooks`, `@models`, `@utils`, `@helpers`, `@components/*`) usados — sin rutas relativas largas.
- [ ] React Hook Form: `FormValues` tipado, validaciones declaradas en `register`.
- [ ] `useState` no se usó para `loading`/`data` que ya están en el slice.

### Convenciones
- [ ] Front en **camelCase**, backend/API/DB en **snake_case**, mappers en el medio.
- [ ] Archivos kebab-case, clases/interfaces/types/enums PascalCase, variables/funciones camelCase.
- [ ] Estados string en kebab-case (`"not-authenticated"`, etc.).

### Índices de referencia (bloqueante)
- [ ] Si se tocaron endpoints → `referencia/ENDPOINTS.md` actualizado.
- [ ] Si se tocaron schemas → `referencia/DATA_MODEL.md` actualizado.
- [ ] Inconsistencias de índices detectadas en el paso 02 → resueltas.

### Comentarios
- [ ] Cada archivo nuevo tiene comentarios que explican qué hace cada bloque relevante.
- [ ] Los comentarios no son ruido (no comentan lo obvio); explican intención cuando ayuda.

---

## 2. Limpieza final

```bash
# Verificar que no quedó código muerto / console.logs
grep -rn "console.log" eb-front/src/<rutas-tocadas>
grep -rn "console.log" eb-back/src/<rutas-tocadas>

# Verificar que no quedó @Public() temporal
grep -rn "@Public" eb-back/src/modules/<x>/controllers/
```

## 3. Cerrar el `RESUMEN.md` de la tarea

Agregar el bloque final:

```markdown
## Paso 09 · Validar y resumir
- **Estado**: hecho
- **Checklist**: todo verde ✓
- **Pendientes**: <ninguno | listar>
- **Cierre**: funcionalidad implementada y verificada en local.
```

## 4. Anexar entrada en `sesiones/INDEX.md`

> ⚠️ Este archivo **sí se sube a git** (las carpetas individuales de cada sesión no). Por eso la entrada del INDEX tiene que ser **autocontenida**: alguien que clona el repo en otra máquina solo va a tener acceso al INDEX, no al RESUMEN de cada sesión.
>
> La entrada debe contar **qué se hizo, qué archivos del proyecto se tocaron y qué quedó pendiente**, sin depender de leer el `RESUMEN.md` local.

Usar la plantilla del archivo:

```markdown
### 2026-MM-DD · <Título corto>
- **Tipo**: feat
- **Alcance**: backend | frontend | ambos
- **Responsable**: IA + Gastón
- **Resumen**: <una o dos oraciones>
- **Archivos / módulos tocados**:
  - <listar los principales>
- **Decisiones clave**: <…>
- **Pendiente / follow-up**: <…>
- **Carpeta de soporte**: `sesiones/<YYYY-MM-DD>-<slug>/`
```

## 5. Mostrar el cierre a Gastón

Mensaje final esperado:

```
✅ Funcionalidad <Nombre> completada.

🛠️  Backend: <lista de endpoints> (o "sin cambios")
🎨 Frontend: <vista + slice + hook + mappers>
📁 Documentación:
   - sesiones/<fecha>-<slug>/  (APP_MANIFEST, FLOWS, DISEÑO, RESUMEN)
   - entrada nueva en sesiones/INDEX.md
   - índices actualizados: ENDPOINTS.md · DATA_MODEL.md  (si aplicó)
📝 Pendientes: <…>

Tarea cerrada. Decime "lee el master-docs" para arrancar otra.
```

---

## Reglas

- ✅ No se cierra la tarea si algún ítem del checklist no está verde.
- ✅ Si hay pendientes válidos, dejarlos explícitos en el historial — no esconderlos.
- ❌ No mergear con `@Public()` "temporal" arriba de un endpoint que debe estar protegido.
- ❌ No dejar `console.log` ni código muerto.
