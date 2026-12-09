# Preguntas frecuentes

Todas las dudas que han surgido durante el aprendizaje, con respuesta corta.

## Conceptos

**¿Qué es CI/CD?**
Automatizar compilar, probar (CI) y publicar (CD) cada vez que se sube código. Ver [00-que-es-cicd.md](00-que-es-cicd.md).

**¿Qué es un workflow?**
Un archivo `.yml` en `.github\workflows\` con los pasos que GitHub ejecuta solo. Es como un job del
SQL Server Agent, pero se dispara con un `git push`. En Azure DevOps se llama *pipeline*.

**¿Qué es un job?**
Un bloque de pasos (*steps*) que se ejecuta en una máquina limpia. Nuestro workflow tiene dos:
`build-and-test` (CI) y `deploy` (CD), y el segundo solo arranca si el primero sale bien.
Ver esquema en [04-github-actions.md](04-github-actions.md).

**¿Dónde se ejecuta un job?**
En una máquina virtual de GitHub (*runner*, `ubuntu-latest`) creada solo para ese job y destruida al acabar.
Gratis en repos públicos. Ver [04-github-actions.md](04-github-actions.md).

**¿Cómo sería todo esto en Azure?**
Azure Repos + Azure Pipelines + App Service (o Container Apps con Docker). Diagramas en [07-azure.md](07-azure.md).

**¿Para qué hace falta Docker?**
Porque Render no ejecuta .NET directamente; necesita un contenedor con el runtime dentro.
Además funciona igual en todas partes. En Azure App Service sería opcional. Ver [02-docker.md](02-docker.md).

## .NET

**¿Qué es `dotnet`?**
La herramienta de línea de comandos de .NET (*.NET CLI*). Hace lo mismo que los menús de Visual Studio:
crear proyectos, compilar, probar, publicar. El pipeline usa estos mismos comandos.

**¿Qué puerto pongo para probar en local?**
Ninguno: .NET asigna uno al crear el proyecto. Aparece en la consola al hacer `dotnet run`
(`Now listening on: http://localhost:5062`) y en `src\MiApi\Properties\launchSettings.json`.

**¿Es necesario compilar antes de hacer push?**
No es obligatorio: GitHub y Render compilan por su cuenta (`bin` y `obj` no se suben).
Pero es **muy recomendable** hacer `dotnet test` antes (ya compila solo) para detectar errores en segundos
y no en minutos. El CI es la segunda red de seguridad; la primera eres tú.

**¿Por qué .NET 10?**
.NET 8 y 9 dejaron de tener soporte en noviembre de 2026; .NET 10 es la versión LTS actual.

**¿Qué es `.slnx`?**
El formato nuevo de solución de .NET 10 (sustituye a `.sln`). Funciona igual.

## Git y GitHub

**¿GitHub es el Git que tengo instalado?**
No. **Git** es el programa del PC (historial de cambios, funciona sin internet).
**GitHub** es una web donde se guardan copias de repos Git y que ejecuta GitHub Actions.
Git es la herramienta; GitHub es el sitio. Ver [03-git-y-github.md](03-git-y-github.md).

**¿Qué hace cada comando de git?**
`init` crea el repo · `add` prepara cambios · `commit` guarda una foto en local ·
`push` sube a GitHub. Paralelo SQL: `commit` = COMMIT local; `push` = replicar al servidor central.

**¿Qué era la ventana "Authorize Git Credential Manager"?**
La herramienta oficial de Git para Windows pidiendo permiso para hacer `push` a tu cuenta.
El permiso *Workflow* es necesario para subir archivos a `.github/workflows`.

**¿Se lanza el workflow solo al hacer push?**
Sí, cada `git push` a `main`. También con pull requests (solo CI) o a mano con *Run workflow*.
Un push a otra rama no lo lanza.

**No veo Settings / Secrets en GitHub.**
Con la ventana estrecha, *Settings* está dentro de **More ▾**.
Directo: `https://github.com/jcortiz71/CicdDemo/settings/secrets/actions`

## Docker

**¿El Docker Desktop de Visual Studio es el mismo que tengo instalado?**
Sí. Visual Studio usa el Docker Desktop del PC; solo lo arranca si está cerrado.

**¿Dónde creo los archivos a mano?**
`Dockerfile` (sin extensión), `.dockerignore` (empieza por punto) y `.github\workflows\ci-cd.yml`.
Mejor con VS Code; el Bloc de notas añade `.txt`. Ver archivos ocultos: `dir /a`.

## Azure y Render

**¿Se puede usar Azure sin tarjeta?**
La cuenta gratuita normal no. Opciones: suscripción de Visual Studio de la empresa, Azure for Students,
o hacer solo la parte de CI en Azure DevOps.

**¿Qué es Render y a qué equivale en Azure?**
Una plataforma PaaS: le das el repo y lo publica. Web Service ≈ App Service. Ver tabla en [05-render.md](05-render.md).

**¿Por qué Web Service?**
Porque es una API que debe responder HTTP en una URL pública.

**¿Qué es "Public Git Repository" frente a "Git Provider"?**
*Git Provider* = darle a Render las llaves de tu cuenta de GitHub.
*Public Git Repository* = darle solo la dirección de un repo público; no tiene acceso a tu cuenta.
No perdemos nada porque quien avisa a Render es nuestro workflow (Deploy Hook).

**¿Dónde se instala la app de Render en GitHub?**
En nuestro caso **no se instaló**. Solo se autorizó Render para iniciar sesión (OAuth).
Se ve en GitHub → *Settings → Applications → Authorized OAuth Apps*.

**¿Dónde copio el Deploy Hook?**
Render → `cicddemo` → **Settings → Deploy Hook** (icono de copiar u ojo).
No pulsar *Regenerate hook*.

**¿Dónde veo los despliegues en Render?**
dashboard.render.com → `cicddemo` → **Deploys**. El campo **Trigger** dice quién lo lanzó:
*First Deploy* (inicial), *Deploy Hook* (nuestro workflow), *Manual Deploy* (botón).

**¿Por qué tarda la primera petición?**
El plan Free duerme el servicio tras 15 min sin uso; despertar tarda ~50 s.
