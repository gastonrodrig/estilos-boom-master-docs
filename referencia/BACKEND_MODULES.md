# BACKEND_MODULES.md

> Proyecto `eb-back` - NestJS + MongoDB (Mongoose) + BullMQ + Firebase Admin.

---

## 1. Raiz

```text
eb-back/
├─ docs/
├─ src/
├─ test/
├─ Dockerfile
├─ nest-cli.json
├─ package.json / package-lock.json
├─ tsconfig.build.json
└─ tsconfig.json
```

Archivos locales/generados como `.env`, `dist/` y `node_modules/` no se toman como fuente de verdad documental.

---

## 2. `src/`

```text
src/
├─ auth/             autenticacion/autorizacion transversal
├─ config/           carga de variables de entorno
├─ core/             constantes, filtros, interceptores, interfaces y utils
├─ modules/          modulos de negocio
├─ app.module.ts     ensambla modulos y guards globales
└─ main.ts           bootstrap, CORS, pipes, Swagger
```

### `auth/`

- `decorators/` -> `@Public()`, `@AuthRoles(...)`, metadata de roles.
- `guards/` -> `FirebaseAuthGuard`, `RolesGuard`.
- `services/` -> sync/validacion de usuario.
- `controllers/auth.controller.ts` -> `POST /auth/sync`.
- `auth.module.ts`.

### `core/`

- `common/` -> codigos compartidos.
- `constants/` -> `Roles` y constantes globales.
- `filters/` -> filtros HTTP.
- `interceptors/` -> logging.
- `interfaces/` -> tipos compartidos.
- `utils/` -> helpers reutilizables.

---

## 3. Modulos actuales

| Modulo | Estado | Responsabilidad |
|---|---|---|
| `cart` | registrado | Carrito de cliente autenticado. |
| `firebase` | registrado | Gestion de usuarios Firebase. |
| `inventory` | registrado | Almacenes, stock, movimientos, transferencias, precompras y ordenes de compra. |
| `mail` | registrado | Jobs BullMQ de correos. |
| `payment` | carpeta vacia | No registrado en `app.module.ts`. |
| `product` | registrado | Productos, variantes y categorias. |
| `production` | registrado | Ordenes de produccion y cotizaciones de talleres. |
| `supplie` | registrado | Catalogo de insumos. |
| `supplier` | registrado | Proveedores y ranking. |
| `user` | registrado | Clientes, trabajadores, roles y direcciones. |
| `workshop` | registrado | Talleres de produccion. |

`app.module.ts` importa: `AuthModule`, `MailModule`, `ProductModule`, `UserModule`, `FirebaseModule`, `CartModule`, `SupplyModule`, `InventoryModule`, `SupplierModule`, `WorkshopModule`, `ProductionModule`.

---

## 4. Estructura interna real

El proyecto convive con dos variantes de nombres de carpeta:

```text
modules/<dominio>/
├─ controller/ o controllers/
├─ service/ o services/
├─ dto/ o dtos/
├─ schema/ o schemas/
├─ enum/ o enums/
└─ <dominio>.module.ts
```

Ejemplos:

| Modulo | Controller | Service | DTO | Schema |
|---|---|---|---|---|
| `user` | `controllers/` | `services/` | `dtos/` | `schemas/` |
| `product` | `controllers/` | `services/` | `dto/` | `schemas/` |
| `cart` | `controllers/` | `services/` | `dto/` | `schemas/` |
| `inventory` | `controller/` | `service/` | `dto/` | `schema/` |
| `production` | `controller/` | `service/` | `dto/` | `schema/` |
| `supplier` | `controller/` | `service/` | `dto/` | `schema/` |
| `supplie` | `controller/` | `service/` | `dto/` | `schema/` |
| `workshop` | `controller/` | `service/` | `dto/` | `schema/` |

Al crear codigo nuevo, seguir el estilo del modulo donde se esta trabajando. Si se crea un modulo desde cero, preferir plural consistente: `controllers/`, `services/`, `dto/`, `schemas/`.

---

## 5. Controladores por modulo

| Modulo | Controller | Base |
|---|---|---|
| `auth` | `auth/controllers/auth.controller.ts` | `/auth` |
| `firebase` | `modules/firebase/controllers/auth.controller.ts` | `/firebase-auth` |
| `user` | `client.controller.ts` | `/client` |
| `user` | `user.controller.ts` | `/client/users` |
| `user` | `worker.controller.ts` | `/workers` |
| `product` | `product.controller.ts` | `/products` |
| `product` | `category.controller.ts` | `/categories` |
| `cart` | `cart.controller.ts` | `/cart` |
| `supplie` | `supplie.controller.ts` | `/supplies` |
| `supplier` | `suppliers.controller.ts` | `/suppliers` |
| `workshop` | `workshop.controller.ts` | `/workshops` |
| `inventory` | `inventory.controller.ts` | `/inventory` |
| `inventory` | `prepurchase.controller.ts` | `/pre-purchase-orders` |
| `inventory` | `purchase-orders.controller.ts` | `/purchase-orders` |
| `production` | `production.controller.ts` | `/production-orders` |

Detalle completo en [`ENDPOINTS.md`](ENDPOINTS.md).

---

## 6. Schemas por modulo

| Modulo | Colecciones principales |
|---|---|
| `user` | `User`, `Role`, `Client`, `ClientCompany`, `ClientAddress`, `Worker` |
| `product` | `Product`, `ProductVariant`, `Category` |
| `cart` | `Cart` + subdocumento `CartItem` |
| `supplie` | `Supply` |
| `supplier` | `Supplier` |
| `workshop` | `Workshop` |
| `inventory` | `Warehouse`, `WarehouseStock`, `InventoryMovement`, `InventoryTransfer`, `PrePurchaseOrder`, `PurchaseOrder` |
| `production` | `ProductionOrder` + subdocumentos de items, supplies, quotes e historial |

Detalle completo en [`DATA_MODEL.md`](DATA_MODEL.md).

---

## 7. Patrones de archivo

### Schema

```ts
@Schema({
  timestamps: { createdAt: "created_at", updatedAt: "updated_at" },
  collection: "User",
})
export class User {
  @Prop({ required: true, unique: true })
  email: string;
}
```

Preferir `collection` explicito. La convencion historica del proyecto usa PascalCase singular para colecciones.

### DTO

```ts
export class CreateSupplierDto {
  @IsString()
  name_company: string;
}
```

Los DTOs viven en `dto/` o `dtos/` segun el modulo existente.

### Service

```ts
@Injectable()
export class SuppliersService {
  constructor(@InjectModel(Supplier.name) private supplierModel: Model<SupplierDocument>) {}
}
```

La logica de negocio va en services. El controller solo recibe parametros/body y delega.

### Controller

```ts
@ApiTags("Suppliers")
@Controller("suppliers")
export class SuppliersController {
  @Post()
  @Public()
  create(@Body() dto: CreateSupplierDto) {
    return this.suppliersService.create(dto);
  }
}
```

Decoradores clave:
- `@Public()` abre el endpoint y evita el guard global.
- `@ApiBearerAuth("firebase-auth")` documenta token Firebase en Swagger.
- `@AuthRoles(Roles.X)` restringe por rol.

---

## 8. Checklist para agregar backend

1. Buscar primero en [`ENDPOINTS.md`](ENDPOINTS.md) y [`DATA_MODEL.md`](DATA_MODEL.md).
2. Reusar modulo existente cuando la entidad ya pertenezca a un dominio.
3. Crear/actualizar DTO con `class-validator`.
4. Crear/actualizar schema solo si el modelo de datos lo requiere.
5. Registrar schema en el modulo con `MongooseModule.forFeature`.
6. Agregar endpoint con `@ApiTags`, `@ApiOperation` y auth explicita (`@Public()` o `@ApiBearerAuth` + `@AuthRoles`).
7. Actualizar `ENDPOINTS.md` y `DATA_MODEL.md` en la misma sesion.
8. Probar en Swagger o con cliente HTTP antes de cerrar.
