# Paso 2 – Añadir Docker

**Objetivo:** empaquetar la API en una imagen Docker, que es lo que luego ejecuta Render.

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
