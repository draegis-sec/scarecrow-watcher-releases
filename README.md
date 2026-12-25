# DRAEGIS WATCHER — Canal de actualizaciones

Este repositorio **público** es el canal de **auto-actualización** de DRAEGIS WATCHER.

El código fuente de WATCHER vive en un repositorio **privado**. Por eso los equipos de
los clientes **no** se actualizan desde ahí: leen aquí un manifiesto firmado y, solo si la
firma corresponde a DRAEGIS, descargan e instalan la versión nueva.

## Qué hay aquí

- **`latest.json`** — el manifiesto de la última versión. Contiene la versión, la URL del
  instalador, su `sha256` y una **firma** digital de DRAEGIS.
- **Releases** (pestaña *Releases* de GitHub) — cada versión publica su `ScarecrowWatcher-Setup.exe`
  como archivo adjunto.

## Por qué es seguro que sea público

- La confianza **no** viene del origen, sino de la **firma**: el equipo del cliente verifica
  la firma del `latest.json` con la llave pública de DRAEGIS que trae embebida. Un instalador
  que no esté firmado por DRAEGIS se **ignora**.
- Además se comprueba el **SHA256** del instalador descargado antes de ejecutarlo.
- El instalador, sin una **licencia** válida de ese equipo, solo funciona en modo lectura.

La **llave privada** de firma nunca está aquí ni en ningún repositorio: vive solo en el equipo
del emisor.

## Cómo publicar una versión nueva

Ver **[COMO-PUBLICAR.md](COMO-PUBLICAR.md)**.
