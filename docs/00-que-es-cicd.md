# Paso 0 – Qué es CI/CD (conceptos)

## En una frase

**CI/CD** automatiza el camino del código desde que haces `git push` hasta que está funcionando en internet.

## CI – Integración Continua

Cada vez que se sube código, una máquina **automáticamente**:
1. descarga el código,
2. lo compila,
3. ejecuta los tests.

Así los errores se detectan en minutos, no días después.

## CD – Entrega / Despliegue Continuo

Lo que pasa **después** de que el CI sale bien:

| Tipo | Qué hace |
|---|---|
| **Entrega continua** (*Continuous Delivery*) | Deja todo listo para publicar; una persona aprueba con un clic. |
| **Despliegue continuo** (*Continuous Deployment*) | Publica solo, sin intervención humana. ← **lo que hemos montado** |

## Nuestro flujo

```
Tu PC                GitHub                         Render
─────                ──────                         ──────
git push  ───────►   GitHub Actions
                     ├─ build-and-test (CI)
                     │   restore, build, test, docker build
                     │
                     └─ deploy (CD) ─── si OK ───►  Deploy Hook
                                                    construye imagen Docker
                                                    arranca la API
                                                    https://cicddemo-yfy2.onrender.com
```

## Por qué merece la pena

- Menos errores manuales (nadie "se olvida" de un paso).
- Se publica más a menudo, con cambios pequeños → menos riesgo.
- **El código que no pasa los tests nunca llega a producción** (lo comprobamos en la ejecución #4).

## Por qué GitHub + Render y no Azure

La idea inicial era **Azure DevOps + Azure App Service**, pero la cuenta gratuita de Azure **pide tarjeta**
(solo para verificar identidad). Alternativas sin tarjeta que se valoraron:

| Opción | Comentario |
|---|---|
| Suscripción de Visual Studio de la empresa | Da crédito mensual de Azure sin tarjeta, si la licencia lo incluye (mirar en my.visualstudio.com) |
| Azure for Students | Solo con correo universitario |
| Solo la parte de CI en Azure DevOps | No pide tarjeta, pero sin despliegue |
| **GitHub Actions + Render** ✅ | Todo gratis y sin tarjeta → **elegida** |

Lo aprendido aquí es igual en Azure; solo cambian los nombres (ver [05-render.md](05-render.md)).

## Herramientas habituales en el mercado

| Para el pipeline | Para desplegar |
|---|---|
| GitHub Actions, Azure DevOps Pipelines, GitLab CI, Jenkins | Azure App Service, Azure Container Apps, Kubernetes, Render, AWS… |
