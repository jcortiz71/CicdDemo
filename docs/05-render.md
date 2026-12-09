# Paso 5 – Despliegue en Render (CD)

**Estado:** ⏳ Pendiente

**Objetivo:** publicar la API en internet automáticamente cuando el CI sale bien.

## Por qué Render y no Azure

Azure pide tarjeta de crédito para la cuenta gratuita. Render permite desplegar contenedores Docker
en un plan gratuito, normalmente sin tarjeta.
Limitación del plan Free: el servicio se "duerme" tras 15 min sin uso y tarda ~1 min en despertar.

## Pasos previstos

1. Registrarse en render.com con la cuenta de GitHub.
2. *New → Web Service* → repo `jcortiz71/CicdDemo`.
3. Configuración:
   - Language: Docker
   - Branch: `main`
   - Region: Frankfurt
   - Dockerfile Path: `./src/MiApi/Dockerfile`
   - Docker Build Context: `.`
   - Instance Type: Free
4. *Settings* → **Auto-Deploy: Off** (así solo despliega GitHub Actions cuando los tests pasan).
5. Copiar el **Deploy Hook**.
6. GitHub → repo → *Settings → Secrets and variables → Actions* → secreto `RENDER_DEPLOY_HOOK`.
7. Hacer un cambio y `git push` → ver `build-and-test` y `deploy` en verde.
