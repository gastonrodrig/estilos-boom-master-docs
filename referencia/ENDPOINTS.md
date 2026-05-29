# ENDPOINTS - indice del backend

> Tabla maestra de los endpoints HTTP expuestos por `eb-back`.
> La IA debe consultar este archivo en el paso 02 antes de crear o extender endpoints.
>
> Convenciones:
> - Public: endpoint marcado con `@Public()`.
> - Bearer: documentado con `@ApiBearerAuth('firebase-auth')`.
> - Role: restringido con `@AuthRoles(...)`.
> - Default guard: no tiene `@Public()` ni `@AuthRoles`; queda protegido por el `FirebaseAuthGuard` global si aplica.

---

## Como se mantiene

- El paso 09 actualiza esta tabla si se agregan, modifican o eliminan endpoints.
- Si hay inconsistencia con el codigo real, el codigo gana y este archivo se corrige antes de seguir.
- Revisar tambien orden de rutas cuando existan comodines como `/:id`.

---

## Auth transversal - `auth`

Base: `/auth`

| Metodo | Ruta | Auth | Body / DTO | Resumen |
|---|---|---|---|---|
| POST | `/auth/sync` | Default guard | `req.user` | Sincroniza el usuario Firebase autenticado con la base local. |

Archivo: [`auth/controllers/auth.controller.ts`](../../eb-back/src/auth/controllers/auth.controller.ts)

---

## Firebase Auth - `modules/firebase`

Base: `/firebase-auth`

| Metodo | Ruta | Auth | Body / DTO | Resumen |
|---|---|---|---|---|
| POST | `/firebase-auth` | Public | `CreateFirebaseUserDto` | Registra un usuario con email/password en Firebase. |
| PATCH | `/firebase-auth/:uid` | Public | `UpdateFirebaseUserDto` | Actualiza el correo de un usuario Firebase. |

Archivo: [`modules/firebase/controllers/auth.controller.ts`](../../eb-back/src/modules/firebase/controllers/auth.controller.ts)

---

## Clientes - `modules/user` (`ClientController`)

Base: `/client`

| Metodo | Ruta | Auth | Body / DTO | Resumen |
|---|---|---|---|---|
| GET | `/client/validate-email/:email` | Public | - | Valida si un correo ya esta registrado. |
| PATCH | `/client/reset-password-flag/:uid` | Bearer + Role ADMIN/CLIENT | - | Resetea `needs_password_change`. |
| POST | `/client/forgot-password` | Public | `RequestPasswordResetDto` | Envia enlace de reseteo de contrasena. |
| PATCH | `/client/extra-data/:uid` | Bearer + Role CLIENT | `UpdateExtraDataDto` | Actualiza datos extra del cliente por UID Firebase. |
| POST | `/client/client-admin` | Bearer + Role ADMIN | `CreateClientAdminDto` | Crea un cliente desde el panel admin. |
| GET | `/client/customers-paginated` | Bearer + Role ADMIN | query: `limit, offset, search, sortField, sortOrder, clientType` | Lista clientes paginados. |
| PATCH | `/client/client-admin/:id` | Bearer + Role ADMIN | `UpdateClientAdminDto` | Actualiza un cliente por ID. |
| GET | `/client/my-addresses` | Bearer | - | Obtiene direcciones del usuario autenticado. |

Archivo: [`modules/user/controllers/client.controller.ts`](../../eb-back/src/modules/user/controllers/client.controller.ts)

---

## Usuarios y roles - `modules/user` (`UserController`)

Base: `/client/users`

| Metodo | Ruta | Auth | Body / DTO | Resumen |
|---|---|---|---|---|
| GET | `/client/users` | Public | - | Lista usuarios del sistema. |
| GET | `/client/users/roles-permissions` | Bearer + Role ADMIN | - | Obtiene roles y permisos. |
| POST | `/client/users/roles-permissions` | Bearer + Role ADMIN | `{ name, permissions }` | Crea un rol. |
| PATCH | `/client/users/roles-permissions/:name` | Bearer + Role ADMIN | `{ permissions }` | Actualiza permisos de un rol. |

Archivo: [`modules/user/controllers/user.controller.ts`](../../eb-back/src/modules/user/controllers/user.controller.ts)

---

## Trabajadores - `modules/user` (`WorkerController`)

Base: `/workers`

| Metodo | Ruta | Auth | Body / DTO | Resumen |
|---|---|---|---|---|
| POST | `/workers` | Public | `CreateWorkerDto` | Crea trabajador. |
| GET | `/workers` | Public | - | Lista trabajadores. |
| GET | `/workers/:id` | Bearer + Role ADMIN | - | Obtiene trabajador por ID. |
| PATCH | `/workers/:id` | Bearer + Role ADMIN | `UpdateWorkerDto` | Actualiza trabajador. |
| DELETE | `/workers/:id` | Bearer + Role ADMIN | - | Elimina trabajador. |

Archivo: [`modules/user/controllers/worker.controller.ts`](../../eb-back/src/modules/user/controllers/worker.controller.ts)

---

## Productos - `modules/product` (`ProductController`)

Base: `/products`

| Metodo | Ruta | Auth | Body / DTO | Resumen |
|---|---|---|---|---|
| POST | `/products` | Public | `multipart/form-data`: `name`, `sku`, `base_price`, `id_category`, `gender`, `origin_type`, `variants`, `files[]`, opcionales tecnicos | Crea producto con variantes e imagenes. |
| GET | `/products` | Public | query: `category, gender, season, maxPrice, colors, limit, offset` | Lista productos con filtros. |
| PATCH | `/products/:id` | Public | `multipart/form-data` con campos opcionales | Actualiza producto, imagenes y variantes. |
| GET | `/products/:id` | Public | - | Obtiene detalle de producto. |
| PATCH | `/products/:idVariant/stock/:stock` | Public | params | Actualiza stock fisico de variante. |
| DELETE | `/products/:id` | Public | - | Desactiva producto (`is_active = false`). |
| POST | `/products/variants` | Public | `CreateVariantDto` | Crea variante independiente. |
| PATCH | `/products/:idVariant/min-stock` | Public | `{ min_stock_alert }` | Actualiza umbral de stock minimo. |

Archivo: [`modules/product/controllers/product.controller.ts`](../../eb-back/src/modules/product/controllers/product.controller.ts)

---

## Categorias - `modules/product` (`CategoryController`)

Base: `/categories`

| Metodo | Ruta | Auth | Body / DTO | Resumen |
|---|---|---|---|---|
| POST | `/categories` | Public | `CreateCategoryDto` | Crea categoria. |
| GET | `/categories` | Public | - | Lista categorias activas. |
| PATCH | `/categories/:id` | Public | `CreateCategoryDto` | Actualiza categoria. |

Archivo: [`modules/product/controllers/category.controller.ts`](../../eb-back/src/modules/product/controllers/category.controller.ts)

---

## Carrito - `modules/cart`

Base: `/cart`. Controller con `@ApiBearerAuth('firebase-auth')` y `@AuthRoles(Roles.CLIENT)`.

| Metodo | Ruta | Auth | Body / DTO | Resumen |
|---|---|---|---|---|
| GET | `/cart` | Bearer + Role CLIENT | - | Obtiene carrito del usuario autenticado. |
| POST | `/cart/items` | Bearer + Role CLIENT | `AddCartItemDto` | Agrega item. |
| PATCH | `/cart/items` | Bearer + Role CLIENT | `UpdateCartItemDto` | Actualiza item. |
| DELETE | `/cart/items` | Bearer + Role CLIENT | `{ productId, size, color }` | Quita item. |
| POST | `/cart/merge` | Bearer + Role CLIENT | `MergeCartDto` | Fusiona carrito invitado con carrito del usuario. |

Archivo: [`modules/cart/controllers/cart.controller.ts`](../../eb-back/src/modules/cart/controllers/cart.controller.ts)

---

## Insumos - `modules/supplie`

Base: `/supplies`

| Metodo | Ruta | Auth | Body / DTO | Resumen |
|---|---|---|---|---|
| GET | `/supplies` | Public | - | Lista catalogo de insumos. |
| GET | `/supplies/:id` | Public | - | Obtiene detalle de insumo. |
| POST | `/supplies` | Public | `CreateSupplyDto` | Crea insumo. |
| PATCH | `/supplies/:id` | Public | `UpdateSupplyDto` | Actualiza insumo. |
| PATCH | `/supplies/:id/status` | Public | `{ is_active }` | Suspende o reactiva insumo. |

Archivo: [`modules/supplie/controller/supplie.controller.ts`](../../eb-back/src/modules/supplie/controller/supplie.controller.ts)

---

## Proveedores - `modules/supplier`

Base: `/suppliers`

| Metodo | Ruta | Auth | Body / DTO | Resumen |
|---|---|---|---|---|
| POST | `/suppliers` | Public | `CreateSupplierDto` | Crea proveedor. |
| GET | `/suppliers` | Public | query: `search, status` | Lista proveedores con filtros. |
| GET | `/suppliers/ranking` | Public | query: `limit` | Obtiene ranking sugerido. |
| GET | `/suppliers/:id/ficha` | Public | - | Obtiene ficha detallada. |
| GET | `/suppliers/:id` | Public | - | Obtiene proveedor por ID. |
| PATCH | `/suppliers/:id` | Public | `UpdateSupplierDto` | Actualiza proveedor. |
| DELETE | `/suppliers/:id` | Public | - | Desactiva proveedor. |

Archivo: [`modules/supplier/controller/suppliers.controller.ts`](../../eb-back/src/modules/supplier/controller/suppliers.controller.ts)

---

## Talleres - `modules/workshop`

Base: `/workshops`

| Metodo | Ruta | Auth | Body / DTO | Resumen |
|---|---|---|---|---|
| POST | `/workshops` | Public | `CreateWorkshopDto` | Crea taller. |
| GET | `/workshops` | Public | query: `search, status` | Lista talleres. |
| GET | `/workshops/:id` | Public | - | Obtiene taller por ID. |
| PATCH | `/workshops/:id` | Public | `UpdateWorkshopDto` | Actualiza taller. |
| DELETE | `/workshops/:id` | Public | - | Desactiva taller. |

Archivo: [`modules/workshop/controller/workshop.controller.ts`](../../eb-back/src/modules/workshop/controller/workshop.controller.ts)

---

## Inventario - `modules/inventory` (`InventoryController`)

Base: `/inventory`

| Metodo | Ruta | Auth | Body / DTO | Resumen |
|---|---|---|---|---|
| POST | `/inventory/warehouses/seed` | Public | - | Crea almacenes por defecto. |
| GET | `/inventory/warehouses` | Public | - | Lista almacenes activos. |
| GET | `/inventory/stock/:variantId` | Public | - | Obtiene stock por variante distribuido por almacen. |
| GET | `/inventory/kardex/:variantId` | Public | - | Obtiene kardex de variante. |
| POST | `/inventory/movements` | Public | `{ id_variant, id_warehouse, id_worker, type, quantity, reason }` | Registra movimiento manual. |
| GET | `/inventory/transfers` | Public | - | Lista transferencias internas. |
| POST | `/inventory/transfers` | Public | `{ code, id_source_warehouse, id_target_warehouse, id_sender_worker, items[] }` | Crea transferencia. |
| PATCH | `/inventory/transfers/:id/complete` | Public | `{ id_worker_receiver }` | Completa transferencia y mueve stock. |
| GET | `/inventory/movements` | Public | - | Lista movimientos de inventario. |

Archivo: [`modules/inventory/controller/inventory.controller.ts`](../../eb-back/src/modules/inventory/controller/inventory.controller.ts)

---

## Pre-ordenes de compra - `modules/inventory` (`PrePurchaseOrdersController`)

Base: `/pre-purchase-orders`

| Metodo | Ruta | Auth | Body / DTO | Resumen |
|---|---|---|---|---|
| POST | `/pre-purchase-orders` | Public | `CreatePrePurchaseOrderDto` | Crea pre-orden de compra. |
| PATCH | `/pre-purchase-orders/:id/quote` | Public | `UpdateSupplierQuoteDto` | Registra cotizacion de proveedor. |
| POST | `/pre-purchase-orders/:id/convert` | Public | `ConvertPrePurchaseOrderDto` | Selecciona ganador y genera orden de compra. |
| GET | `/pre-purchase-orders` | Public | query: `type` | Lista precompras. |
| GET | `/pre-purchase-orders/:id` | Public | - | Obtiene detalle de precompra. |
| PATCH | `/pre-purchase-orders/:id/status` | Public | `{ status }` | Actualiza estado de pre-orden. |

Archivo: [`modules/inventory/controller/prepurchase.controller.ts`](../../eb-back/src/modules/inventory/controller/prepurchase.controller.ts)

---

## Ordenes de compra - `modules/inventory` (`PurchaseOrdersController`)

Base: `/purchase-orders`

| Metodo | Ruta | Auth | Body / DTO | Resumen |
|---|---|---|---|---|
| POST | `/purchase-orders` | Public | `CreatePurchaseOrderDto` | Crea orden de compra. |
| GET | `/purchase-orders` | Public | - | Lista ordenes de compra. |
| GET | `/purchase-orders/:id` | Public | - | Obtiene detalle de orden. |
| PATCH | `/purchase-orders/:id/status` | Public | `UpdateOrderStatusDto` | Actualiza estado de orden. |
| GET | `/purchase-orders/simulate-ranking` | Public | query: `supplierId, variantId, price` | Simula ranking. |
| PATCH | `/purchase-orders/:id/start-quality-check` | Public | `{ preOrderId }` | Inicia control de calidad. |
| PATCH | `/purchase-orders/:id/approve` | Public | `{ quality_rating, workerId }` | Aprueba e impacta inventario. |
| PATCH | `/purchase-orders/:id/extend` | Public | `{ newDate, reason }` | Extiende fecha de entrega. |

Archivo: [`modules/inventory/controller/purchase-orders.controller.ts`](../../eb-back/src/modules/inventory/controller/purchase-orders.controller.ts)

Nota: `GET /purchase-orders/simulate-ranking` esta declarado despues de `GET /purchase-orders/:id`; validar en runtime que no quede absorbido por `:id`.

---

## Ordenes de produccion - `modules/production`

Base: `/production-orders`

| Metodo | Ruta | Auth | Body / DTO | Resumen |
|---|---|---|---|---|
| POST | `/production-orders` | Default guard | `CreateProductionOrderDto` | Crea orden de produccion. |
| GET | `/production-orders` | Default guard | - | Lista ordenes de produccion. |
| GET | `/production-orders/:id` | Default guard | - | Obtiene detalle de orden. |
| PATCH | `/production-orders/:id/quote` | Default guard | `UpdateWorkshopQuoteDto` | Registra cotizacion de taller. |
| PATCH | `/production-orders/:id/confirm` | Default guard | `ConfirmWorkshopDto` | Confirma taller ganador. |
| PATCH | `/production-orders/:id/status` | Default guard | `UpdateProductionStatusDto` | Actualiza estado de orden. |
| PATCH | `/production-orders/:id/substate` | Default guard | `{ step }` | Actualiza sub-estado del taller. |

Archivo: [`modules/production/controller/production.controller.ts`](../../eb-back/src/modules/production/controller/production.controller.ts)

---

## Mail - `modules/mail`

No expone endpoints HTTP. Procesa jobs BullMQ:
- `forgot-password.processor.ts`
- `temporal-credentials.processor.ts`
- `security-notifications.processor.ts`

---

## Pagos Yape - `modules/payment`

Base: `/payments`

| Metodo | Ruta | Auth | Body / DTO | Resumen |
|---|---|---|---|---|
| POST | `/payments` | Bearer + Role CLIENT | `CreatePaymentDto` | Registra un nuevo pago Yape pendiente de verificacion. |
| GET | `/payments/pending` | Bearer + Role ADMIN | - | Lista todos los pagos con estado `PENDIENTE`, ordenados por `created_at`. |
| GET | `/payments/summary` | Bearer + Role ADMIN | - | Devuelve metricas: `pending`, `verified_today`, `rejected`, `total_verified_amount`. |
| PATCH | `/payments/:id/confirm` | Bearer + Role ADMIN | - | Confirma el pago: valida que no haya otro `VERIFICADO` con el mismo numero de operacion, setea `VERIFICADO` + `verified_at`. |
| PATCH | `/payments/:id/reject` | Bearer + Role ADMIN | - | Rechaza el pago: setea `RECHAZADO` + `rejected_at`. |

Archivo: [`modules/payment/controllers/payment.controller.ts`](../../eb-back/src/modules/payment/controllers/payment.controller.ts)

Nota: la validacion de formato (14 digitos numericos) y duplicados se hace en el frontend (`buildPaymentRows`). La validacion de duplicados en `VERIFICADO` se hace en el backend al confirmar.

---

## Resumen rapido por recurso

| Recurso | Endpoints |
|---|---:|
| auth transversal | 1 |
| firebase-auth | 2 |
| client | 8 |
| client/users | 4 |
| workers | 5 |
| products | 8 |
| categories | 3 |
| cart | 5 |
| supplies | 5 |
| suppliers | 7 |
| workshops | 5 |
| inventory | 9 |
| pre-purchase-orders | 6 |
| purchase-orders | 8 |
| production-orders | 7 |
| payments | 5 |

**Total visible en controladores registrados / existentes: 88 endpoints HTTP.**

---

## Pendientes detectados

- Muchos endpoints administrativos siguen `@Public()` para pruebas locales (`products`, `categories`, `supplies`, `suppliers`, `workshops`, `inventory`, purchase flows). Antes de produccion, decidir roles y reemplazar por `@ApiBearerAuth` + `@AuthRoles`.
- `production-orders` no declara `@Public()`, `@ApiBearerAuth` ni `@AuthRoles`; depende del guard global y no queda documentado en Swagger como Bearer.
- Validar orden de rutas en `purchase-orders.controller.ts`: `GET ':id'` aparece antes que `GET 'simulate-ranking'`.
