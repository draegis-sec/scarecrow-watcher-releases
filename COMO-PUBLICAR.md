# Cómo publicar una versión nueva de WATCHER

> Guía para Abraham. Nadie más necesita hacer esto.
> La **llave privada** de firma la tienes solo tú; sin ella no se puede publicar.
> WATCHER firma sus actualizaciones con la **misma llave `update` de toda tu suite**
> (`update-private.pem`), no con la de licencias. Si usas otra, el firmador avisa
> "La clave privada no coincide…" y no genera nada.

## 1. Sube el número de versión

En el repositorio **privado** de WATCHER, cambia `<Version>` en los tres `.csproj`
(App, Service, Setup) a la nueva, por ejemplo `1.5.2`. Deben quedar iguales.

## 2. Compila y arma el instalador

Ejecuta el script de empaquetado de Windows (el que ya usas):

```powershell
.\COMPILAR_Y_PREPARAR_WINDOWS.ps1 -OmitirPruebas -ValidadoEnTestSafe2
```

Eso deja el instalador firmado `ENTREGA_WINDOWS\ScarecrowWatcher.Setup.exe` listo.

## 3. Firma el manifiesto (con tu llave privada `update`)

Desde la raíz del repositorio privado de WATCHER:

```powershell
dotnet run --project tools/Watcher.UpdateSigner -- `
  --setup "ENTREGA_WINDOWS\ScarecrowWatcher.Setup.exe" `
  --version 1.5.2 `
  --url "https://github.com/dreamhell-dotcom/scarecrow-watcher-releases/releases/download/v1.5.2/ScarecrowWatcher.Setup.exe" `
  --private-key "D:\DREAMHELL PROJECT\1 GESTION\Claves privadas\update-private.pem" `
  --notes "Qué trae esta versión" `
  --out "latest.json"
```

Eso genera un **`latest.json`** firmado (firma RSA). La `--url` debe apuntar al archivo
que subirás en el paso 4. El firmador calcula el SHA256 del instalador solo.

## 4. Publica en este repositorio (el público)

1. Crea un **Release** nuevo con la etiqueta `v1.5.2` y adjunta el `ScarecrowWatcher.Setup.exe`:
   ```powershell
   gh release create v1.5.2 "ENTREGA_WINDOWS\ScarecrowWatcher.Setup.exe" `
     --repo dreamhell-dotcom/scarecrow-watcher-releases `
     --title "DRAEGIS Watcher 1.5.2" --notes "Qué trae esta versión"
   ```
2. Reemplaza el **`latest.json`** de la rama `main` por el que firmaste:
   ```powershell
   gh api -X PUT repos/dreamhell-dotcom/scarecrow-watcher-releases/contents/latest.json `
     -f message="latest.json 1.5.2" `
     -f content="$([Convert]::ToBase64String([IO.File]::ReadAllBytes('latest.json')))" `
     -f sha="$(gh api repos/dreamhell-dotcom/scarecrow-watcher-releases/contents/latest.json --jq .sha)"
   ```
   (Solo la primera vez no hace falta `-f sha=...`, porque aún no existía el archivo.)

## 5. Listo

Cada equipo con WATCHER revisa el canal cada pocas horas. Al ver la versión nueva, verifica la
firma y el SHA256, y se actualiza solo. También hay un botón **Buscar actualizaciones** dentro
de la app. Para probarlo desde consola en un equipo ya instalado:

```powershell
& "C:\Program Files\Draegis\ScarecrowWatcher\Service\ScarecrowWatcher.Service.exe" --check-update
```

## Apagar o redirigir la actualización en un equipo

- Apagar: crea un archivo vacío `update.off` en
  `C:\ProgramData\Draegis\ScarecrowWatcher\`.
- Cambiar el canal (sin recompilar): pon la URL en
  `C:\ProgramData\Draegis\ScarecrowWatcher\update.url`.
