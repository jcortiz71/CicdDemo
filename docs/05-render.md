# Paso 5 – Despliegue en Render (CD)

**Estado:** 🔄 En curso – servicio creado y funcionando; falta conectar GitHub Actions (Deploy Hook)

**Objetivo:** publicar la API en internet automáticamente cuando el CI sale bien.

## Qué es Render

Plataforma en la nube tipo **PaaS** (*Platform as a Service*): le das el repo de GitHub y se encarga
de construir la imagen, arrancar el contenedor, darle una URL con HTTPS y mantenerlo en marcha.
No se gestionan servidores ni redes.

## Equivalencias con Azure

| Render | Azure |
|---|---|
| Web Service | App Service / Container Apps |
| Static Site | Static Web Apps |
| PostgreSQL / Key Value | Azure Database for PostgreSQL / Azure Cache for Redis |
| Background Worker / Cron Job | WebJobs / Azure Functions (timer) |
| Instance Type (Free, Starter…) | Plan de App Service (F1, B1…) |
| Environment Variables | App Settings |
| Region | Región |
| Deploy Hook | Webhook / Service Connection |
| Workspace | Suscripción + Grupo de recursos |
| Logs / Metrics | Log Stream / Application Insights |

```
Con Azure:   Azure DevOps Pipelines  →  App Service
Con Render:  GitHub Actions          →  Render Web Service
```

La idea es la misma, solo cambian los nombres: lo aprendido aquí se aplica en Azure.

## Diferencias importantes

| | Render | Azure |
|---|---|---|
| Plan gratuito | Sin tarjeta; el servicio se duerme tras 15 min sin uso | Requiere suscripción y tarjeta; el F1 no se duerme así |
| Alcance | Media docena de servicios | Cientos (SQL Server gestionado, colas, identidad…) |
| Dónde se usa | Startups y proyectos personales | Empresas y clientes corporativos |

## Por qué Render y no Azure

Azure pide tarjeta de crédito para la cuenta gratuita. Render permite desplegar contenedores Docker
en un plan gratuito, normalmente sin tarjeta.
Limitación del plan Free: el servicio se "duerme" tras 15 min sin uso y tarda ~1 min en despertar.

## Tipo de servicio elegido: Web Service

| Tipo en Render | Para qué sirve | ¿Nos sirve? |
|---|---|---|
| **Web Service** | App que responde HTTP con URL pública | ✅ Es una API |
| Static Site | Solo HTML/CSS/JS | ❌ (valdría para Angular) |
| Private Service | Sin URL pública | ❌ |
| Background Worker | Proceso sin HTTP | ❌ |
| Cron Job | Tarea programada | ❌ |
| Postgres / Key Value | Bases de datos | ❌ |

## Origen del código: Public Git Repository

| Opción | Qué hace |
|---|---|
| Git Provider | Instala la app de Render en GitHub con acceso a tus repos (como darle **las llaves de casa**). |
| **Public Git Repository** ✅ | Solo se le da la URL de un repo **público**; Render lo descarga sin permisos (como darle **la dirección de una tienda abierta**). |
| Existing Image | Despliega una imagen ya publicada en un registro. |

No se pierde nada: quien avisa a Render no es GitHub, sino nuestro workflow mediante el Deploy Hook.

### Aplicaciones autorizadas en GitHub

GitHub → foto → *Settings → Applications*:

| Aplicación | Dónde | Qué puede hacer |
|---|---|---|
| Render (OAuth) | Authorized OAuth Apps | Solo identificarte para iniciar sesión en Render |
| Git Credential Manager | Authorized OAuth Apps | Hacer `push` desde el PC |
| Render (GitHub App) | Installed GitHub Apps | **No instalada** |

## Lo que se hizo

1. Registro en render.com con **GitHub** (confirmar email + verificación por correo + encuesta).
2. *New → Web Service → Public Git Repository* → `https://github.com/jcortiz71/CicdDemo` → *Connect*.
3. Configuración:

| Campo | Valor |
|---|---|
| Name | `cicddemo` |
| Language | Docker |
| Branch | `main` |
| Region | Frankfurt (EU Central) |
| Dockerfile Path | `src/MiApi/Dockerfile` |
| Docker Build Context | raíz (`.`, por defecto, en *Advanced*) |
| Compute | **$0/month – Free** (0,1 CPU, 512 MB) — ¡por defecto viene marcado el de $7! |
| Auto-Deploy | **Off** (en *Advanced*) |

4. *Deploy web service* → primer despliegue **correcto** en 1 min 25 s (commit `866a6ad`).

## Resultado

| | |
|---|---|
| URL pública | https://cicddemo-yfy2.onrender.com |
| Prueba | https://cicddemo-yfy2.onrender.com/weatherforecast → devuelve el JSON |
| Panel de Render | https://dashboard.render.com |

> Plan Free: tras 15 min sin uso el servicio se duerme; la primera petición tarda ~50 s.

## Pendiente: conectar GitHub Actions con Render

1. Render → servicio `cicddemo` → **Settings → Deploy Hook** → copiar la URL (es **secreta**).
2. GitHub → repo → **Settings → Secrets and variables → Actions → New repository secret**
   - Name: `RENDER_DEPLOY_HOOK`
   - Secret: la URL copiada
3. Hacer un cambio, `git push`, y ver en *Actions* `build-and-test` ✅ y `deploy` ✅.
