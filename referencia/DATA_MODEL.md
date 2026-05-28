# DATA_MODEL — schemas y colecciones MongoDB

> Mapa de **todas las colecciones de Mongo** usadas por `eb-back`.
> **La IA debe consultar este archivo antes de definir un schema nuevo** — para no duplicar campos ni colecciones.
>
> Convenciones:
> - Colecciones en **PascalCase singular** (`User`, `Client`, `ProductVariant`, …) tal como están en el código.
> - Campos en **snake_case** (`first_name`, `created_at`, `id_user`).
> - Relaciones por `Types.ObjectId` con `ref:` apuntando a la clase Mongoose.

---

## Cómo se mantiene

- El paso 09 actualiza este archivo si se creó/modificó algún schema.
- Si el código y este doc divergen → el código gana, actualizar el doc.

---

## 👤 `User`

`modules/user/schemas/user.schema.ts` — colección `User`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `email` | string | required, unique |
| `auth_id` | string | required, unique (UID de Firebase) |
| `phone` | string | — |
| `first_name` | string | — |
| `last_name` | string | — |
| `document_type` | string | — |
| `document_number` | string | unique, sparse |
| `role` | enum `Roles` | — |
| `status` | string | default `"Activo"` |

> `User` es la identidad base. `Client` y `Worker` referencian a `User` por `id_user`.

---

## 🧑‍💼 `Client` (extiende User como cliente final)

`modules/user/schemas/client.schema.ts` — colección `Client`, timestamps `registered_at` (solo createdAt).

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `id_user` | ObjectId → `User` | required, unique |
| `address` | string | — |
| `client_type` | string | default `"Persona"` (valores: `Persona` / `Empresa`) |
| `created_by_admin` | boolean | default `false` |
| `is_extra_data_completed` | boolean | default `false` |
| `needs_password_change` | boolean | default `true` |
| `profile_picture` | string | URL en Firebase Storage |

---

## 🏢 `ClientCompany` (datos extra cuando `client_type = Empresa`)

`modules/user/schemas/client-company.schema.ts` — colección `ClientCompany`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones |
|---|---|---|
| `id_client` | ObjectId → `Client` | required, unique |
| `company_name` | string | required |
| `contact_name` | string | required |

---

## 🏠 `ClientAddress`

`modules/user/schemas/client-address.schema.ts` — colección `ClientAddress`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `id_client` | ObjectId → `Client` | required |
| `address` | string | required |
| `city` | string | — |
| `state` | string | — |
| `postal_code` | string | — |
| `country` | string | — |
| `is_default` | boolean | default `false` |

---

## 👷 `Worker`

`modules/user/schemas/worker.schema.ts` — colección `Worker`, timestamps `hired_at` (solo createdAt).

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `id_user` | ObjectId → `User` | required, unique |
| `role` | string | required |
| `employment_status` | string | default `"Activo"` |

---

## 🛍️ `Product`

`modules/product/schemas/product.schema.ts` — colección `Product`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `name` | string | required |
| `description` | string | — |
| `sku` | string | required, unique |
| `base_price` | number | required |
| `is_active` | boolean | default `true` |
| `is_best_seller` | boolean | default `false` |
| `is_new_in` | boolean | default `true` |
| `images` | string[] | URLs en Firebase Storage |
| `id_category` | ObjectId → `Category` | required |

---

## 🎨 `ProductVariant`

`modules/product/schemas/product-variant.schema.ts` — colección `ProductVariant`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones |
|---|---|---|
| `size` | string | required |
| `color` | string | required |
| `stock` | number | default `0` |
| `sku_variant` | string | required, unique |
| `id_product` | ObjectId → `Product` | required |

---

## 🏷️ `Category`

`modules/product/schemas/category.schema.ts` — colección `Category`, timestamps `created_at` / `updated_at`.

| Campo | Tipo | Restricciones / default |
|---|---|---|
| `name` | string | required, unique |
| `description` | string | — |
| `status` | boolean | default `true` |

---

## 🛒 `Cart`

`modules/cart/schemas/cart.schema.ts` — colección `Cart`, timestamps default Mongoose (`createdAt` / `updatedAt`).

| Campo | Tipo | Restricciones |
|---|---|---|
| `auth_id` | string | required, unique, indexed |
| `items` | `CartItem[]` | default `[]` (sub-doc embebido) |

### `CartItem` (sub-documento, `_id: false`)

| Campo | Tipo | Restricciones |
|---|---|---|
| `productId` | string | required |
| `name` | string | required |
| `price` | number | required, min 0 |
| `quantity` | number | required, min 1 |
| `size` | string | required |
| `color` | string | required |
| `image` | string | default `null` |

> ⚠️ `CartItem` usa **camelCase** (`productId`) a diferencia del resto del proyecto (`id_product`). Inconsistencia a evaluar.

---

## Relaciones (resumen visual)

```
User (1) ── (1) Client ── (1) ClientCompany
                ├── (N) ClientAddress
User (1) ── (1) Worker

Category (1) ── (N) Product ── (N) ProductVariant

Cart ──auth_id──> User.auth_id   (no FK directa, match por string)
```

---

## Pendientes detectados (a confirmar con Gastón)

- `CartItem.productId` está en camelCase, rompiendo convención snake_case del resto. Evaluar renombrar a `id_product`.
- `Worker.role` es `string` libre — podría ser un enum.
- `Cart` usa timestamps default Mongoose (`createdAt`/`updatedAt` camelCase). El resto del proyecto los renombra a `created_at`/`updated_at`. Estandarizar.
- No hay schema visible para órdenes/checkout. ¿Falta `Order`?
