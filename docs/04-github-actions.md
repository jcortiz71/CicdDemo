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

## Dónde verlo

https://github.com/jcortiz71/CicdDemo/actions → clic en la ejecución → ver cada job y sus logs.
