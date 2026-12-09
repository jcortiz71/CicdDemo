# Paso 3 – Git y GitHub

**Objetivo:** guardar el código en Git y subirlo a GitHub, que es lo que dispara el CI/CD.

## Git vs GitHub

| | Git | GitHub |
|---|---|---|
| Qué es | Programa de control de versiones | Web/servicio en la nube |
| Dónde | Instalado en el PC | github.com |
| Necesita internet | No | Sí |

**Git es la herramienta; GitHub es el sitio donde se comparte.**
`commit` guarda en el PC, `push` sube a GitHub, y GitHub lanza el workflow.

## Configuración inicial de Git (una sola vez por PC)

```powershell
git config --global user.name "Tu Nombre"
git config --global user.email "tu-email@ejemplo.com"
```

## Crear el repositorio en GitHub

github.com → **+** → *New repository*:

| Campo | Valor |
|---|---|
| Owner / nombre | `jcortiz71` / `CicdDemo` |
| Visibilidad | Public |
| README, .gitignore, license | No (ya existen en local) |
| Hash algorithm | SHA-1 |

## Subir el código

```powershell
cd C:\CicdDemo
git init
git add .
git commit -m "API inicial con CI/CD"
git branch -M main
git remote add origin https://github.com/jcortiz71/CicdDemo.git
git push -u origin main
```

| Comando | Qué hace |
|---|---|
| `git init` | Convierte la carpeta en repositorio (crea `.git`). Una vez. |
| `git add .` | Prepara todos los archivos para el commit (respeta `.gitignore`). |
| `git commit -m "..."` | Guarda una "foto" en el historial **local**. |
| `git branch -M main` | Llama `main` a la rama (el workflow escucha `main`). |
| `git remote add origin URL` | Indica dónde está la copia en GitHub. Una vez. |
| `git push -u origin main` | Sube los commits a GitHub. Después basta con `git push`. |

## Autorización la primera vez

Al primer `git push` aparece **Authorize Git Credential Manager** en el navegador.
Es la herramienta oficial que viene con Git para Windows → **Authorize**.
El permiso *Workflow* es necesario para poder subir archivos a `.github/workflows`.

## Comandos útiles

```powershell
git status          # qué ha cambiado
git log --oneline   # historial de commits
```
