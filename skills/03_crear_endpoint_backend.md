# 03 · Crear / extender endpoint en el backend

> **Trigger**: paso 02 decidió "crear nuevo" o "extender existente".
> **Si no se toca backend** (paso 02 dijo "usar existente tal cual") → **saltar este paso** y registrar "no aplica" en el resumen.

---

## Caso A · Crear módulo nuevo

### 1. Crear estructura
```
eb-back/src/modules/<x>/
├─ controllers/
│   ├─ <x>.controller.ts
│   └─ index.ts
├─ dto/                       // o dtos/ si el módulo existente usa ese nombre
│   ├─ create-<x>.dto.ts
│   ├─ update-<x>.dto.ts
│   └─ index.ts
├─ enums/                     // opcional
├─ schemas/
│   ├─ <x>.schema.ts
│   └─ index.ts
├─ services/
│   ├─ <x>.service.ts
│   └─ index.ts
└─ <x>.module.ts
```

### 2. Schema (con comentarios)

```ts
// modules/<x>/schemas/<x>.schema.ts
import { Prop, Schema, SchemaFactory } from "@nestjs/mongoose";
import { Document } from "mongoose";

// Mongoose document type for typed queries/services
export type <X>Document = <X> & Document;

@Schema({
  // Mongo guarda timestamps en snake_case para coincidir con el resto de la DB
  timestamps: { createdAt: "created_at", updatedAt: "updated_at" },
  collection: "<X>", // usar nombre explícito; en el proyecto predomina PascalCase singular
})
export class <X> {
  // Campo obligatorio único — ejemplo
  @Prop({ required: true })
  name: string;

  // Default explícito para evitar undefined en respuestas
  @Prop({ default: "Activo" })
  status: string;
}

// Factoría que Nest usa para registrar el modelo en el módulo
export const <X>Schema = SchemaFactory.createForClass(<X>);
```

### 3. DTOs

```ts
// modules/<x>/dto/create-<x>.dto.ts
import { IsString, MinLength } from "class-validator";

// DTO validado automáticamente por el ValidationPipe global
export class Create<X>Dto {
  // class-validator se asegura de que llegue string no vacío
  @IsString()
  @MinLength(1)
  name: string;
}
```

### 4. Service

```ts
// modules/<x>/services/<x>.service.ts
import { Injectable } from "@nestjs/common";
import { InjectModel } from "@nestjs/mongoose";
import { Model } from "mongoose";
import { <X>, <X>Document } from "../schemas/<x>.schema";
import { Create<X>Dto } from "../dto/create-<x>.dto";

@Injectable()
export class <X>Service {
  // Inyectamos el modelo registrado en <x>.module.ts
  constructor(
    @InjectModel(<X>.name) private readonly model: Model<<X>Document>,
  ) {}

  // Crea y guarda en una sola operación
  create(dto: Create<X>Dto) {
    return new this.model(dto).save();
  }

  // Listado base — agregar filtros/paginación cuando crezca
  findAll() {
    return this.model.find();
  }
}
```

### 5. Controller

```ts
// modules/<x>/controllers/<x>.controller.ts
import { Body, Controller, Get, Post } from "@nestjs/common";
import { ApiBearerAuth, ApiTags } from "@nestjs/swagger";
import { Public, AuthRoles } from "src/auth/decorators";
import { Roles } from "src/core/constants/app.constants";
import { <X>Service } from "../services";
import { Create<X>Dto } from "../dto";

@ApiTags("<X>s") // Tag visible en Swagger
@Controller("<x>s") // Ruta base: /<x>s
export class <X>Controller {
  constructor(private readonly service: <X>Service) {}

  // POST /<x>s — crea un recurso. Solo ADMIN.
  @Post()
  @ApiBearerAuth("firebase-auth")
  @AuthRoles(Roles.ADMIN)
  create(@Body() dto: Create<X>Dto) {
    return this.service.create(dto);
  }

  // GET /<x>s — listado público. Útil para landing/catalog.
  @Get()
  @Public()
  findAll() {
    return this.service.findAll();
  }
}
```

### 6. Module

```ts
// modules/<x>/<x>.module.ts
import { Module } from "@nestjs/common";
import { MongooseModule } from "@nestjs/mongoose";
import { <X>, <X>Schema } from "./schemas";
import { <X>Controller } from "./controllers";
import { <X>Service } from "./services";

@Module({
  imports: [
    // Registramos el schema para poder inyectarlo en el service
    MongooseModule.forFeature([{ name: <X>.name, schema: <X>Schema }]),
  ],
  controllers: [<X>Controller],
  providers: [<X>Service],
  exports: [<X>Service], // exportar solo si otro módulo lo necesita
})
export class <X>Module {}
```

### 7. Registrar en `app.module.ts`

```ts
// src/app.module.ts (snippet)
import { <X>Module } from "./modules/<x>/<x>.module";

@Module({
  imports: [
    // …módulos previos
    <X>Module, // ← nuevo
  ],
})
export class AppModule {}
```

---

## Caso B · Extender endpoint existente

1. Localizar el controller/service del paso 02.
2. Agregar el método nuevo en el service **manteniendo el resto intacto**.
3. Agregar la ruta en el controller con los decoradores correctos.
4. Si necesita nuevo DTO → crearlo en `dto/` o `dtos/`, según el módulo existente.
5. **No tocar lo que ya funciona**.

---

## Resumen a anexar

```markdown
## Paso 03 · Crear/extender endpoint backend
- **Estado**: hecho | no aplica
- **Caso**: A (módulo nuevo) | B (extensión) | —
- **Archivos creados/modificados**:
  - `eb-back/src/modules/<x>/schemas/<x>.schema.ts` (nuevo)
  - `eb-back/src/modules/<x>/dto/create-<x>.dto.ts` (nuevo; o `dtos/` si aplica)
  - `eb-back/src/modules/<x>/services/<x>.service.ts` (nuevo)
  - `eb-back/src/modules/<x>/controllers/<x>.controller.ts` (nuevo)
  - `eb-back/src/modules/<x>/<x>.module.ts` (nuevo)
  - `eb-back/src/app.module.ts` (registrado el módulo)
- **Endpoints expuestos**:
  - POST /<x>s · ADMIN
  - GET  /<x>s · Public
- **Próximo paso**: 04 — esperando GO de Gastón.
```

### Cerrar el paso en el chat

```
✅ Paso 03 completado.

🆕 Endpoints expuestos:
   - <verbo> <ruta> · <auth>
🗂️  Archivos creados/modificados: <…>

📌 Recordatorio: en el paso 09 hay que reflejar este cambio en
   referencia/ENDPOINTS.md y/o referencia/DATA_MODEL.md.

Decime GO para avanzar al paso 04 (probar en Swagger).
```

---

## 🔴 Regla obligatoria

Todo endpoint nuevo o modificado en este paso **tiene que** quedar reflejado en `referencia/ENDPOINTS.md` antes de cerrar la sesión (paso 09).
Todo schema nuevo o modificado **tiene que** quedar reflejado en `referencia/DATA_MODEL.md`.
Si no se actualizan, el paso 02 de la próxima sesión va a partir de datos viejos y la IA va a creer que no existen, generando duplicados.

---

## Subida de archivos (caso especial)

Si el endpoint recibe archivos:

```ts
// Recibir un archivo con FormData
@Patch(":id/archivo")
@ApiBearerAuth("firebase-auth")
@ApiConsumes("multipart/form-data") // Swagger muestra el botón de upload
@UseInterceptors(FileInterceptor("file")) // "file" = nombre del campo del FormData
async subir(
  @Param("id") id: string,
  @UploadedFile() file: Express.Multer.File,
) {
  // Validar mimetype y tamaño dentro del service
  return this.service.subir(id, file);
}
```
