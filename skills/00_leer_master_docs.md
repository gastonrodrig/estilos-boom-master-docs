# 00 · Leer el master-docs

> **Trigger**: Gastón dice **"lee el master-docs"** / "lee el kit" / "agarra contexto".
> **Salida**: resumen del contexto del proyecto en el chat + queda **esperando GO** para el paso 01.

---

## Qué hace la IA

### 1. Lee, en este orden:

1. `eb-master-docs/README.md`
2. `eb-master-docs/referencia/CONVENTIONS.md`
3. `eb-master-docs/referencia/FRONTEND_STRUCTURE.md`
4. `eb-master-docs/referencia/HOOKS_AND_STORE.md`
5. `eb-master-docs/referencia/MODELS_AND_MAPPERS.md`
6. `eb-master-docs/referencia/BACKEND_MODULES.md`
7. `eb-master-docs/referencia/ENDPOINTS.md` ← índice de todos los endpoints HTTP
8. `eb-master-docs/referencia/DATA_MODEL.md` ← índice de colecciones Mongo
9. `eb-master-docs/sesiones/INDEX.md` ← **memoria local** del usuario; puede no existir si es la primera conversación en esta máquina.
   Si existe → leer al menos las últimas 5 entradas.
   Si existen carpetas `sesiones/<YYYY-MM-DD>-<tipo>-<slug>/` con `RESUMEN.md` sin cerrar (no llegaron al paso 09), **leerlas también** — es trabajo en curso que Gastón posiblemente quiera retomar.

### 2. Hace inventario del repo

```bash
ls eb-front/src/{api,store,hooks,core/models,app}
ls eb-back/src/modules
```

Detecta:
- Módulos backend ya creados.
- Slices/hooks/api del frontend.
- Rutas existentes en App Router (`src/app/...`).

### 3. Contesta a Gastón con este formato

```
master-docs leído ✓

📚 Referencia cargada:
   - CONVENTIONS, FRONTEND_STRUCTURE, HOOKS_AND_STORE,
     MODELS_AND_MAPPERS, BACKEND_MODULES,
     ENDPOINTS (83 endpoints indexados),
     DATA_MODEL (colecciones y subdocumentos indexados)

🧱 Stack:
   Next.js (App Router) + Tailwind + Redux Toolkit · NestJS + MongoDB ·
   Firebase Auth/Storage · BullMQ · Mercado Pago · Twilio · Gmail API

📦 Módulos backend existentes:
   <listar>

🎛️  Módulos frontend existentes (store / hooks / api):
   <listar>

🛣️  Rutas App Router detectadas:
   <listar las principales: (public), admin, client>

🕘 Últimas entradas del historial local (sesiones/INDEX.md):
   - <fecha · título>
   - <fecha · título>

⏳ Sesiones en curso (sin cerrar):
   - <fecha-slug · último paso completado>   ← preguntar si querés retomar
   (si no hay, omitir esta línea)

Listo. Mandame:
  1) Tipo de tarea:
       a) feat  → funcionalidad nueva
       b) change → cambio/ajuste sobre algo ya hecho
       c) fix   → corrección de un bug existente
  2) Descripción.
  3) Hasta 5 imágenes (opcional). Pueden ser:
       - 🎨 Pantallas de Figma (diseño nuevo, referencia visual).
       - ✏️ Capturas del proyecto con partes señaladas/marcadas
            (qué hay que cambiar / corregir / mover / eliminar).
  4) Ruta del archivo en App Router (ej. src/app/admin/wishlist/page.tsx)
     — para feat: ruta destino donde va a vivir.
     — para change/fix: ruta del archivo existente que hay que tocar.

Cuando lo tenga, decime GO y arranco el paso 01.
```

### 4. **NO toca código.** Espera GO + el input del paso 01.

> Si detectó una sesión en curso (paso anterior sin cerrar) y Gastón confirma que quiere retomarla, **saltar al paso siguiente al último completado** en esa sesión, no arrancar desde el 01.

---

## Resumen a dejar

> En este paso aún no existe la carpeta `sesiones/<YYYY-MM-DD>-<tipo>-<slug>/` (se crea recién en el paso 01 con el slug).
> El "resumen del paso 00" se anexa al `RESUMEN.md` apenas el paso 01 cree la carpeta.

Cuando se cree, anotar:

```markdown
## Paso 00 · Leer el master-docs
- **Estado**: hecho
- **Qué se hizo**: leídos los 8 archivos de referencia + INDEX de sesiones; inventario del repo.
- **Inventario detectado**:
  - Backend modules: <…>
  - Frontend modules: <…>
  - App Router routes: <…>
- **Próximo paso**: 01 — esperando GO + descripción + imágenes + ruta.
```

---

## Reglas

- ✅ Leer **todos** los archivos listados, no solo los títulos.
- ✅ Hacer el `ls` real del repo, no asumir lo que dice el PDF.
- ❌ No pedir confirmación de cosas que ya están en la referencia (convenciones, patrones).
- ❌ No empezar el paso 01 sin `GO` explícito de Gastón.
