# Hitzez hitz

App para repasar euskera: palabras, frases de casos y verbos, y tablas de nor-nori-nork. Se instala desde el navegador en Android, Windows e iPhone y funciona sin conexión.

**App:** [pepventura.github.io/hitzez-hitz](https://pepventura.github.io/hitzez-hitz/)

<img src="docs/captura.png" alt="Pantalla principal de Hitzez hitz: un caserío con los juegos en las ventanas y el repaso de hoy en la puerta" width="300">

## Manuales

| | Castellano | Euskara |
| --- | --- | --- |
| Usuarios / Erabiltzaileak | [Manual de usuario](docs/manual-de-usuario.md) | [Erabiltzailearen eskuliburua](docs/erabiltzailearen-eskuliburua.md) |
| Profesora / Irakaslea | [Guía de la profesora](docs/guia-de-la-profesora.md) | [Irakaslearen gida](docs/irakaslearen-gida.md) |

## Cómo funciona

- **Datos de cada persona:** las palabras y el progreso se guardan en el navegador de cada aparato. No hay cuentas. Cada uno hace su copia de seguridad en **Progreso → Copia de seguridad**.
- **Palabras compartidas:** la app lee una hoja de Google publicada como CSV, cuyo enlace está en `config.js`. Solo coge las filas con **sí** en la columna **Publicar**. Lo nuevo llega al abrir la app con internet; lo que se corrige o se borra en la hoja se corrige o se borra en la app, salvo que el usuario lo haya editado.
- **Sin conexión:** `sw.js` guarda la app para usarla sin internet y descarga las versiones nuevas cuando hay conexión.

## Cambiar la app

1. Edita `index.html`. Sube el número de `APPV` y añade una entrada arriba de `CHANGES`, en castellano y en euskera: es lo que se ve al pulsar el número de versión, junto al título.
2. En `sw.js`, sube el número de `VERSION` (por ejemplo, de `hitzez-v3` a `hitzez-v4`). Así los aparatos descargan la versión nueva.
3. Sube los dos archivos. Cada uno recibe el cambio la próxima vez que abra la app con internet.

Para cambiar la hoja de palabras, edita el enlace de `config.js`. Tiene que ser el enlace de **Archivo → Compartir → Publicar en la web**, en formato CSV y de la pestaña **Palabras**.

## Archivos

| Archivo | Para qué sirve |
| --- | --- |
| `index.html` | La app |
| `config.js` | Enlace de la hoja de Google |
| `sw.js` | Funcionamiento sin conexión y actualizaciones |
| `manifest.webmanifest`, `icon-*.png` | Nombre e iconos de la app instalada |
| `.nojekyll` | Hace que GitHub Pages publique los archivos tal cual |
| `docs/` | Manuales |
