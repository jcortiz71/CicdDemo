# CicdDemo – Guía de CI/CD

Proyecto de aprendizaje: una API .NET que se compila, se prueba y se despliega
automáticamente cada vez que se sube código a GitHub.

```
Tu PC  ──git push──►  GitHub  ──GitHub Actions──►  Build + Tests  ──si OK──►  Render (API publicada)
```

## Índice

| Paso | Documento | Estado |
|---|---|---|
| 0 | [Qué es CI/CD (conceptos)](00-que-es-cicd.md) | 📖 Teoría |
| 1 | [Crear el proyecto .NET](01-proyecto-dotnet.md) | ✅ Hecho |
| 2 | [Añadir Docker](02-docker.md) | ✅ Hecho |
| 3 | [Git y GitHub](03-git-y-github.md) | ✅ Hecho |
| 4 | [Workflow de GitHub Actions (CI)](04-github-actions.md) | ✅ Hecho |
| 5 | [Despliegue en Render (CD)](05-render.md) | ✅ Hecho |
| 6 | [Comprobar que el CI protege producción](06-prueba-test-roto.md) | ✅ Hecho |
| 7 | [Cómo sería en Azure (con diagramas)](07-azure.md) | 📖 Teoría |
| – | [Preguntas frecuentes](preguntas-frecuentes.md) | – |
| – | [Glosario](glosario.md) | – |

## Accesos (URLs)

### GitHub – código y CI/CD

| Qué | URL |
|---|---|
| Repositorio (código) | https://github.com/jcortiz71/CicdDemo |
| Ejecuciones del workflow (Actions) | https://github.com/jcortiz71/CicdDemo/actions |
| Secretos (`RENDER_DEPLOY_HOOK`) | https://github.com/jcortiz71/CicdDemo/settings/secrets/actions |
| Aplicaciones autorizadas en tu cuenta | https://github.com/settings/applications |

Acceso: iniciar sesión con la cuenta **jcortiz71**.

### Render – despliegue

| Qué | URL |
|---|---|
| Panel de Render | https://dashboard.render.com |
| Servicio `cicddemo` → Deploys | https://dashboard.render.com/web/srv-dccm46qvcj2c73c5jsg0/deploys |
| Servicio `cicddemo` → Settings (Deploy Hook) | https://dashboard.render.com/web/srv-dccm46qvcj2c73c5jsg0/settings |
| Servicio `cicddemo` → Logs | https://dashboard.render.com/web/srv-dccm46qvcj2c73c5jsg0/logs |

Acceso: botón **GitHub** en la pantalla de inicio de sesión de Render.

### API publicada (pública, sin login)

| Qué | URL |
|---|---|
| Raíz del servicio | https://cicddemo-yfy2.onrender.com |
| Previsión del tiempo (datos aleatorios) | https://cicddemo-yfy2.onrender.com/weatherforecast |
| Versión desplegada | https://cicddemo-yfy2.onrender.com/version (ahora `v1`) |

> La raíz `/` devuelve 404: es normal, la API solo responde en sus endpoints.
> Si el servicio estaba dormido, la primera petición tarda ~50 s.

### En local

| Qué | Valor |
|---|---|
| Carpeta del proyecto | `C:\CicdDemo` |
| API en local (`dotnet run`) | http://localhost:5062/weatherforecast |
| API en Docker local | http://localhost:8080/weatherforecast |
| .NET | 10.0.402 |
| Git | 2.55.0 |

## Uso diario (resumen)

```powershell
dotnet test                      # comprobar en local (ya compila solo)
git add .
git commit -m "Descripción del cambio"
git push                         # lanza el CI/CD automáticamente
```
Después de cada `git push`:
1. GitHub → **Actions**: `build-and-test` ✅ y `deploy` ✅.
2. Render → **Deploys**: nuevo despliegue con *Trigger: Deploy Hook*.
3. Probar https://cicddemo-yfy2.onrender.com/weatherforecast (la 1ª petición puede tardar ~50 s si estaba dormido).

## Pendientes / mejoras

- Cambiar `actions/checkout@v4` y `actions/setup-dotnet@v4` a `@v5` (aviso de Node.js 20).
