# Rehacer el workflow de build/release y el README

Fecha: 2026-12-13 · Tamaño: cambio pequeño (un workflow + README)

## Intención

El repo publica builds no oficiales de `turso.exe` (Windows amd64) a partir de los tags de
`tursodatabase/turso-cli`. El objetivo principal es **que no se rompa**. El run del 2026-12-13
falló porque `curl` sin autenticar a la API de GitHub llegó al rate limit desde la IP compartida
del runner; `jq '.[].name'` recibió un objeto de error y salió con código 5. No había versión nueva.

## Metas

- Detección de versiones autenticada (sin rate limit).
- Fuente de verdad = releases propios `build-vX.Y.Z`; eliminar `.last_version` y los commits automáticos.
- Un build fallido se reintenta solo en la siguiente ejecución programada.
- Verificar que el binario funciona antes de publicar.
- Publicar `checksums.txt` (SHA-256) junto a `turso.exe`.
- Input manual validado y sin inyección de shell.
- README reescrito: instalación en Windows, verificación de checksum, PATH, cómo funciona la
  automatización y cómo forzar una versión.

## No-metas

- arm64 u otras arquitecturas (por ahora).
- winget / scoop / otros canales de distribución.
- Scripts externos o GoReleaser.

## Enfoques considerados

- **A. Un solo workflow rehecho (elegido).** Lo más simple que cubre todo; la única dependencia
  externa (consulta de tags) queda autenticada.
- B. Lógica en `scripts/*.sh`. Testeable localmente, pero es estructura de más para ~30 líneas.
- C. GoReleaser. Pensado para releases del código propio; añade config a mantener sin beneficio aquí.

## Diseño (decidido)

Archivo único `.github/workflows/main.yml`, triggers iguales (cron domingo 05:00 UTC +
`workflow_dispatch` con input opcional `version`).

**Job `check`** (ubuntu-latest, `permissions: contents: read`):
1. Si hay input `version` (pasado vía `env:`, nunca interpolado en `run:`): validar regex
   `^[0-9]+\.[0-9]+\.[0-9]+$`; si no cumple, fallar.
2. Si no hay input: `gh api repos/tursodatabase/turso-cli/releases/latest --jq .tag_name`
   con `GH_TOKEN: ${{ github.token }}`, quitar el prefijo `v`.
3. Si ya existe el release `build-v$VERSION` en este repo (`gh release view`), salida `build=false`.
   En caso contrario `build=true` y `version=$VERSION`.

**Job `build-release`** (windows-latest, `needs: check`, `if: build == 'true'`,
`permissions: contents: write`):
1. `actions/checkout` de `tursodatabase/turso-cli` en `ref: v$VERSION`.
2. `actions/setup-go` con `go-version-file: go.mod`.
3. `go build -trimpath -ldflags "-s -w -X github.com/tursodatabase/turso-cli/internal/cmd.version=v$VERSION" -o turso.exe ./cmd/turso`.
4. Smoke test: `./turso.exe --version` debe contener `v$VERSION`; si no, fallar.
5. Generar `checksums.txt` con SHA-256 de `turso.exe` (formato `sha256sum`: `<hash>  turso.exe`).
6. `softprops/action-gh-release` con tag `build-v$VERSION`, apuntando al commit actual de este repo,
   archivos `turso.exe` y `checksums.txt`, cuerpo con enlace al release upstream.

Además: `concurrency` por workflow para que no corran dos releases a la vez.
Se borra `.last_version` del repo.

## Queda a criterio del implementador

- Versiones exactas de las actions (usar las majors actuales que ya usa el repo).
- Si `--version` de turso imprime en otro formato, ajustar la comparación manteniendo la intención.
- Redacción y estructura final del README (español, sin emojis excesivos, badges actuales).

## Verificación

- `workflow_dispatch` sin input → detecta que v1.0.34 ya existe y no construye (run verde).
- `workflow_dispatch` con una versión upstream que aún no tenga release aquí (p. ej. 1.0.28, que
  parece haberse saltado; confirmar antes) → build, smoke test y release correctos.
- `workflow_dispatch` con input inválido (`1.0`, `1.0.0; rm`) → falla en validación.
