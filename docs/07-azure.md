# Paso 7 – Cómo sería el CI/CD en Azure (teoría)

**Objetivo:** ver cómo se haría lo mismo que hemos montado, pero con herramientas de Azure.
No está implementado (Azure pide tarjeta), pero los conceptos son idénticos.

## Los dos caminos típicos

![CI/CD en Azure: dos caminos](img/azure-dos-caminos.svg)

| Camino | Cómo funciona | Cuándo se usa |
|---|---|---|
| **A · App Service** | El pipeline hace `dotnet publish`, mete el resultado en un **zip** y lo sube a App Service. **Sin Docker.** | Una API o web .NET normal. Lo más habitual en empresas. |
| **B · Container Apps** | El pipeline construye una **imagen Docker**, la sube a **Azure Container Registry (ACR)** y Container Apps la ejecuta. | Microservicios y proyectos con contenedores. |

El camino **A** es exactamente lo que hace el archivo `azure-pipelines.yml` del principio del aprendizaje.

## Fases de un pipeline en Azure DevOps

![Fases de un pipeline en Azure DevOps](img/azure-stages.svg)

| Pieza | Qué es |
|---|---|
| **Stage Build** | Fase de CI: compila, ejecuta tests y empaqueta. Se ejecuta en un *agente* (máquina de Microsoft). |
| **Artefacto** | El resultado empaquetado (`app.zip`), que se guarda para pasarlo a la siguiente fase. |
| **Aprobación** | Opcional. Se configura en un *environment* (p. ej. `produccion`): alguien debe pulsar "Aprobar". |
| **Stage Deploy** | Fase de CD: la tarea `AzureWebApp@1` sube el zip al App Service. |

- **Con** aprobación → *entrega continua* (una persona da el último OK).
- **Sin** aprobación → *despliegue continuo* (lo que hemos montado con GitHub + Render).

## Equivalencias con lo que hemos montado

| Lo que hemos hecho | En Azure |
|---|---|
| GitHub (repositorio) | Azure Repos |
| GitHub Actions (`ci-cd.yml`) | Azure Pipelines (`azure-pipelines.yml`) |
| Job `build-and-test` | Stage Build |
| Job `deploy` + Deploy Hook | Stage Deploy + Service Connection |
| Secreto `RENDER_DEPLOY_HOOK` | Service Connection / variable secreta |
| Render Web Service | App Service (A) o Container Apps (B) |
| Despliegue directo, sin aprobación | Environment con o sin aprobación |

## Qué haría falta para hacerlo de verdad

1. Una suscripción de Azure (cuenta gratuita con tarjeta, o crédito de la suscripción de Visual Studio).
2. Crear un **App Service** (plan F1 gratuito) o un **Container App** + **ACR**.
3. En Azure DevOps: proyecto, repo y una **Service Connection** de tipo *Azure Resource Manager*.
4. Añadir `azure-pipelines.yml` al repo y crear el pipeline (*Pipelines → New pipeline → Existing YAML file*).
5. Pedir el *free parallelism grant* si la organización es nueva (tarda 1-2 días).
