# Hitzez hitz

App para repasar euskera: palabras, frases de casos y verbos, y tablas de nor-nori-nork. Se instala en Android, Windows e iPhone desde el navegador y funciona sin conexión.

Las palabras y el progreso de cada persona se guardan en su propio aparato. No hay cuentas ni contraseñas.

---

## 1. Subir la app a GitHub

1. Entra en [github.com](https://github.com) con tu cuenta y pulsa **New** (nuevo repositorio).
2. Nombre: `hitzez-hitz`. Déjalo en **Public** y pulsa **Create repository**.
3. En la página del repositorio vacío, pulsa **uploading an existing file**.
4. Arrastra **todos los archivos** de esta carpeta (no la carpeta en sí) y pulsa **Commit changes**.
5. Ve a **Settings → Pages**. En **Source** elige **Deploy from a branch**, rama **main** y carpeta **/ (root)**. Pulsa **Save**.
6. Espera uno o dos minutos y recarga esa página. Arriba saldrá el enlace de la app:
   `https://TU-USUARIO.github.io/hitzez-hitz/`

Ese es el enlace que pasas a tus amigos.

## 2. Instalarla

- **Android:** abre el enlace en Chrome, pulsa **⋮** y luego **Instalar aplicación** (o **Añadir a pantalla de inicio**).
- **Windows:** ábrelo en Chrome o Edge y pulsa el icono de instalar de la barra de direcciones.
- **iPhone:** ábrelo en Safari, pulsa **Compartir** y luego **Añadir a pantalla de inicio**.

## 3. Pasar tus datos desde la versión de Claude

Hazlo en cada aparato (móvil y PC), porque cada uno guarda lo suyo.

1. Abre la versión de Claude e inicia sesión.
2. Ve a **Progreso → Copia de seguridad → Copiar copia completa**.
3. Abre la app nueva, ve a **Progreso → Copia de seguridad**, pega el texto y pulsa **Restaurar**.

Se pasan las palabras, las frases, el progreso (también el de las tablas) y los ajustes.

Tus amigos pueden hacer lo mismo desde la versión de Claude, en el mismo navegador donde la usaban.

**Importante:** si borras los datos del navegador o desinstalas la app, se borra tu lista. Haz de vez en cuando una copia en **Progreso → Copia de seguridad** (**Descargar archivo** o **Copiar copia completa**) y guárdala en Drive. La app te avisa si pasan más de dos semanas sin copia.

## 4. Formulario para la profesora

### Crear el formulario

1. Entra en [forms.google.com](https://forms.google.com) y crea un formulario en blanco. Llámalo, por ejemplo, «Hitzez hitz: palabras de la semana».
2. Añade estas preguntas, **con estos nombres** (la app las reconoce por el nombre):

| Pregunta | Tipo | Obligatoria | Notas |
|---|---|---|---|
| **Euskera** | Respuesta corta | Sí | Descripción: «Para una frase, pon entre corchetes la parte que se oculta: Nerea [eskolatik] dator.» |
| **Castellano** | Respuesta corta | Sí | |
| **Nivel** | Casillas: A1, A2, B1, B2 | Sí | Se pueden marcar varias. |
| **Juego** | Opción múltiple: Casos, Verbos | No | Solo para frases. Si no se elige, va a Casos. |
| **Respuestas falsas** | Respuesta corta | No | Solo para frases, separadas por comas. Sin ellas, hay que escribir la respuesta. |
| **Nota** | Respuesta corta | No | Una regla o una pista. |
| **Tema** | Respuesta corta | No | Si se deja vacía, sale como «Compartidas». |

3. En **Configuración**, comprueba que no pide iniciar sesión ni recoger correos, para que la profesora lo pueda rellenar sin problemas.

Una palabra o una frase por envío. Lo que lleva corchetes es una frase; lo demás, una palabra.

### Conectar las respuestas a una hoja

1. En el formulario, pestaña **Respuestas → Vincular con Hojas de cálculo → Crear una hoja de cálculo**.
2. En la hoja: **Archivo → Compartir → Publicar en la web**.
3. Elige la pestaña de respuestas (normalmente **Respuestas de formulario 1**) y el formato **Valores separados por comas (.csv)**. Pulsa **Publicar** y copia el enlace.

### Decirle a la app dónde está la hoja

1. En tu repositorio de GitHub, abre el archivo `config.js` y pulsa el **lápiz** (editar).
2. Pega el enlace entre las comillas de `hoja: ""`. Quedará así:
   `hoja: "https://docs.google.com/spreadsheets/d/e/..../pub?gid=...&single=true&output=csv"`
3. Pulsa **Commit changes**.

Desde ese momento, cada vez que alguien abre la app con internet, recibe lo nuevo de la hoja. Google tarda unos minutos en actualizar la hoja publicada.

### Corregir o quitar algo

- **Corregir:** cambia la celda en la hoja. La app lo corrige en todos, salvo a quien ya la haya editado por su cuenta.
- **Quitar:** borra la fila de la hoja. Desaparece de la app (con su progreso), salvo a quien la haya editado.

### Revisar antes de publicar (opcional)

Si quieres aprobar cada envío: añade en la hoja una columna con el título **Publicar** y escribe **sí** en las filas que valgan. Cuando esa columna existe, la app solo coge las filas marcadas.

Pasa el enlace del formulario solo a la profesora: cualquiera que lo tenga puede enviar palabras.

## 5. Cambios en la app

Si cambias `index.html`, sube también `sw.js` con un número nuevo en `VERSION` (por ejemplo `hitzez-v2`). Cada uno recibe la versión nueva la próxima vez que abra la app con internet.

## Archivos

- `index.html`: la app.
- `config.js`: el enlace de la hoja de Google.
- `sw.js`: hace que funcione sin conexión.
- `manifest.webmanifest` e `icon-*.png`: nombre e iconos de la app instalada.
