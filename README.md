# Turso CLI para Windows (builds no oficiales)

[![Build & Release](https://github.com/marr-cloud/turso-cli-windows/actions/workflows/main.yml/badge.svg)](https://github.com/marr-cloud/turso-cli-windows/actions/workflows/main.yml)
[![License](https://img.shields.io/badge/license-MIT-blue)](https://github.com/tursodatabase/turso-cli/blob/main/LICENSE)

Ejecutables `turso.exe` para **Windows x64**, compilados automáticamente desde los releases oficiales de [`tursodatabase/turso-cli`](https://github.com/tursodatabase/turso-cli).

> [!WARNING]
> Esto **no es una distribución oficial** ni tiene relación con Turso. El código es el del proyecto original sin modificaciones; solo se compila para Windows, que upstream no publica como binario. Para soporte, usa el [repositorio oficial](https://github.com/tursodatabase/turso-cli) y su [documentación](https://docs.turso.tech/cli/introduction).

## Instalación

En PowerShell:

```powershell
# 1. Descargar el binario y sus checksums
$dir = "$env:LOCALAPPDATA\Programs\turso"
New-Item -ItemType Directory -Force $dir | Out-Null
$base = "https://github.com/marr-cloud/turso-cli-windows/releases/latest/download"
Invoke-WebRequest "$base/turso.exe"     -OutFile "$dir\turso.exe"
Invoke-WebRequest "$base/checksums.txt" -OutFile "$dir\checksums.txt"

# 2. Verificar la integridad (si no coincide, borra el binario y se detiene)
$esperado = (Get-Content "$dir\checksums.txt").Split(' ')[0]
$real = (Get-FileHash "$dir\turso.exe" -Algorithm SHA256).Hash.ToLower()
if ($real -ne $esperado) {
  Remove-Item "$dir\turso.exe"
  throw "El checksum de turso.exe no coincide; descarga cancelada."
}

# 3. Añadir la carpeta al PATH del usuario (solo la primera vez)
$path = [Environment]::GetEnvironmentVariable('Path', 'User')
if ($path -notlike "*$dir*") {
  [Environment]::SetEnvironmentVariable('Path', "$path;$dir", 'User')
}
```

Abre una terminal nueva y comprueba:

```powershell
turso --version
```

También puedes descargar `turso.exe` a mano desde la [página de releases](https://github.com/marr-cloud/turso-cli-windows/releases/latest).

### Actualizar

Repite los pasos 1 y 2: siempre descargan la última versión publicada.

> [!IMPORTANT]
> El actualizador integrado de Turso (`turso update` y la actualización automática diaria) ejecuta `curl … | sh`, que no funciona en Windows. Desactívalo una vez después de instalar:
>
> ```powershell
> turso config set autoupdate off
> ```

## Uso rápido

```powershell
turso auth login          # iniciar sesión
turso db create mi-db     # crear una base de datos
turso db list             # listar bases de datos
turso db shell mi-db      # abrir una consola SQL
```

Referencia completa: [documentación de Turso CLI](https://docs.turso.tech/cli/introduction).

## Cómo funciona

Un único workflow de GitHub Actions ([`main.yml`](.github/workflows/main.yml)) se ejecuta cada domingo a las 05:00 UTC:

1. Consulta el último release de `tursodatabase/turso-cli`.
2. Si aquí todavía no existe el release `build-vX.Y.Z`, compila esa versión en `windows-latest` con la versión de Go que indica el `go.mod` de upstream.
3. Ejecuta `turso.exe --version` y comprueba que coincide con el tag; si no, no publica nada.
4. Publica `turso.exe` y `checksums.txt` (SHA-256) como release.

Si un build falla, no se crea el release y la versión se vuelve a intentar el domingo siguiente.

Como el workflow ya no hace commits, cada ejecución programada se re-habilita a sí misma vía API para que GitHub no lo desactive tras 60 días sin actividad en el repo. Si aun así apareciera como deshabilitado, actívalo con `gh workflow enable main.yml`.

### Compilar una versión concreta

Desde la pestaña **Actions → Turso CLI Build and Release → Run workflow**, indicando la versión (`X.Y.Z`, sin `v`), o con `gh`:

```powershell
gh workflow run main.yml -f version=1.0.34
```

Si esa versión ya está publicada, el workflow termina sin hacer nada. Las versiones antiguas se publican sin marcarse como *Latest*.

## Licencia

MIT, igual que el [proyecto original](https://github.com/tursodatabase/turso-cli/blob/main/LICENSE).
