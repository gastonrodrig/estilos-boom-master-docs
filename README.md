# eb-master-docs — Kit de Contexto de Estilos Boom

Este repositorio es la **fuente de verdad** que la IA (Claude / Cursor / GPT) debe leer antes de tocar código en `eb-front` o `eb-back`.

> **Stack**: Next.js (App Router) + Tailwind + Redux Toolkit · NestJS + MongoDB + BullMQ · Firebase Auth/Storage · Mercado Pago · Gmail API · Upstash Redis · Twilio · Vercel + Google Cloud.

---

## ¿Cómo se usa este kit?

Flujo de cualquier conversación:

1. **Gastón**: "lee el master-docs".
2. **IA**: ejecuta el paso [`00_leer_master_docs.md`](skills/00_leer_master_docs.md) → carga referencia, hace inventario del repo, devuelve resumen y **espera GO**.
3. **Gastón**: da `GO` + envía:
   - **Tipo**: `feat` (nueva) · `change` (modificar algo existente) · `fix` (bug).
   - **Descripción** de qué hay que hacer / cambiar / corregir.
   - Hasta **5 imágenes** opcionales — pueden ser pantallas de **Figma** (diseño objetivo) **o capturas del proyecto con anotaciones/flechas** señalando qué cambiar.
   - **Ruta del archivo en App Router** (ej. `src/app/admin/wishlist/page.tsx`) — para `feat` es el destino; para `change`/`fix` es el archivo existente a tocar.
4. **IA**: ejecuta el paso [`01_analizar_pedido.md`](skills/01_analizar_pedido.md) → genera `APP_MANIFEST` + `FLOWS` + `DISEÑO` (con las imágenes) + `RESUMEN`. **Espera GO**.
5. Y así sucesivamente, **paso por paso**, con `GO` entre cada uno, hasta cerrar en el paso 09.

Reglas clave:
- La IA **nunca** avanza al siguiente paso sin `GO` explícito.
- El paso **02 obliga a buscar si el endpoint ya existe** antes de tocar backend. Si ya sirve tal cual → 03 y 04 se saltan y se va directo al 05.
- Funcionalidad 100% frontend → 03 y 04 quedan "no aplica" en el resumen.
- Cada paso anexa su resumen a `sesiones/<YYYY-MM-DD>-<slug>/RESUMEN.md`.

---

## Estructura

```
eb-master-docs/
├─ README.md                ← estás aquí
├─ docs/                    ← PDF original "Guía de Estándares del Proyecto"
│
├─ referencia/              ← QUÉ existe en el proyecto (cómo está armado)
│   ├─ FRONTEND_STRUCTURE.md
│   ├─ HOOKS_AND_STORE.md
│   ├─ MODELS_AND_MAPPERS.md
│   ├─ BACKEND_MODULES.md
│   ├─ CONVENTIONS.md
│   ├─ ENDPOINTS.md           ← índice maestro de endpoints HTTP del backend
│   └─ DATA_MODEL.md          ← índice maestro de colecciones Mongo
│
├─ skills/                  ← workflow numerado paso a paso
│   ├─ README.md                          ← orden de ejecución y regla del resumen
│   ├─ 00_leer_master_docs.md             ← cargar contexto del proyecto
│   ├─ 01_analizar_pedido.md              ← APP_MANIFEST + FLOWS + DISEÑO (imágenes)
│   ├─ 02_buscar_endpoint_existente.md    ← reutilizar antes de crear
│   ├─ 03_crear_endpoint_backend.md       ← solo si 02 dijo "crear/extender"
│   ├─ 04_probar_endpoint_swagger.md      ← validar el backend antes de seguir
│   ├─ 05_modelar_frontend.md             ← models + mappers + Axios instance
│   ├─ 06_slice_y_hook.md                 ← estado global + orquestación
│   ├─ 07_componente_y_formulario.md      ← UI + React Hook Form
│   ├─ 08_levantar_local.md               ← prueba end-to-end
│   └─ 09_validar_y_resumir.md            ← checklist + entrada en historial
│
└─ sesiones/
    ├─ INDEX.md                       ✅ SE SUBE — bitácora resumida del proyecto
    ├─ .gitkeep                       ✅ SE SUBE — asegura que la carpeta exista
    └─ <YYYY-MM-DD>-<tipo>-<slug>/    🚫 NO se sube — carpeta local de cada sesión
        (APP_MANIFEST, FLOWS, DISEÑO, RESUMEN, img/)
```

> `ENDPOINTS.md` y `DATA_MODEL.md` son la **fuente de verdad consultada en el paso 02** antes de decidir si se crea o se reutiliza algo. El **paso 09** los mantiene al día.

---

## 🧠 `sesiones/` — bitácora compartida + memoria local

La carpeta `sesiones/` tiene **dos niveles**:

### ✅ Lo que SÍ se versiona (compartido en git)
- **`sesiones/INDEX.md`** — bitácora resumida con una entrada por sesión cerrada.
  Sirve para que cuando Gastón clona el repo en otra máquina o arranca una conversación nueva, la IA pueda leer "qué se hizo antes" sin perder continuidad.
- **`sesiones/.gitkeep`** — solo para asegurar que la carpeta exista al clonar.

### 🚫 Lo que NO se versiona (local en la máquina de Gastón)
- **`sesiones/<YYYY-MM-DD>-<tipo>-<slug>/`** — carpeta de cada sesión con:
  - `APP_MANIFEST.md`, `FLOWS.md`, `DISEÑO.md`, `RESUMEN.md`
  - `img/` con capturas de Figma o anotaciones (pueden ser privadas / pesadas).

### ¿Por qué este corte?
- El **INDEX** es una línea por sesión: liviano, útil de leer al arrancar, no contiene datos sensibles.
- Las **carpetas individuales** pueden tener imágenes pesadas, mockups privados de Figma, capturas con datos reales, etc. — mejor que queden locales.

### Flujo cuando se corta la cuota o se cambia de máquina
1. Gastón abre conversación nueva → dice *"lee el master-docs"*.
2. La IA carga la **referencia** (compartida) + el **`INDEX.md`** (compartido) → ya sabe qué se hizo.
3. Si necesita más detalle de una sesión específica y la carpeta **existe en esa máquina**, la lee. Si no existe (otra máquina), se basa en el INDEX y en el código real.

---

## Mapas rápidos

### Frontend (`eb-front/src`)
| Carpeta | Responsabilidad |
|---|---|
| `api/<modulo>/` | Instancias de Axios por módulo (`auth`, `cart`, `category`, `client`, `product`, `production`, `storehouse`, `supplie`, `supplier`, `workshop`) |
| `app/` | App Router de Next.js. Subgrupos `(public)`, `admin`, `client`, `storekeeper` |
| `components/{atoms,molecules,organisms,features}/` | Atomic design + componentes densos de dominio |
| `core/{config,constants,data,enums,helpers,lib,models,utils}/` | Lógica/configuración compartida |
| `core/models/<modulo>/` | `*.models.ts` (tipos) + `*.mappers.ts` (transformación) |
| `guards/` | Control de acceso (role, user-flow) |
| `hooks/<modulo>/` | Hooks `useXxxStore` (Redux + thunk + mapper + API) |
| `providers/` | `auth-provider`, `redux-provider` |
| `store/<modulo>/` | Slices Redux, ensamblados en `store.ts` |

### Backend (`eb-back/src`)
| Carpeta | Responsabilidad |
|---|---|
| `auth/` | Decorators (`@Public`, `@AuthRoles`), guards, services |
| `config/` | Carga y validación de `.env` |
| `core/{common,constants,filters,interceptors,interfaces,utils}/` | Reutilizable transversal |
| `modules/<dominio>/` | Módulos de negocio; conviven `controller(s)`, `service(s)`, `dto(s)`, `schema(s)`, `enum(s)`, `*.module.ts` |
| `app.module.ts` | Ensambla todos los módulos |
| `main.ts` | Bootstrap |

---

## Convenciones express

| Elemento | Convención | Ejemplo |
|---|---|---|
| Variables / Funciones | camelCase | `firstName`, `setClientData()` |
| Clases / Interfaces / Types / Enums | PascalCase | `AuthService`, `LoginPayload`, `ClientType` |
| Archivos / Carpetas | kebab-case / lowercase | `auth-slice.ts`, `auth/` |
| DB / payloads API | snake_case preferente | `first_name`, `document_number` |
| Estados string | kebab-case | `"not-authenticated"` |

> Frontend usa **camelCase**. Backend/API/DB usa **snake_case** como regla general, con excepciones heredadas documentadas en `DATA_MODEL.md`. La conversión vive en los **mappers**.

Detalle completo en [`referencia/CONVENTIONS.md`](referencia/CONVENTIONS.md).
