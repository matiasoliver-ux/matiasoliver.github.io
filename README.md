# Sitio de Matías Oliver (teatro)

Sitio estático y gratuito, pensado para que Google lo encuentre al buscar
"Matías Oliver". Se publica en GitHub Pages (sin costo, sin dominio).

## Estructura

| Carpeta / archivo | Qué es |
|---|---|
| `pdf/` | **Tus obras en PDF.** El nombre del archivo es el título de la obra |
| `actualizar.command` | Doble clic: regenera el sitio |
| `publicar/` | **El sitio listo.** Es lo único que se sube a GitHub |
| `contenido/` | Textos copiados de tu sitio de Wix (bio, currículum, premios, epígrafes) |
| `construir.py` | El programa que arma el sitio |

Todo el texto del sitio sale de tu página de Wix; no se agregó contenido nuevo.

## Agregar una obra nueva

1. Guardá el PDF en la carpeta `pdf/` con el título como nombre, por ejemplo
   `La casa vacía.pdf`.
2. Opcional: si querés una sinopsis, creá al lado un archivo de texto con el
   mismo nombre, `La casa vacía.txt`, y escribila ahí. Mejora mucho la
   visibilidad en Google, porque es el texto que Google lee.
3. Doble clic en `actualizar.command`. Se abre la carpeta `publicar/`.
4. En tu repositorio de GitHub: **Add file → Upload files**, arrastrá todo el
   contenido de `publicar/` y tocá **Commit changes**. GitHub reemplaza lo
   que cambió.

La obra nueva aparece en la portada, tiene su propia página con el PDF para
descargar y se suma al mapa del sitio que lee Google.

## Los PDF que ya están en Wix

En Wix hay PDF de cuatro obras: *El Pozo*, *Isabel y Rosarito*, *Pobre Diablo*
y *Portero*. Descargalos desde cada página de Wix y guardalos en `pdf/` con
ese mismo nombre (por ejemplo `Pobre Diablo.pdf`). Al actualizar, cada uno
se asocia a la página de su obra.

## Publicar en GitHub Pages (una sola vez)

1. Creá una cuenta gratuita en https://github.com. El nombre de usuario
   define la dirección: con el usuario `matiasoliver`, el sitio queda en
   `https://matiasoliver.github.io`.
2. Si tu usuario no es `matiasoliver`, cambiá `"url"` en `contenido/sitio.json`
   por `https://TU-USUARIO.github.io` y hacé doble clic en `actualizar.command`.
3. En GitHub: **New repository**, con nombre exactamente `TU-USUARIO.github.io`,
   público. Crealo.
4. En el repositorio: **Add file → Upload files**. Abrí la carpeta `publicar/`
   en Finder, seleccioná **todo su contenido** (no la carpeta en sí) y
   arrastralo a la página. **Commit changes**.
5. En unos minutos el sitio está en línea en `https://TU-USUARIO.github.io`.

## Pedirle a Google que lo indexe

1. Entrá a https://search.google.com/search-console con tu cuenta de Google.
2. **Agregar propiedad → Prefijo de la URL** → `https://TU-USUARIO.github.io/`.
3. Método **Etiqueta HTML**: copiá solo el valor de `content="..."`, pegalo en
   `"google_verificacion"` dentro de `contenido/sitio.json`, hacé doble clic en
   `actualizar.command` y volvé a subir el contenido de `publicar/` a GitHub.
4. Volvé a Search Console y tocá **Verificar**.
5. Menú **Sitemaps** → escribí `sitemap.xml` → **Enviar**.
6. Menú **Inspección de URLs** → pegá la dirección de la portada →
   **Solicitar indexación**. Repetí con el currículum y las obras premiadas.

Google suele tardar entre unos días y algunas semanas en mostrarlo.

## Para que aparezca más arriba

- Sumá **sinopsis** a las obras (un `.txt` al lado de cada PDF): es el texto
  que Google lee. Hoy solo *El Pozo* tiene una, porque es la única que tenía
  sinopsis en Wix.
- Poné el link del sitio nuevo en tu **bio de Instagram**, en LinkedIn y en
  cualquier página que ya te mencione (certámenes, editoriales, escuelas).
- En el sitio de Wix, agregá un aviso visible con el link al sitio nuevo.
- Agregá tu email en `contenido/sitio.json` para que la página de contacto
  sirva para pedir derechos de representación.

## Imágenes

Por ahora las imágenes se cargan desde Wix. Si algún día borrás el sitio de
Wix, descargalas, ponelas en una carpeta `imagenes/` y cambiá los links en
`contenido/obras.json`.
