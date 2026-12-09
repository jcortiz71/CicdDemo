# Paso 6 – Comprobar que el CI protege producción

**Objetivo:** ver con nuestros propios ojos que el código roto **no** se despliega.

## Romper un test a propósito

1. `tests\MiApi.Tests\UnitTest1.cs` → dentro de `Test1()` añadir:
   ```csharp
   Assert.True(false);   // falla siempre
   ```
2. `src\MiApi\Program.cs` → cambiar `"Helado"` por `"NoDeberiaVerse"`.
3. Probar en local: `dotnet test` → `con errores: 1`.
4. Subir:
   ```powershell
   git add .
   git commit -m "Test roto a propósito"
   git push
   ```

## Resultado (ejecución #4, commit `0184229`)

| Dónde | Resultado |
|---|---|
| GitHub → Actions | ❌ `build-and-test` falla en el paso **Tests** · ⊘ `deploy` **skipped** |
| Render → Deploys | Ningún despliegue nuevo |
| API pública | Sigue la versión anterior: nunca aparece "NoDeberiaVerse" |

✅ **El código roto se quedó en GitHub y no llegó a producción.**

### Ver por qué falló

Actions → ejecución → `build-and-test` → desplegar el paso **Tests**:
```
Assert.True() Failure
Expected: True
Actual:   False
```

### ¿Por qué no veía "Helado" en el JSON?

El endpoint `/weatherforecast` devuelve 5 días y elige cada texto **al azar** entre 10.
"Helado" solo aparece en ~4 de cada 10 peticiones. Hay que recargar (F5) varias veces.
Las temperaturas también son aleatorias (por eso salen cosas como 51 °C "Warm").

## Arreglarlo y añadir `/version`

Para comprobar despliegues sin depender del azar se añade un endpoint con valor fijo.

1. Quitar `Assert.True(false);` del test.
2. En `Program.cs`, volver a poner `"Freezing"` y añadir **antes de `app.Run();`**:
   ```csharp
   app.MapGet("/version", () => "v1");
   ```
3. Probar y subir:
   ```powershell
   dotnet test
   git add .
   git commit -m "Arreglar test y añadir /version"
   git push
   ```
4. Comprobar:

| Dónde | Esperado |
|---|---|
| GitHub → Actions | ✅ `build-and-test` y `deploy` en verde |
| Render → Deploys | Nuevo despliegue con *Trigger: Deploy Hook* |
| https://cicddemo-yfy2.onrender.com/version | `v1` |

A partir de aquí: cambiar `"v1"` por `"v2"`, `"v3"`… en cada prueba y ver el cambio en `/version`.

## Resultado del arreglo ✅

| Ejecución | Commit | GitHub Actions | Render (Trigger: Deploy Hook) |
|---|---|---|---|
| #5 "Arreglar test y añadir /version" | `d374de6` | ✅ 54 s | ✅ desplegado |
| #6 "Arreglar test, añadir /version y documentación" | `ed04e84` | ✅ | ✅ desplegado en 29 s → **Live** |

- https://cicddemo-yfy2.onrender.com/version → responde **`v1`** (HTTP 200).
- `/weatherforecast` vuelve a funcionar y **no** aparece "NoDeberiaVerse".

**Estado:** ✅ Hecho
