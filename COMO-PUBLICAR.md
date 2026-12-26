# Cómo publicar una versión nueva de WATCHER

> Guía para Abraham. Nadie más necesita hacer esto.
> La **llave privada** de firma la tienes solo tú; sin ella no se puede publicar.

## 1. Sube el número de versión

En el repositorio **privado** de WATCHER, cambia `<Version>` en los tres `.csproj`
(App, Service, Setup) a la nueva, por ejemplo `1.5.0`. Deben quedar iguales.

## 2. Compila y arma el instalador

Ejecuta el script de empaquetado de Windows (el que ya usas):

```powershell
.\COMPILAR_Y_PREPARAR_WINDOWS.ps1
```

Eso deja el instalador `ScarecrowWatcher.Setup.exe` listo.

## 3. Firma el manifiesto (con tu llave privada)

Desde la raíz del repositorio privado de WATCHER:

```powershell
dotnet run --project tools/Watcher.UpdateSigner -- `
  --setup "RUTA\ScarecrowWatcher.Setup.exe" `
  --version 1.5.0 `
  --url "https://github.com/dreamhell-dotcom/scarecrow-watcher-releases/releases/download/v1.5.0/ScarecrowWatcher.Setup.exe" `
  --private-key "RUTA\clave-privada.pem" `
  --notes "Qué trae esta versión"
```

Eso genera un **`latest.json`** firmado. (La `--url` debe apuntar al archivo que subirás en el paso 4.)

## 4. Publica en este repositorio (el público)

1. Crea un **Release** nuevo con la etiqueta `v1.5.0` y adjunta el `ScarecrowWatcher.Setup.exe`.
   - Rápido con GitHub CLI:
     ```powershell
     gh release create v1.5.0 "RUTA\ScarecrowWatcher.Setup.exe" `
       --repo dreamhell-dotcom/scarecrow-watcher-releases `
       --title "WATCHER 1.5.0" --notes "Qué trae esta versión"
     ```
2. Reemplaza el **`latest.json`** de la rama `main` por el que firmaste:
   ```powershell
   gh api -X PUT repos/dreamhell-dotcom/scarecrow-watcher-releases/contents/latest.json `
     -f message="latest.json 1.5.0" `
     -f content="$([Convert]::ToBase64String([IO.File]::ReadAllBytes('RUTA\latest.json')))" `
     -f sha="$(gh api repos/dreamhell-dotcom/scarecrow-watcher-releases/contents/latest.json --jq .sha)"
   ```
   (La primera vez no hace falta el `-f sha=...`, porque aún no existe el archivo.)

## 5. Listo

Cada equipo con WATCHER revisa el canal cada pocas horas. Al ver la versión nueva, verifica la
firma y el SHA256, y se actualiza solo. Para probarlo en un equipo ya instalado:

```powershell
& "C:\Program Files\Draegis\ScarecrowWatcher\Service\ScarecrowWatcher.Service.exe" --check-update
```

## Apagar o redirigir la actualización en un equipo

- Apagar: crea un archivo vacío `update.off` en
  `C:\ProgramData\Draegis\ScarecrowWatcher\`.
- Cambiar el canal (sin recompilar): pon la URL en
  `C:\ProgramData\Draegis\ScarecrowWatcher\update.url`.
