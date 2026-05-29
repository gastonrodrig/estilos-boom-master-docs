# DATA_MODEL - schemas y colecciones MongoDB

> Mapa de las colecciones Mongo usadas por `eb-back`.
> La IA debe consultar este archivo antes de definir un schema nuevo o agregar campos.
>
> Convenciones reales del codigo:
> - Colecciones con `collection` explicito en PascalCase singular (`User`, `ProductVariant`, `PurchaseOrder`, etc.).
> - La mayoria de campos de backend/DB estan en snake_case.
> - Existen excepciones heredadas o embebidas (`CartItem.productId`, `ProductionSupplyItem.unitConsumption`, `createdAt` en schemas con `timestamps: true`).

---

## Como se mantiene

- El paso 09 actualiza este archivo si se crea, modifica o elimina un schema.
- Si el codigo y este documento divergen, el codigo gana y este documento se corrige.

---

## User

`modules/user/schemas/user.schema.ts` - coleccion `User`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `email` | string | required, unique |
| `auth_id` | string | required, unique |
| `phone` | string | - |
| `first_name` | string | - |
| `last_name` | string | - |
| `document_type` | string | - |
| `document_number` | string | unique, sparse |
| `role` | enum `Roles` | - |
| `status` | string | default `"Activo"` |

---

## Role

`modules/user/schemas/role.schema.ts` - coleccion `Role`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `name` | string | required, unique |
| `permissions` | string[] | default `[]` |
| `is_active` | boolean | default `true` |

---

## Client

`modules/user/schemas/client.schema.ts` - coleccion `Client`, timestamp `registered_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `id_user` | ObjectId -> `User` | required, unique |
| `address` | string | - |
| `client_type` | string | default `"Persona"` |
| `created_by_admin` | boolean | default `false` |
| `is_extra_data_completed` | boolean | default `false` |
| `needs_password_change` | boolean | default `true` |
| `profile_picture` | string | - |

---

## ClientCompany

`modules/user/schemas/client-company.schema.ts` - coleccion `ClientCompany`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `id_client` | ObjectId -> `Client` | required, unique |
| `company_name` | string | required |
| `contact_name` | string | required |

---

## ClientAddress

`modules/user/schemas/client-address.schema.ts` - coleccion `ClientAddress`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `id_client` | ObjectId -> `Client` | required |
| `address` | string | required |
| `city` | string | - |
| `state` | string | - |
| `postal_code` | string | - |
| `country` | string | - |
| `is_default` | boolean | default `false` |

---

## Worker

`modules/user/schemas/worker.schema.ts` - coleccion `Worker`, timestamp `hired_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `id_user` | ObjectId -> `User` | required, unique |
| `role` | string | required |
| `employment_status` | string | default `"Activo"` |

---

## Product

`modules/product/schemas/product.schema.ts` - coleccion `Product`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `name` | string | required |
| `description` | string | - |
| `sku` | string | required, unique |
| `base_price` | number | required |
| `is_active` | boolean | default `true` |
| `is_best_seller` | boolean | default `false` |
| `is_new_in` | boolean | default `true` |
| `images` | string[] | - |
| `gender` | string | required, enum `MUJER`, `HOMBRE`, `UNISEX` |
| `style_type` | string | - |
| `composition` | string | - |
| `season` | string | - |
| `highlights` | string[] | - |
| `technical_details` | Map<string,string> | - |
| `custom_size_guide_url` | string | - |
| `id_category` | ObjectId -> `Category` | required |
| `origin_type` | string | required, enum `RETAIL`, default `RETAIL` |

---

## ProductVariant

`modules/product/schemas/product-variant.schema.ts` - coleccion `ProductVariant`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `size` | string | required |
| `color` | `{ name: string; hex: string }` | required, subdocumento sin `_id` |
| `stock` | number | default `0` |
| `physical_stock` | number | default `0` |
| `reserved_stock` | number | default `0` |
| `min_stock_alert` | number | default `10` |
| `sku_variant` | string | required, unique |
| `id_product` | ObjectId -> `Product` | required |

Virtual: `calculated_available = physical_stock - reserved_stock`.

---

## Category

`modules/product/schemas/category.schema.ts` - coleccion `Category`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `name` | string | required, unique |
| `description` | string | - |
| `status` | boolean | default `true` |
| `image` | string | - |

---

## Cart

`modules/cart/schemas/cart.schema.ts` - coleccion `Cart`, timestamps default Mongoose (`createdAt` / `updatedAt`).

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `auth_id` | string | required, unique, indexed |
| `items` | `CartItem[]` | default `[]` |

### CartItem

`modules/cart/schemas/cart-item.schema.ts` - subdocumento sin `_id`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `productId` | string | required |
| `name` | string | required |
| `price` | number | required, min `0` |
| `quantity` | number | required, min `1` |
| `size` | string | required |
| `color` | string | required |
| `image` | string | default `null` |

---

## Supply

`modules/supplie/schema/supplie.schema.ts` - coleccion `Supply`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `name` | string | required, unique |
| `unit` | string | required, enum `metros`, `unidades`, `rollos`, `conos` |
| `is_active` | boolean | default `true` |
| `category` | string | required, enum de categorias de insumo |
| `notes` | string | - |

---

## Supplier

`modules/supplier/schema/supplier.schema.ts` - coleccion `Supplier`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `name_company` | string | required |
| `ruc` | string | required, unique |
| `contact_person` | string | - |
| `email` | string | - |
| `phone` | string | - |
| `address` | string | - |
| `status` | boolean | default `true` |
| `rating` | number | default `0` |
| `total_orders` | number | default `0` |
| `on_time_delivery_rate` | number | default `0` |
| `specialization_score` | number | default `0` |
| `incidence_rate` | number | default `0` |
| `price_score` | number | default `0` |
| `final_rating` | number | default `0` |

---

## Workshop

`modules/workshop/schema/workshop.schema.ts` - coleccion `Workshop`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `name_company` | string | required |
| `ruc` | string | required, unique |
| `contact_person` | string | - |
| `email` | string | - |
| `phone` | string | - |
| `address` | string | - |
| `specialty` | string | required |
| `weekly_capacity` | number | default `0` |
| `operating_status` | string | enum `AVAILABLE`, `LIMITED`, `SATURATED`, `INACTIVE`; default `AVAILABLE` |
| `status` | boolean | default `true` |
| `rating` | number | default `0` |
| `total_orders` | number | default `0` |
| `on_time_delivery_rate` | number | default `0` |
| `incidence_rate` | number | default `0` |
| `final_rating` | number | default `0` |

---

## Warehouse

`modules/inventory/schema/warehouse.schema.ts` - coleccion `Warehouse`, timestamps default Mongoose (`createdAt` / `updatedAt`).

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `name` | string | required, unique |
| `is_active` | boolean | default `true` |

---

## WarehouseStock

`modules/inventory/schema/warehouse-stock.schema.ts` - coleccion `WarehouseStock`, timestamps default Mongoose (`createdAt` / `updatedAt`).

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `id_warehouse` | ObjectId -> `Warehouse` | required |
| `id_variant` | ObjectId -> `ProductVariant` | required |
| `stock` | number | required, default `0` |

---

## InventoryMovement

`modules/inventory/schema/inventoryMovement.schema.ts` - coleccion `InventoryMovement`, timestamp `created_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `id_variant` | ObjectId -> `ProductVariant` | required |
| `id_warehouse` | ObjectId -> `Warehouse` | required |
| `id_purchase_order` | ObjectId -> `PurchaseOrder` | - |
| `id_worker` | ObjectId -> `Worker` | required |
| `type` | string | required, enum de movimientos |
| `quantity` | number | required |
| `previous_stock` | number | required |
| `new_stock` | number | required |
| `reason` | string | - |

---

## InventoryTransfer

`modules/inventory/schema/inventoryTransfer.schema.ts` - coleccion `InventoryTransfer`, timestamp `created_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `code` | string | required, unique |
| `id_source_warehouse` | ObjectId -> `Warehouse` | required |
| `id_target_warehouse` | ObjectId -> `Warehouse` | required |
| `id_sender_worker` | ObjectId -> `Worker` | required |
| `id_receiver_worker` | ObjectId -> `Worker` | - |
| `items` | `{ id_variant, quantity }[]` | required |
| `status` | string | enum `PENDIENTE`, `CONFIRMADO`, `RECHAZADO`, `CON_INCIDENCIA`, `ANULADO`; default `PENDIENTE` |
| `type` | string | default `TRANSFERENCIA` |
| `reason` | string | default `Reposicion de stock` |

---

## PrePurchaseOrder

`modules/inventory/schema/prepurchaseOrder.schema.ts` - coleccion `PrePurchaseOrder`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `pre_order_number` | string | required, unique |
| `type` | string | enum `ABASTECIMIENTO`, default `ABASTECIMIENTO` |
| `id_worker` | ObjectId -> `Worker` | required |
| `base_items` | `PurchaseOrderItem[]` | required |
| `quotes` | `SupplierQuote[]` | - |
| `status` | string | enum `SOLICITANDO`, `COMPARANDO`, `CONVERTIDA`, `EN_REVISION`, `COMPLETADA`; default `SOLICITANDO` |
| `notes` | string | - |
| `id_purchase_order` | ObjectId -> `PurchaseOrder` | - |

### PurchaseOrderItem (embebido)

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `id_variant` | ObjectId -> `ProductVariant` | required |
| `quantity` | number | required, min `1` |
| `unit_cost` | number | required |

### SupplierQuote (embebido)

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `onModel` | string | required, enum `Supplier` |
| `id_agent` | ObjectId refPath `quotes.onModel` | required |
| `items` | `PurchaseOrderItem[]` | - |
| `total_amount` | number | - |
| `ranking_score` | number | - |
| `quote_status` | string | default `PENDIENTE` |

---

## PurchaseOrder

`modules/inventory/schema/purchaseOrder.schema.ts` - coleccion `PurchaseOrder`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `order_number` | string | required, unique |
| `onModel` | string | required, enum `Supplier`, `Workshop`; default `Supplier` |
| `id_supplier` | ObjectId refPath `onModel` | required |
| `id_worker` | ObjectId -> `Worker` | required |
| `items` | `PurchaseOrderItem[]` | required |
| `total_amount` | number | required |
| `status` | string | enum `PENDIENTE`, `EN_REVISION`, `COMPLETADA`, `CANCELADA`; default `PENDIENTE` |
| `notes` | string | - |
| `delivery_date_estimated` | Date | - |
| `delivery_date_actual` | Date | - |
| `quality_rating` | number | - |
| `shipping_cost` | number | - |

---

## ProductionOrder

`modules/production/schema/production-order.schema.ts` - coleccion `ProductionOrder`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `order_number` | string | required, unique |
| `pre_order_number` | string | required, unique |
| `id_worker` | ObjectId -> `Worker` | required |
| `id_winner_workshop` | ObjectId -> `Workshop` | - |
| `base_items` | `ProductionVariantItem[]` | required |
| `supplies` | `ProductionSupplyItem[]` | default `[]` |
| `quotes` | `WorkshopQuote[]` | default `[]` |
| `total_amount` | number | default `0` |
| `status` | string | enum `CONTACTO_INICIAL`, `COMPARANDO`, `EN_PRODUCCION`, `CONTROL_CALIDAD`, `COMPLETADA`, `RECHAZADA`; default `CONTACTO_INICIAL` |
| `history` | `StatusHistoryItem[]` | default `[]` |
| `sub_states` | `SubStateHistoryItem[]` | default `[]` |
| `observations` | string | - |
| `delivery_date_estimated` | Date | - |

### ProductionVariantItem (embebido)

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `id_variant` | ObjectId -> `ProductVariant` | required |
| `quantity` | number | required, min `1` |
| `unit_cost` | number | default `0` |

### ProductionSupplyItem (embebido)

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `id` | string | required |
| `name` | string | required |
| `unitConsumption` | number | required |
| `totalQuantity` | number | required |
| `theoreticalQuantity` | number | - |
| `unit` | string | required |

### WorkshopQuote (embebido)

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `id_agent` | ObjectId -> `Workshop` | required |
| `items` | `ProductionVariantItem[]` | default `[]` |
| `total_amount` | number | default `0` |
| `quote_status` | string | enum `PENDIENTE`, `SELECCIONADO`, `RECHAZADO`; default `PENDIENTE` |

---

## Payment

`modules/payment/schemas/payment.schema.ts` - coleccion `Payment`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `order_number` | string | required, unique |
| `id_client` | string | required |
| `client_name` | string | required |
| `amount_requested` | number | required, min `0` |
| `yape_operation_number` | string | required |
| `status` | enum `PaymentStatus` | required, default `PENDIENTE` |
| `verified_at` | Date | - |
| `rejected_at` | Date | - |

Enum `PaymentStatus`: `PENDIENTE` | `VERIFICADO` | `RECHAZADO`.

Nota de diseno: `order_number` y `client_name` son denormalizados (sin FK a `Order`) porque el modulo de ordenes de venta aun no existe. Se revisara cuando se construya ese modulo.

---

## Relaciones principales

```text
User (1) -> Client (1) -> ClientCompany (1)
Client (1) -> ClientAddress (N)
User (1) -> Worker (1)
Role guarda permisos por nombre

Category (1) -> Product (N) -> ProductVariant (N)
Cart se vincula a User por auth_id

Supplier -> PrePurchaseOrder.quotes -> PurchaseOrder
Warehouse -> WarehouseStock -> ProductVariant
InventoryMovement referencia ProductVariant, Warehouse, Worker y opcionalmente PurchaseOrder
InventoryTransfer mueve ProductVariant entre Warehouse

Workshop -> ProductionOrder.quotes / id_winner_workshop
ProductionOrder produce ProductVariant y consume supplies embebidos

Payment almacena order_number y client_name denormalizados (modulo Order pendiente)
```

---

## Pendientes detectados

- `Cart`, `Warehouse` y `WarehouseStock` usan `timestamps: true`, por lo que generan `createdAt`/`updatedAt` en camelCase; el resto usa `created_at`/`updated_at`.
- `CartItem.productId`, `SupplierQuote.onModel`, `PurchaseOrder.onModel` y campos de `ProductionSupplyItem` mezclan camelCase dentro del backend.
- `Payment.order_number` y `Payment.client_name` son denormalizados; cuando se construya el modulo de ordenes de venta se debe agregar FK y migrar.
