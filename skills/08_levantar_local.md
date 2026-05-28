# 08 · Levantar local y probar end-to-end

> **Trigger**: front y back terminados (o solo uno si el otro no se tocó).
> **Salida**: confirmación de que el flujo completo funciona desde la UI.

---

## 1. Backend

```bash
cd eb-back
npm install            # solo si hay deps nuevas en package.json
npm run start:dev
```

Verificar:
- No hay errores rojos en consola.
- Swagger abre en `http://localhost:<PORT>/api`.
- El endpoint nuevo aparece bajo su tag.

## 2. Frontend

```bash
cd eb-front
npm install            # solo si hay deps nuevas
npm run dev
```

Verificar:
- Build de Next sin errores.
- La ruta nueva carga (`http://localhost:3000/<ruta>`).
- No hay warnings de hidratación / hooks en la consola del navegador.

## 3. Probar el flujo desde el navegador

| Paso | Esperado |
|---|---|
| Carga inicial de la vista | `loading=true` → request → `loading=false` con datos visibles |
| Submit del formulario | Botón se deshabilita (`isSubmitting`) → 201 → lista refresca / form se resetea |
| Submit inválido (validaciones RHF) | Errores visibles, no se llama a la API |
| Error de la API | UI no se rompe; `loading` vuelve a false |

## 4. Revisar Network / DevTools

- ✅ La request va al endpoint correcto.
- ✅ `Authorization: Bearer …` presente cuando aplica.
- ✅ Body en formato correcto (JSON vs FormData).
- ✅ Response shape coincide con `<X>Api` definido en `core/models`.

## 5. Si algo falla

- **CORS** → revisar `eb-back/src/main.ts` (`enableCors`).
- **401/403** → token Firebase / decoradores `@AuthRoles`.
- **404** → ruta del controller vs `baseURL` de la instancia Axios.
- **Tipos no coinciden** → ajustar mapper, no la API.
- **`Cannot read properties of undefined`** → el slice no está registrado en `store.ts` o el reducer key no coincide con el `useAppSelector`.

---

## Resumen a anexar

```markdown
## Paso 08 · Levantar local
- **Estado**: hecho
- **Backend levantado**: ✓ (puerto <…>)
- **Frontend levantado**: ✓ (http://localhost:3000)
- **Pruebas manuales**:
  - GET inicial → ✓
  - POST happy path → ✓
  - POST con validación inválida → ✓ (errores RHF visibles)
  - Manejo de error de red → ✓
- **Problemas encontrados / resueltos**: <…>
- **Próximo paso**: 09 — esperando GO de Gastón.
```

### Cerrar el paso en el chat

```
✅ Paso 08 completado.

🟢 Backend levantado · puerto <…>
🟢 Frontend levantado · http://localhost:3000
🧪 Pruebas manuales: <happy path ✓ · validación ✓ · error ✓>

Decime GO para avanzar al paso 09 (validar y cerrar la tarea).
```
