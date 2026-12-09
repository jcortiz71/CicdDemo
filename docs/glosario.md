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
