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

### 2026-05-28 · Verificación de Pagos Yape
- **Tipo**: feat
- **Alcance**: ambos
- **Responsable**: IA
- **Resumen**: Se implementó el módulo de verificación de pagos Yape completo (backend + frontend). Panel admin en `/admin/payments` con 4 stat cards, tabla de pagos pendientes con validación de formato (14 dígitos) y detección de duplicados client-side, y acciones inline de confirmar/rechazar.
- **Archivos / módulos tocados**:
  - `eb-back/src/modules/payment/` (schema, dto, service, controller, module — todo nuevo)
  - `eb-back/src/app.module.ts` (PaymentModule registrado)
  - `eb-front/src/core/models/payment/` (models, mappers, index)
  - `eb-front/src/api/payment/` (payment-api, index)
  - `eb-front/src/store/payment/` (slice, index)
  - `eb-front/src/hooks/payment/` (use-payment-store, index)
  - `eb-front/src/app/admin/payments/page.tsx`
- **Decisiones clave**: `Payment` almacena `order_number` y `client_name` denormalizados porque el módulo de órdenes de venta aún no existe. Duplicados Yape detectados client-side; validación de VERIFICADO duplicado también en backend al confirmar.
- **Pendiente / follow-up**: Cuando se construya el módulo de órdenes de venta, migrar `Payment.order_number` a FK real.
- **Carpeta de soporte**: `sesiones/2026-05-28-feat-payment-verification/`

---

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
