# Rehacer workflow de build/release — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Que el build semanal de `turso.exe` no se rompa: detección autenticada, releases como fuente de verdad, build nativo verificado con checksum, y README nuevo.

**Architecture:** Un solo `.github/workflows/main.yml` con dos jobs: `check` (ubuntu) decide qué versión construir consultando upstream y los releases propios con `gh`; `build-release` (windows) compila upstream en el tag, prueba el binario y publica. Sin archivos de estado en el repo.

**Tech Stack:** GitHub Actions, `gh` CLI, `actions/checkout@v7`, `actions/setup-go` (major actual), `softprops/action-gh-release@v3`, Go (versión del `go.mod` de upstream), actionlint 1.7.12 (local, vía mise).

**Spec:** `docs/superpowers/specs/2026-12-13-workflow-rework-design.md`

## Global Constraints

- Rama de trabajo: `rework-workflow` (no commitear en `main`).
- Mensajes de commit en español, estilo del repo (imperativo: "Rehacer…", "Reescribir…").
- Tag de release: `build-v<X.Y.Z>`; nombre: `Turso CLI Build v<X.Y.Z>` (igual que los existentes).
- Formato de versión aceptado: `^[0-9]+\.[0-9]+\.[0-9]+$` (sin prefijo `v`).
- Upstream: `tursodatabase/turso-cli`; entrypoint `./cmd/turso`; `go.mod` en la raíz (Go 1.25).
- ldflags: `-s -w -X github.com/tursodatabase/turso-cli/internal/cmd.version=v<X.Y.Z>` (la var existe en `internal/cmd/version_dev.go` como `var version string = "dev"`; `--version` la imprime vía cobra).
- Nunca interpolar `${{ github.event.inputs.* }}` ni outputs dentro de `run:`; siempre vía `env:`.
- Todos los scripts bash con `set -euo pipefail`.
- Cron sin cambios: `'0 5 * * 0'`.

## Review Focus

1. **Versión manual antigua** (p. ej. 1.0.28) → el release NO debe quedar marcado como "Latest"; sólo la versión que coincide con el último release de upstream lleva `make_latest: true`.
2. **`gh api` falla o devuelve algo que no es `vX.Y.Z`** (prerelease, error) → el job `check` falla con mensaje claro; nunca sigue con versión vacía.
3. **Re-ejecución manual de una versión ya publicada** → `check` termina verde con `build=false`, sin tocar el release existente.
4. **Schedule y dispatch simultáneos** → `concurrency` (sin `cancel-in-progress`) los serializa; el segundo ve el release y salta.
5. **`--version` no muestra `v<X.Y.Z>`** → el job falla antes del paso de release; no queda release parcial.

---

### Task 1: Reescribir el workflow y eliminar `.last_version`

**Files:**
- Modify (reescritura completa): `.github/workflows/main.yml`
- Delete: `.last_version`

**Interfaces:**
- Produces (outputs de job `check`, consumidos por `build-release` vía `needs.check.outputs.*`):
  - `build`: `'true'` | `'false'`
  - `version`: `X.Y.Z` (sin `v`)
  - `latest`: `'true'` si `version` == último release upstream, si no `'false'`

- [ ] **Step 1: Crear la rama**

Run: `git switch -c rework-workflow`

- [ ] **Step 2: Escribir el encabezado del workflow**

`name: Turso CLI Build and Release` (igual que hoy, para no romper el badge). `on`: el mismo `schedule` y `workflow_dispatch` con input `version` (string, opcional, descripción "Versión a compilar, formato X.Y.Z sin prefijo v"). `permissions: {}` a nivel workflow. `concurrency: { group: turso-release, cancel-in-progress: false }`.

- [ ] **Step 3: Job `check`** (`runs-on: ubuntu-latest`, `permissions: contents: read`)

Un step bash con `id: decide`, `env: GH_TOKEN: ${{ github.token }}`, `INPUT_VERSION: ${{ github.event.inputs.version }}`, `REPO: ${{ github.repository }}`. Lógica:
1. `UPSTREAM=$(gh api repos/tursodatabase/turso-cli/releases/latest --jq .tag_name)`, quitar `v`; validar con la regex; si no cumple → `::error::` y `exit 1`.
2. `VERSION=${INPUT_VERSION:-$UPSTREAM}`; validar con la regex; si no cumple → `::error::Versión inválida: …` y `exit 1`.
3. `gh release view "build-v$VERSION" -R "$REPO"` exitoso → `build=false` + `::notice::` "ya publicada"; si no → `build=true`.
4. Escribir `build`, `version`, `latest` (`[ "$VERSION" = "$UPSTREAM" ]`) en `$GITHUB_OUTPUT`.

No hace checkout (no lo necesita).

- [ ] **Step 4: Job `build-release`** (`needs: check`, `if: needs.check.outputs.build == 'true'`, `runs-on: windows-latest`, `permissions: contents: write`, `defaults.run.shell: bash`, `env: VERSION: ${{ needs.check.outputs.version }}`)

Steps en orden:
1. `actions/checkout@v7` con `repository: tursodatabase/turso-cli`, `ref: v${{ needs.check.outputs.version }}`.
2. `actions/setup-go` (major actual) con `go-version-file: go.mod`.
3. `go build -trimpath -ldflags "<ldflags de Global Constraints>" -o turso.exe ./cmd/turso`.
4. Smoke test: `OUT=$(./turso.exe --version)`; imprimirlo; si no contiene `v$VERSION` → `::error::` y `exit 1`.
5. `sha256sum turso.exe > checksums.txt` y `cat checksums.txt`.
6. `softprops/action-gh-release@v3` con: `tag_name: build-v<version>`, `name: Turso CLI Build v<version>`, `target_commitish: ${{ github.sha }}`, `make_latest: ${{ needs.check.outputs.latest }}`, `files: turso.exe` y `checksums.txt`, `body` en español: build no oficial de v<version>, enlace a `https://github.com/tursodatabase/turso-cli/releases/tag/v<version>`, y cómo verificar con `Get-FileHash .\turso.exe -Algorithm SHA256`. (Las expresiones `${{ }}` en `with:` sí están permitidas; la regla de `env:` aplica sólo a `run:`.)

- [ ] **Step 5: Borrar `.last_version`**

Run: `git rm .last_version`

- [ ] **Step 6: Lint**

Run: `actionlint .github/workflows/main.yml`
Expected: sin salida, exit 0.

Run: `grep -nE 'run:.*\$\{\{|\$\{\{ *github\.event' .github/workflows/main.yml`
Expected: sólo coincidencias en bloques `env:`/`with:`, ninguna dentro de un script `run:`.

- [ ] **Step 7: Commit**

```bash
git add .github/workflows/main.yml docs/superpowers
git commit -m "Rehacer workflow: detección autenticada, build nativo en Windows y checksums"
```

---

### Task 2: Reescribir el README

**Files:**
- Modify (reescritura completa): `README.md`

- [ ] **Step 1: Escribir el README** en español con estas secciones, en este orden:
1. Título + badges actuales (workflow `main.yml` y licencia) + una línea: builds no oficiales de `turso.exe` para Windows x64 compilados desde los tags de `tursodatabase/turso-cli`.
2. **Aviso**: no oficial, sin afiliación; enlace al proyecto upstream y a su opción oficial de instalación.
3. **Instalación**: descarga desde `https://github.com/meitrix8208/turso-cli-windows/releases/latest/download/turso.exe` (PowerShell `Invoke-WebRequest`), verificación con `Get-FileHash` comparado con `checksums.txt`, mover a una carpeta (p. ej. `$env:LOCALAPPDATA\Programs\turso`) y añadirla al PATH de usuario; comprobar con `turso --version`.
4. **Actualizar**: repetir la descarga.
5. **Uso rápido**: 4–5 comandos básicos (`auth login`, `db create`, `db list`, `db shell`) + enlace a la doc oficial.
6. **Cómo funciona**: cada domingo 05:00 UTC; consulta el último release upstream; si no existe `build-vX.Y.Z` aquí, compila en `windows-latest` con la versión de Go del `go.mod` upstream, verifica `--version`, publica `turso.exe` + `checksums.txt`. Si falla, se reintenta el domingo siguiente.
7. **Compilar una versión concreta**: Actions → *Turso CLI Build and Release* → *Run workflow* con `X.Y.Z`, o `gh workflow run main.yml -f version=X.Y.Z`. Las versiones antiguas no se marcan como Latest.
8. **Licencia**: MIT del proyecto upstream.

Sin bloques de emojis en encabezados; tono directo.

- [ ] **Step 2: Verificar enlaces y comandos**

Run: `grep -nE 'last_version|golang:1\.|Docker|docker' README.md`
Expected: sin coincidencias (nada del diseño viejo).

- [ ] **Step 3: Commit**

```bash
git add README.md
git commit -m "Reescribir README: instalación, verificación y funcionamiento del build"
```

---

### Task 3: Verificación en GitHub

Requiere confirmación del usuario antes de los pasos 1 y 4 (push y creación de un release real).

- [ ] **Step 1: Push de la rama** — `git push -u origin rework-workflow`

- [ ] **Step 2: Dispatch sin input** — `gh workflow run main.yml --ref rework-workflow`; esperar con `gh run watch`.
Expected: verde; `check` emite notice "ya publicada" para 1.0.34; `build-release` skipped.

- [ ] **Step 3: Dispatch con input inválido** — `gh workflow run main.yml --ref rework-workflow -f version='1.0'`
Expected: `check` falla con "Versión inválida".

- [ ] **Step 4: Dispatch con 1.0.28** (existe upstream, no tiene release aquí) — `gh workflow run main.yml --ref rework-workflow -f version=1.0.28`
Expected: verde; log del smoke test muestra `v1.0.28`; `gh release view build-v1.0.28` lista `turso.exe` y `checksums.txt`; `gh release list --limit 3` sigue mostrando `build-v1.0.34` como **Latest**.

- [ ] **Step 5: Descargar y verificar checksum localmente**
Run: `gh release download build-v1.0.28 -D <scratchpad>/v1028 && cd <scratchpad>/v1028 && sha256sum -c checksums.txt && ./turso.exe --version`
Expected: `turso.exe: OK` y versión `v1.0.28`.

- [ ] **Step 6: Integrar** — usar superpowers:finishing-a-development-branch (PR a `main`).
