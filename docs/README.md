# CicdDemo – Guía de CI/CD

Proyecto de aprendizaje: una API .NET que se compila, se prueba y se despliega
automáticamente cada vez que se sube código a GitHub.

```
Tu PC  ──git push──►  GitHub  ──GitHub Actions──►  Build + Tests  ──si OK──►  Render (API publicada)
```

## Índice

| Paso | Documento | Estado |
|---|---|---|
| 1 | [Crear el proyecto .NET](01-proyecto-dotnet.md) | ✅ Hecho |
| 2 | [Añadir Docker](02-docker.md) | ✅ Hecho |
| 3 | [Git y GitHub](03-git-y-github.md) | ✅ Hecho |
| 4 | [Workflow de GitHub Actions (CI)](04-github-actions.md) | ✅ Hecho |
| 5 | [Despliegue en Render (CD)](05-render.md) | ✅ Hecho |
| – | [Glosario](glosario.md) | – |

## Datos del proyecto

| Dato | Valor |
|---|---|
| Carpeta local | `C:\CicdDemo` |
| Repositorio | https://github.com/jcortiz71/CicdDemo |
| Panel de Render | https://dashboard.render.com (servicio `cicddemo`) |
| Ejecuciones del CI | https://github.com/jcortiz71/CicdDemo/actions |
| API publicada | https://cicddemo-yfy2.onrender.com/weatherforecast |
| .NET | 10.0.402 |
| Git | 2.55.0 |

## Uso diario (resumen)

```powershell
git add .
git commit -m "Descripción del cambio"
git push
```
Después de cada `git push`:
1. GitHub → **Actions**: `build-and-test` ✅ y `deploy` ✅.
2. Render → **Deploys**: nuevo despliegue con *Trigger: Deploy Hook*.
3. Probar https://cicddemo-yfy2.onrender.com/weatherforecast (la 1ª petición puede tardar ~50 s si estaba dormido).

## Pendientes / mejoras

- Cambiar `actions/checkout@v4` y `actions/setup-dotnet@v4` a `@v5` (aviso de Node.js 20).
