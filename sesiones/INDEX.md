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
- **Carpeta de soporte** (si se usó SKILL_NUEVA_FUNCIONALIDAD): `sesiones/YYYY-MM-DD-<slug>/`
```

---

## Entradas

### 2026-05-27 · Creación del kit `eb-master-docs`
- **Tipo**: docs
- **Alcance**: docs
- **Responsable**: Gastón + IA
- **Resumen**: Se creó el repositorio de documentación maestro del proyecto Estilos Boom (`eb-master-docs`) con referencia, skills, historial y el PDF "Guía de Estándares del Proyecto" como fuente de verdad.
- **Archivos / módulos tocados**:
  - `eb-master-docs/README.md`
  - `eb-master-docs/referencia/{FRONTEND_STRUCTURE,HOOKS_AND_STORE,MODELS_AND_MAPPERS,BACKEND_MODULES,CONVENTIONS}.md`
  - `eb-master-docs/skills/SKILL_*.md`
  - `eb-master-docs/docs/Guía de Estándares del Proyecto.pdf`
- **Decisiones clave**:
  - Punto de entrada de la IA = `SKILL_REVISAR_KIT.md`.
  - Funcionalidades nuevas → `SKILL_NUEVA_FUNCIONALIDAD.md` genera 3 artefactos (`APP_MANIFEST`, `ENDPOINTS`, `FLOWS`) antes de tocar código.
  - El skill base se inspira en el workflow `00–09` (analizar → leer contexto → anunciar plan → bootstrap → servicios → componentes → lógica → token → local → validar), pero **generalizado a cualquier funcionalidad nueva**, no solo migraciones.
- **Pendiente / follow-up**:
  - Ir documentando módulos específicos a medida que se agregan (`cart`, `production`, etc.) en `referencia/` si crecen mucho.
