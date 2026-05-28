# BACKEND_MODULES.md

> Proyecto **`eb-back`** — NestJS + MongoDB (Mongoose) + BullMQ + Firebase Admin + Docker.

---

## 1. Raíz

```
eb-back/
├─ .github/
├─ dist/                build
├─ docs/                documentación
├─ node_modules/
├─ src/
├─ test/
├─ .dockerignore
├─ .env                 credenciales locales
├─ .eslintrc.js
├─ .gitignore
├─ .prettierrc
├─ docker.env
├─ Dockerfile
├─ nest-cli.json
├─ package.json / package-lock.json
├─ README.md
├─ tsconfig.build.json
└─ tsconfig.json
```

---

## 2. `src/`

```
src/
├─ auth/             autenticación/autorización transversal
├─ config/           env.config.ts + index.ts (valida .env)
├─ core/             common, constants, filters, interceptors, interfaces, utils
├─ modules/          módulos de negocio (cart, firebase, mail, product, user)
├─ app.module.ts     ensambla todos los módulos
└─ main.ts           bootstrap (CORS, pipes globales, Swagger, etc.)
```

### 2.1 `auth/`
- `decorators/` → `@Public()`, `@AuthRoles(...)`, `@ApiBearerAuth('firebase-auth')`
- `guards/` → `FirebaseAuthGuard`, `RolesGuard`
- `services/` → validación de token, resolución de rol
- `controllers/`
- `auth.module.ts`

### 2.2 `core/`
- `common/` — códigos de error compartidos del dominio técnico.
- `constants/` — strings reutilizados (`app.constants.ts`, etc.).
- `filters/` — exception filters HTTP.
- `interceptors/` — logging de requests/responses.
- `interfaces/` — tipos compartidos.
- `utils/` — helpers genéricos (`password-utils.ts`, formateo, generadores de SKU/serie).

### 2.3 `config/`
- `env.config.ts` carga y valida variables de `.env`.

---

## 3. Estructura interna de un módulo

Patrón canónico, ejemplo `modules/user/`:

```
user/
├─ controllers/
│   ├─ client.controller.ts
│   ├─ worker.controller.ts
│   └─ index.ts
├─ dto/
│   ├─ create-client-admin.dto.ts
│   ├─ create-client-address-admin.dto.ts
│   ├─ create-client-landing.dto.ts
│   ├─ create-worker.dto.ts
│   ├─ request-password-reset.dto.ts
│   ├─ update-client-admin.dto.ts
│   ├─ update-extra-data.dto.ts
│   ├─ update-worker.dto.ts
│   └─ index.ts
├─ enums/
│   ├─ client-type.enum.ts
│   └─ index.ts
├─ schemas/
│   ├─ client-address.schema.ts
│   ├─ client-company.schema.ts
│   ├─ client.schema.ts
│   ├─ user.schema.ts
│   ├─ worker.schema.ts
│   └─ index.ts
├─ services/
│   ├─ client.service.ts
│   ├─ worker.service.ts
│   └─ index.ts
└─ user.module.ts
```

Otros módulos actuales:
- `cart/` — controllers, services, schemas, dto.
- `product/`
- `firebase/` — controllers (`auth.controller`), services (`auth.service`, `storage.service`), dto.
- `mail/` — service + processors BullMQ (`forgot-password.processor`, `temporal-credentials.processor`, `security-notifications.processor`).

> No todos los módulos tienen exactamente los mismos archivos: lo importante es que todo lo de una funcionalidad esté **agrupado en su módulo**.

---

## 4. Patrón de archivos (qué va en cada uno)

### `schemas/<entidad>.schema.ts`
```ts
import { Prop, Schema, SchemaFactory } from "@nestjs/mongoose";
import { Document } from "mongoose";

export type UserDocument = User & Document;

@Schema({
  timestamps: { createdAt: "created_at", updatedAt: "updated_at" },
  collection: "users",
})
export class User {
  @Prop({ required: true, unique: true }) email: string;
  @Prop() role: string;
  @Prop({ default: "Activo" }) status: string;
}

export const UserSchema = SchemaFactory.createForClass(User);
```

Observar: campos snake_case en `timestamps`, `collection` en plural.

### `dto/create-<x>.dto.ts`
```ts
import { IsEmail, IsEnum } from "class-validator";
import { Roles } from "@/modules/user/enums";

export class CreateUserDto {
  @IsEmail() email: string;
  @IsEnum(Roles) role: Roles;
}
```

### `services/<x>.service.ts`
```ts
@Injectable()
export class UserService {
  constructor(@InjectModel(User.name) private userModel: Model<UserDocument>) {}

  async createUser(dto: CreateUserDto) {
    return new this.userModel(dto).save();
  }
  async findAll() {
    return this.userModel.find();
  }
}
```

### `controllers/<x>.controller.ts`
```ts
@ApiTags("Users")
@Controller("users")
export class UserController {
  constructor(private readonly userService: UserService) {}

  @Post()
  @Public()
  create(@Body() dto: CreateUserDto) {
    return this.userService.createUser(dto);
  }

  @Get()
  @ApiBearerAuth("firebase-auth")
  @AuthRoles(Roles.ADMIN)
  findAll() {
    return this.userService.findAll();
  }
}
```

Decoradores clave:
- `@Public()` → endpoint sin autenticación. **Útil para probar local desde Swagger.**
- `@ApiBearerAuth('firebase-auth')` → requiere token de Firebase.
- `@AuthRoles(Roles.X)` → restringe por rol.

### `<modulo>.module.ts`
```ts
@Module({
  controllers: [UserController],
  providers: [UserService],
  imports: [MongooseModule.forFeature([{ name: User.name, schema: UserSchema }])],
  exports: [UserService],
})
export class UserModule {}
```

### Registrar en `app.module.ts`
```ts
@Module({
  imports: [UserModule, /* … */],
})
export class AppModule {}
```

---

## 5. Checklist para agregar un módulo nuevo

1. `nest g module modules/<nombre>` (o crear a mano).
2. Crear `schemas/`, `dto/`, `services/`, `controllers/`, `enums/` (si aplica), `index.ts` en cada uno.
3. Registrar el schema en el módulo con `MongooseModule.forFeature`.
4. Importar el módulo en `app.module.ts`.
5. Documentar endpoints con `@ApiTags`, `@ApiOperation`, etc. (Swagger).
6. Aplicar `@Public()` o `@AuthRoles()` según corresponda.
7. Si requiere jobs en background → agregar processor BullMQ (ver `modules/mail/processor/`).

> Ver también el skill [`SKILL_NUEVO_MODULO_BACKEND.md`](../skills/SKILL_NUEVO_MODULO_BACKEND.md).
