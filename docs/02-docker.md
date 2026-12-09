# Paso 2 – Añadir Docker

**Objetivo:** empaquetar la API en una imagen Docker, que es lo que luego ejecuta Render.

## ¿Para qué hace falta Docker aquí?

**1. Porque Render no ejecuta .NET directamente.**
Render soporta "de serie" Node.js, Python, Ruby, Go, Rust… pero **no .NET**.
La única forma de ejecutar nuestra API allí es darle un **contenedor Docker** que ya lleva dentro
Linux + el runtime de .NET + nuestra aplicación.

**2. Porque funciona igual en todas partes.**
La misma imagen se comporta igual en el PC (Docker Desktop), en GitHub Actions y en Render.
Se acaba el "en mi PC funciona".

**3. Porque en el CI sirve de comprobación.**
El paso `docker build` del workflow verifica que la imagen se construye **antes** de avisar a Render.

### ¿Haría falta en Azure?

| Plataforma | ¿Ejecuta .NET directamente? | ¿Docker necesario? |
|---|---|---|
| Render | ❌ | ✅ Sí |
| Azure App Service | ✅ | Opcional (se puede subir un zip con `dotnet publish`) |
| Azure Container Apps / Kubernetes | Solo contenedores | ✅ Sí |
| IIS en servidor propio | ✅ | No |

Para microservicios lo habitual es que **cada servicio sea una imagen Docker**.

## Qué hace el Dockerfile (idea general)

```
Fase build:  imagen con el SDK de .NET  → compila y publica MiApi
Fase final:  imagen solo con el runtime → copia lo publicado y arranca la API
```
La imagen final es más ligera porque no lleva el SDK, solo lo necesario para ejecutar.

## Cómo se hizo

En Visual Studio: clic derecho en el proyecto **MiApi** → *Agregar* → *Compatibilidad con Docker*.

Opciones elegidas:

| Opción | Valor |
|---|---|
| Sistema operativo del contenedor | Linux |
| Tipo de compilación | Dockerfile |
| Distribución de imagen | Predeterminado (10.0) |
| Contexto de compilación | Solución: `C:\CicdDemo\` |

## Archivos generados

| Archivo | Para qué sirve |
|---|---|
| `src\MiApi\Dockerfile` | Receta para construir la imagen: compila la API con el SDK y la copia a una imagen final más ligera. |
| `.dockerignore` (raíz) | Archivos que **no** se envían a Docker (`bin`, `obj`…). |

> Como el Dockerfile está dentro de `src\MiApi` pero el contexto es la raíz,
> hay que indicarlo siempre con `-f`:
> `docker build -f src/MiApi/Dockerfile .`

## Docker Desktop

Visual Studio usa el **mismo Docker Desktop** instalado en el PC; solo lo arranca si está cerrado.
No es imprescindible para el CI/CD (GitHub construye la imagen en sus máquinas), pero sirve para probar en local.

## Prueba en local (opcional)

```powershell
docker build -f src/MiApi/Dockerfile -t miapi .
docker run --rm -p 8080:8080 miapi
```
Abrir `http://localhost:8080/weatherforecast`. Parar con `Ctrl+C`.
