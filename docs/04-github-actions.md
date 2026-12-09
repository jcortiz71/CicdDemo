# Paso 4 – Workflow de GitHub Actions (CI)

**Objetivo:** que GitHub compile y pruebe el código automáticamente en cada `git push`.

## Qué es un workflow

Un archivo `.yml` dentro de `.github\workflows\` con instrucciones que GitHub ejecuta solo.
Es como un job del SQL Server Agent, pero se dispara con un `git push`.

| Término | Significado |
|---|---|
| Workflow | El archivo `.yml` completo |
| Trigger (`on`) | Qué lo dispara: push, pull request, botón manual |
| Job | Bloque de trabajo; cada uno en una máquina limpia |
| Step | Cada paso de un job |
| Runner | La máquina de GitHub que lo ejecuta (`ubuntu-latest`) |

### Workflow, job y step explicados

```
Workflow  (ci-cd.yml)                    ← el proceso completo
├── Job: build-and-test                  ← un bloque de trabajo, en su propia máquina
│     ├── Step: Descargar el código      ← cada paso, en orden
│     ├── Step: Instalar .NET
│     ├── Step: Restore / Build / Tests
│     └── Step: Construir imagen Docker
└── Job: deploy  (needs: build-and-test) ← solo empieza si el anterior sale bien
      └── Step: Lanzar despliegue en Render
```

- Un **job** es un grupo de pasos que se ejecuta **en una máquina limpia**, de principio a fin.
- Los jobs pueden ir en paralelo o en cadena; `needs:` crea la cadena.
- Si un **step** falla, su job falla y los jobs que dependen de él se marcan como **skipped**.
- Paralelo SQL Server: workflow = *job* del SQL Agent; job de GitHub ≈ grupo de pasos; step = *paso* del job.
- En Azure DevOps: **Pipeline → Stages → Jobs → Steps** (añade el nivel *stage* por encima).

## ¿Dónde se ejecuta un job? (runners)

En una **máquina virtual de GitHub** (*runner*) que se crea para ese job y se destruye al acabar.
Lo indica `runs-on: ubuntu-latest`.

```
git push
   ↓
GitHub crea una VM nueva (Ubuntu)  ──►  job build-and-test  ──►  VM destruida
GitHub crea OTRA VM nueva          ──►  job deploy          ──►  VM destruida
```

- Cada job empieza **desde cero** → por eso los primeros pasos son *checkout* e *instalar .NET*.
- No se guarda nada entre ejecuciones ni entre jobs.
- `ubuntu-latest` en repos públicos: 4 CPU, 16 GB RAM, 14 GB SSD. **Gratis e ilimitado en repos públicos**
  (en privados, el plan Free incluye 2.000 min/mes).
- Ver qué máquina tocó: Actions → ejecución → job → paso **Set up job**.

| Tipo de runner | Dónde corre | Coste |
|---|---|---|
| GitHub-hosted (el nuestro) | VM de GitHub en la nube | Gratis en repos públicos |
| Self-hosted | Una máquina propia con el agente de GitHub instalado | Gratis (pones tú la máquina) |

En Azure DevOps se llama **agente** (*Microsoft-hosted* o *self-hosted*).

## Archivo

`C:\CicdDemo\.github\workflows\ci-cd.yml`

```
on: push a main / pull request / manual
│
├── job build-and-test   (CI)
│     checkout → instalar .NET 10 → restore → build → test → docker build
│
└── job deploy           (CD)  — solo si build-and-test sale bien y es push a main
      llama al Deploy Hook de Render (secreto RENDER_DEPLOY_HOOK)
```

Línea de Docker (el Dockerfile está en `src/MiApi`):
```yaml
run: docker build -f src/MiApi/Dockerfile -t miapi:${{ github.sha }} .
```

## Primera ejecución (#1, commit `8558a03`)

| Job | Resultado | Motivo |
|---|---|---|
| build-and-test | ✅ 44 s | Compila, tests OK, imagen Docker OK |
| deploy | ❌ 3 s | Normal: aún no existe el secreto `RENDER_DEPLOY_HOOK` |

Aviso (no error): `actions/checkout@v4` y `actions/setup-dotnet@v4` usan Node.js 20, que GitHub retira.
Pendiente: cambiarlas a `@v5`.

## Historial de ejecuciones

| # | Commit | Resultado | Nota |
|---|---|---|---|
| 1 | `8558a03` API inicial | ❌ | Faltaba el secreto `RENDER_DEPLOY_HOOK` (esperado) |
| 2 | `866a6ad` Añadir documentación | ❌ | Igual: aún sin secreto |
| 3 | `ca6242d` Prueba CI/CD completa | ✅ | CI + CD completos (53 s) |
| 4 | `0184229` Test roto a propósito | ❌ | Falla el paso **Tests**; `deploy` **skipped** → no se despliega |
| 5 | `d374de6` Arreglar test y añadir /version | ✅ | Vuelve a desplegar (54 s) |
| 6 | `ed04e84` Arreglar test, añadir /version y documentación | ✅ | Desplegado; `/version` = `v1` |

## Prueba: el CI bloquea el código roto ✅

1. En `tests\MiApi.Tests\UnitTest1.cs` se añadió `Assert.True(false);` (falla siempre).
2. En `Program.cs` se cambió `"Helado"` por `"NoDeberiaVerse"`.
3. `dotnet test` en local → `con errores: 1`.
4. `git push` → ejecución #4.

| Dónde | Resultado |
|---|---|
| GitHub Actions #4 | ❌ `build-and-test` falla en *Tests* · ⊘ `deploy` skipped |
| Render → Deploys | Sin despliegue nuevo |
| API pública | Sigue mostrando "Helado"; **nunca** aparece "NoDeberiaVerse" |

**Conclusión:** el código que no pasa los tests nunca llega a producción. Ese es el valor del CI/CD.

Para ver el error: Actions → ejecución → `build-and-test` → paso **Tests** (muestra `Assert.True() Failure`).

## Cuándo se lanza el workflow

| Cómo | Cuándo | Qué ejecuta |
|---|---|---|
| `git push` a `main` | Automático | CI + deploy (si los tests pasan) |
| Pull request a `main` | Automático | Solo CI |
| Botón **Run workflow** | Manual | CI + deploy, sin subir nada |

Un push a otra rama **no** lanza el workflow (solo escucha `main`).

## Dónde verlo

https://github.com/jcortiz71/CicdDemo/actions → clic en la ejecución → ver cada job y sus logs.
