# Glosario

| Término | Significado |
|---|---|
| **CI** (Integración Continua) | Compilar y probar automáticamente cada cambio que se sube. |
| **CD** (Entrega/Despliegue Continuo) | Publicar automáticamente lo que ha pasado el CI. Entrega = con aprobación manual; Despliegue = automático. |
| **Pipeline / Workflow** | La lista de pasos automáticos. "Pipeline" en Azure DevOps, "workflow" en GitHub Actions. |
| **dotnet (CLI)** | Herramienta de línea de comandos de .NET: crear, compilar, probar, publicar. |
| **Solución (.slnx)** | Archivo que agrupa varios proyectos. |
| **Git** | Programa de control de versiones instalado en el PC. |
| **GitHub** | Servicio web que aloja repositorios Git y ejecuta GitHub Actions. |
| **Repositorio** | Proyecto con su historial de versiones. |
| **Commit** | "Foto" guardada de los cambios, con un mensaje. |
| **Push** | Subir los commits a GitHub. |
| **Rama (branch)** | Línea de trabajo. La principal es `main`. |
| **Remote / origin** | La copia del repo en GitHub; `origin` es su apodo. |
| **Docker** | Empaqueta la aplicación con todo lo que necesita para ejecutarse igual en cualquier sitio. |
| **Dockerfile** | Receta para construir la imagen Docker. |
| **Imagen / Contenedor** | Imagen = el paquete; contenedor = la imagen en ejecución. |
| **Runner** | Máquina de GitHub que ejecuta el workflow. |
| **Secret** | Valor confidencial guardado en GitHub (p. ej. el Deploy Hook) que el workflow usa sin mostrarlo. |
| **Deploy Hook** | URL secreta de Render que, al llamarla, lanza un despliegue. |
| **YAML (.yml)** | Formato de texto con sangría usado para los workflows. |
| **PaaS** | *Platform as a Service*: la plataforma gestiona servidores y red; tú solo das el código (Render, App Service). |
| **OAuth** | Forma de autorizar a una aplicación a usar tu cuenta sin darle la contraseña (p. ej. "iniciar sesión con GitHub"). |
| **GitHub App** | Aplicación instalada en GitHub con permisos sobre repos (no la usamos). |
| **Trigger** | Lo que dispara una ejecución o despliegue (push, Deploy Hook, botón manual…). |
| **Skipped** | Job que no se ejecutó porque no se cumplió su condición (p. ej. `deploy` cuando fallan los tests). |
| **LTS** | *Long Term Support*: versión con soporte largo (.NET 10). |
| **Endpoint** | Dirección de la API que responde algo, p. ej. `/weatherforecast` o `/version`. |
| **Job** | Grupo de pasos de un workflow que se ejecuta en una máquina limpia (p. ej. `build-and-test`, `deploy`). |
| **Step** | Cada paso dentro de un job (un comando o una acción). |
| **Stage** | En Azure DevOps, fase que agrupa jobs (p. ej. *Build*, *Deploy*). |
| **Artefacto** | Resultado empaquetado de una fase (p. ej. `app.zip`) que pasa a la siguiente. |
| **Environment** | En Azure DevOps, destino de despliegue (p. ej. `produccion`) donde se pueden poner aprobaciones. |
| **Service Connection** | Credencial guardada en Azure DevOps para que el pipeline pueda desplegar en Azure. |
| **ACR** | *Azure Container Registry*: almacén de imágenes Docker en Azure. |
| **App Service / Container Apps** | Servicios de Azure para ejecutar apps web (sin o con Docker). |
| **Self-hosted runner / agente** | Máquina propia (PC o servidor) que ejecuta los jobs en lugar de las de GitHub o Microsoft. |
