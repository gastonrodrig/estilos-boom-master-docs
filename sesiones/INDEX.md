# HISTORIAL GENERAL · Estilos Boom

> Bitácora central de decisiones, funcionalidades agregadas y refactors.
> **Regla**: cada vez que la IA (o Gastón) termina una tarea, agrega una entrada acá.
>
> Formato: una entrada por bloque, ordenadas de más reciente a más vieja.

---

## Plantilla de entrada

```markdown
### YYYY-MM-DD · <Título corto>
- **Tipo**: feat | fix | refactor | docs | chore
- **Alcance**: frontend | backend | ambos | docs
- **Responsable**: Gastón / IA
- **Resumen**: 1-2 oraciones sobre qué se hizo y por qué.
- **Archivos / módulos tocados**:
  - `eb-front/src/store/<x>/<x>-slice.ts`
  - `eb-back/src/modules/<x>/...`
- **Decisiones clave**: <ej. "se eligió Mongo embebido en vez de relación porque…">
- **Pendiente / follow-up**: <…>
- **Carpeta de soporte**: `sesiones/YYYY-MM-DD-<tipo>-<slug>/`
```

---

## Entradas

### 2026-05-28 · Actualización completa de referencia viva
- **Tipo**: docs
- **Alcance**: docs
- **Responsable**: IA
- **Resumen**: Se actualizó `eb-master-docs` contra el código real de `eb-front` y `eb-back`, completando endpoints, colecciones, módulos, APIs, hooks, store, modelos y convenciones vigentes.
- **Archivos / módulos tocados**:
  - `eb-master-docs/README.md`
  - `eb-master-docs/referencia/{ENDPOINTS,DATA_MODEL,BACKEND_MODULES,FRONTEND_STRUCTURE,HOOKS_AND_STORE,MODELS_AND_MAPPERS,CONVENTIONS}.md`
  - `eb-master-docs/skills/{00_leer_master_docs,03_crear_endpoint_backend,07_componente_y_formulario}.md`
  - `eb-master-docs/sesiones/INDEX.md`
- **Decisiones clave**: El código real queda como fuente final; los índices ahora registran 83 endpoints HTTP y las colecciones/subdocumentos actuales.
- **Pendiente / follow-up**: Revisar seguridad antes de producción porque varios endpoints administrativos siguen `@Public()` para pruebas locales.

### 2026-05-27 · Creación del kit `eb-master-docs`
- **Tipo**: docs
- **Alcance**: docs
- **Responsable**: Gastón + IA
- **Resumen**: Se creó el repositorio de documentación maestro del proyecto Estilos Boom (`eb-master-docs`) con referencia, skills, historial y el PDF "Guía de Estándares del Proyecto" como fuente de verdad.
- **Archivos / módulos tocados**:
  - `eb-master-docs/README.md`
  - `eb-master-docs/referencia/{FRONTEND_STRUCTURE,HOOKS_AND_STORE,MODELS_AND_MAPPERS,BACKEND_MODULES,CONVENTIONS}.md`
  - `eb-master-docs/skills/00_*.md` a `09_*.md`
  - `eb-master-docs/docs/Guía de Estándares del Proyecto.pdf`
- **Decisiones clave**:
  - Punto de entrada de la IA = `skills/00_leer_master_docs.md`.
  - Funcionalidades nuevas/cambios/fixes siguen el workflow numerado `00–09`.
  - El flujo genera artefactos locales de sesión (`APP_MANIFEST`, `FLOWS`, `DISEÑO`, `RESUMEN`) antes y durante la implementación.
- **Pendiente / follow-up**:
  - Ir documentando módulos específicos a medida que se agregan (`cart`, `production`, etc.) en `referencia/` si crecen mucho.
