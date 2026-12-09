# Paso 1 – Crear el proyecto .NET

**Objetivo:** tener una API mínima con un proyecto de tests, que compile y pase los tests en local.

## Comandos

```powershell
mkdir C:\CicdDemo
cd C:\CicdDemo
dotnet new sln -n CicdDemo
dotnet new webapi -n MiApi -o src/MiApi
dotnet new xunit -n MiApi.Tests -o tests/MiApi.Tests
dotnet sln add src/MiApi tests/MiApi.Tests
dotnet add tests/MiApi.Tests reference src/MiApi
dotnet new gitignore
```

| Comando | Qué hace |
|---|---|
| `dotnet new sln` | Crea la solución (`CicdDemo.slnx`, formato nuevo de .NET 10). |
| `dotnet new webapi` | Crea la API con un endpoint de ejemplo `/weatherforecast`. |
| `dotnet new xunit` | Crea el proyecto de tests unitarios (xUnit). |
| `dotnet sln add` | Añade los dos proyectos a la solución. |
| `dotnet add ... reference` | Permite que los tests usen las clases de la API. |
| `dotnet new gitignore` | Crea el `.gitignore` para que Git ignore `bin`, `obj`, `.vs`… |

## Comprobación

```powershell
dotnet build      # debe terminar "correctamente"
dotnet test       # debe mostrar: total: 1; con errores: 0; correcto: 1
dotnet run --project src/MiApi
```
La consola muestra `Now listening on: http://localhost:5062`.
Abrir `http://localhost:5062/weatherforecast` → se ve un JSON. Parar con `Ctrl+C`.

> El aviso `Failed to determine the https port for redirect` es normal al usar el perfil http.

## Estructura resultante

```
C:\CicdDemo
├── CicdDemo.slnx
├── .gitignore
├── src\MiApi\              ← la API
└── tests\MiApi.Tests\      ← los tests
```
