# ENDPOINTS — índice del backend

> Tabla maestra de **todos los endpoints expuestos por `eb-back`**.
> **La IA debe consultar este archivo en el paso 02 (buscar endpoint existente) antes de pensar en crear uno nuevo.**
>
> Convenciones:
> - 🔓 `@Public()` — sin autenticación.
> - 🔒 `@ApiBearerAuth('firebase-auth')` — requiere token de Firebase.
> - 👤 `@AuthRoles(...)` — restringe por rol.

---

## Cómo se mantiene

- El **paso 09** de cada sesión actualiza esta tabla si se agregaron / modificaron endpoints.
- Si encontrás una inconsistencia con el código real → corregir este archivo antes de seguir.

---

## 🔥 Firebase Auth — `modules/firebase`

Base: `/firebase-auth`

| Método | Ruta | Auth | DTO | Resumen |
|---|---|---|---|---|
| POST | `/firebase-auth` | 🔓 Public | `CreateFirebaseUserDto` | Registrar usuario con email + contraseña en Firebase. |
| PATCH | `/firebase-auth/:uid` | 🔓 Public | `UpdateFirebaseUserDto` | Actualizar solo el correo de un usuario de Firebase. |

> Archivo: [`modules/firebase/controllers/auth.controller.ts`](../../eb-back/src/modules/firebase/controllers/auth.controller.ts)

---

## 👥 Clientes — `modules/user` (controller `client`)

Base: `/client`

| Método | Ruta | Auth | DTO | Resumen |
|---|---|---|---|---|
| GET | `/client/validate-email/:email` | 🔓 Public | — | Validar si un correo ya está registrado. |
| PATCH | `/client/reset-password-flag/:uid` | 🔒 + 👤 ADMIN | — | Resetea el flag `needs_password_change`. |
| POST | `/client/forgot-password` | 🔓 Public | `RequestPasswordResetDto` | Enviar enlace de reseteo de contraseña. |
| PATCH | `/client/extra-data/:uid` | 🔒 + 👤 CLIENT | `UpdateExtraDataDto` | Actualizar información extra del cliente (phone, document, etc.). |
| POST | `/client/client-admin` | 🔒 + 👤 ADMIN | `CreateClientAdminDto` | Registrar un cliente desde el panel admin. |
| GET | `/client/customers-paginated` | 🔒 + 👤 ADMIN | query: `limit, offset, search, sortField, sortOrder, clientType` | Listado paginado de clientes. |
| PATCH | `/client/client-admin/:id` | 🔓 Public ⚠️ | `UpdateClientAdminDto` | Actualizar cliente por ID. ⚠️ debería requerir ADMIN — revisar. |

> Archivo: [`modules/user/controllers/client.controller.ts`](../../eb-back/src/modules/user/controllers/client.controller.ts)

---

## 🛠️ Trabajadores — `modules/user` (controller `worker`)

Base: `/workers` — **todo el controller está bajo `🔒 + 👤 ADMIN`**.

| Método | Ruta | DTO | Resumen |
|---|---|---|---|
| POST | `/workers` | `CreateWorkerDto` | Registrar nuevo trabajador. |
| GET | `/workers` | — | Listar todos. |
| GET | `/workers/:id` | — | Obtener uno por ID. |
| PATCH | `/workers/:id` | `UpdateWorkerDto` | Actualizar trabajador. |
| DELETE | `/workers/:id` | — | Eliminar trabajador. |

> Archivo: [`modules/user/controllers/worker.controller.ts`](../../eb-back/src/modules/user/controllers/worker.controller.ts)

---

## 🛍️ Productos — `modules/product` (controller `product`)

Base: `/products` — controller anotado con `@ApiBearerAuth('firebase-auth')`, pero la mayoría de endpoints quedan `@Public()` para test.

| Método | Ruta | Auth | DTO / Body | Resumen |
|---|---|---|---|---|
| POST | `/products` | 🔓 Public ⚠️ | `multipart/form-data` (`name`, `sku`, `base_price`, `id_category`, `is_best_seller`, `is_new_in`, `variants` (JSON string), `files[]`) | Crear producto con variantes e imágenes (hasta 5). |
| PATCH | `/products/:id` | 🔓 Public ⚠️ | `multipart/form-data` (mismos campos, todos opcionales) | Actualizar producto + imágenes + variantes (borrón y cuenta nueva). |
| GET | `/products` | 🔓 Public | query: `category, section, maxPrice, colors[], limit, offset` | Listado de productos con filtros y paginación. |
| GET | `/products/:id` | 🔓 Public | — | Detalle de un producto. |
| PATCH | `/products/:id/stock/:stock` | 🔒 default | body: `{ stock: number }` | Actualizar stock de una variante. |
| DELETE | `/products/:id` | 🔒 default | — | Desactivar producto (`is_active = false`). |

> ⚠️ Varios endpoints están con `@Public()` "temporal" — pendiente reactivar `@AuthRoles(ADMIN)` antes de mergear a prod.
>
> Archivo: [`modules/product/controllers/product.controller.ts`](../../eb-back/src/modules/product/controllers/product.controller.ts)

---

## 🏷️ Categorías — `modules/product` (controller `category`)

Base: `/categories`

| Método | Ruta | Auth | DTO | Resumen |
|---|---|---|---|---|
| POST | `/categories` | 🔓 Public ⚠️ | `CreateCategoryDto` | Crear categoría nueva. |
| GET | `/categories` | 🔓 Public ⚠️ | — | Listar categorías activas. |
| PATCH | `/categories/:id` | 🔓 Public ⚠️ | `CreateCategoryDto` | Actualizar categoría. |

> ⚠️ Comentado `@AuthRoles(ADMIN)` — restaurar antes de prod.
>
> Archivo: [`modules/product/controllers/category.controller.ts`](../../eb-back/src/modules/product/controllers/category.controller.ts)

---

## 🛒 Carrito — `modules/cart`

Base: `/cart`. Sin `@ApiTags` ni `@ApiBearerAuth` explícitos, pero el controller resuelve `auth_id` desde `req.user.uid` (asume token decodificado por guard global).

| Método | Ruta | Body | Resumen |
|---|---|---|---|
| GET | `/cart` | — | Obtener carrito del usuario actual. |
| POST | `/cart/items` | `AddCartItemDto` | Agregar item al carrito. |
| PATCH | `/cart/items` | `UpdateCartItemDto` | Actualizar item (cantidad / talle / color). |
| DELETE | `/cart/items` | `{ productId, size, color }` | Quitar item del carrito (HTTP 200). |
| POST | `/cart/merge` | `MergeCartDto` | Fusionar carrito local (guest) con el del usuario logueado. |

> Archivo: [`modules/cart/controllers/cart.controller.ts`](../../eb-back/src/modules/cart/controllers/cart.controller.ts)

---

## 📩 Mail — `modules/mail`

No expone endpoints HTTP propios. Procesa jobs de BullMQ:
- `forgot-password.processor.ts`
- `temporal-credentials.processor.ts`
- `security-notifications.processor.ts`

> Disparados por otros services (ej. `ClientService.sendPasswordResetEmail`).

---

## Resumen rápido por recurso (cheat-sheet)

| Recurso | Endpoints |
|---|---|
| auth (Firebase) | POST + PATCH `/firebase-auth` |
| client | 7 endpoints en `/client/*` |
| worker | 5 endpoints CRUD en `/workers` |
| product | 6 endpoints en `/products` |
| category | 3 endpoints en `/categories` |
| cart | 5 endpoints en `/cart` |

**Total visible: 28 endpoints HTTP.**

---

## Pendientes detectados (a confirmar con Gastón)

- `PATCH /client/client-admin/:id` → marcado `@Public()`, debería ser ADMIN.
- `POST /products`, `PATCH /products/:id`, `PATCH /categories/*` → con `@AuthRoles(ADMIN)` comentado y `@Public()` puesto. Revisar antes de prod.
- `PATCH /products/:id/stock/:stock` → usa `@Param('idVariant')` pero la ruta declara `:id` — posible bug.
- `CartController` no tiene `@ApiTags` ni `@ApiBearerAuth` explícitos; comportamiento depende de configuración global de guards.
