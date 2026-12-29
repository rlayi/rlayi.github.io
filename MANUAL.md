# Manual del sitio

Este sitio es un fichero. El diseño está en `index.html` y **no necesitas tocarlo**. Todo el contenido vive en dos archivos:

- `contenido/fichas.json`: las fichas (investigaciones, escritos, observatorio, docencia, asesorías, herramientas, proyectos).
- `contenido/perfil.json`: tu nombre, tu presentación, tu correo y tu formación.

Las fotos van en la carpeta `fotos/`.

## 1. Subir el sitio a GitHub (una sola vez)

1. En github.com crea un repositorio público llamado exactamente `rlayi.github.io`.
2. Entra al repositorio, elige **Add file → Upload files** y arrastra **todo el contenido** de la carpeta del sitio: `index.html`, `MANUAL.md`, `.pages.yml` y las carpetas `contenido` y `fotos`. Pulsa **Commit changes**.
   - El archivo `.pages.yml` empieza con un punto y algunos computadores lo ocultan. Si no lo ves, actívalo en tu explorador de archivos ("mostrar archivos ocultos"), o créalo después desde GitHub con **Add file → Create new file**, pegando su contenido.
3. Ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**, la rama **main** y la carpeta **/ (root)**. Guarda.
4. En uno o dos minutos el sitio queda en `https://rlayi.github.io`.

## 2. Conectar Pages CMS (una sola vez)

1. Entra a **https://app.pagescms.org** y pulsa **Sign in with GitHub**.
2. Autoriza a Pages CMS a ver el repositorio `rlayi.github.io`.
3. Elige el repositorio. A la izquierda verás dos secciones: **Fichas** y **Perfil y currículum**. Ya están configuradas por el archivo `.pages.yml`.

## 3. Publicar una ficha nueva

1. En Pages CMS abre **Fichas** y pulsa el botón para agregar un elemento a la lista.
2. Llena el formulario. Lo mínimo es:
   - **Código**: letras y números, sin espacios ni puntos. Sigue la lógica del fichero: si la ficha nueva continúa la idea de la ficha `2`, ponle `2e`; si abre un tema nuevo, usa el siguiente número libre (`10`, `11`…).
   - **Título** y **Tipo**.
   - **Resumen**: una o dos líneas. Es lo que se ve en la portada.
3. Opcional: año, lugar, estado, texto completo, imágenes, etiquetas.
4. **Conecta con**: escribe los códigos de las fichas relacionadas (por ejemplo `1` y `2c`). Así se arma el mapa de fichas, y en cada ficha aparecen "Conecta con" y "La citan".
5. Pulsa **Save**. En uno o dos minutos la ficha aparece en el sitio.

## 4. Fotos

En el campo **Imágenes** de la ficha pulsa para subir. Pages CMS las guarda en `fotos/`. Antes de subirlas conviene achicarlas: unos 1600 píxeles de ancho y menos de 500 KB cada una. La primera imagen de la ficha es la que aparece en la portada.

## 5. Retirar algo sin borrarlo

Desmarca **Publicado** y guarda. La ficha deja de verse en el sitio pero sigue guardada. Para volver a mostrarla, márcala otra vez.

## 6. Si te equivocas

Cada vez que guardas, GitHub registra una versión. En github.com, dentro del repositorio, abre el archivo (por ejemplo `contenido/fichas.json`) y pulsa **History** para ver todas las versiones anteriores. Desde ahí puedes copiar el contenido de una versión anterior y volver a pegarlo.

## 7. El currículum se actualiza solo

La página **Currículum** se arma con las fichas:

- Un **escrito** aparece en "Publicaciones y manuscritos" cuando su estado es *en preparación*, *enviado*, *en revisión*, *aceptado* o *publicado*. Las referencias se escriben en formato APA 7.
- Cuando un artículo se publique, cambia el estado a *publicado* y llena **Datos de publicación**: revista, volumen, número, páginas y DOI.
- Si el artículo tiene coautores, escríbelos en **Autores** en formato APA (por ejemplo `Layi, R., y Pérez, A.`). Si eres el único autor, deja el campo vacío.
- La formación se edita en **Perfil y currículum**.

Desde la página Currículum puedes imprimir o guardar en PDF.

## 8. Idiomas

El sitio tiene botones ES, EN y PT. Cada ficha tiene dos grupos opcionales, **Inglés** y **Portugués**, con título, resumen y texto. Si un campo queda vacío, se muestra el español y aparece un aviso. Lo mismo pasa en **Perfil y currículum** con tu presentación y tus temas (escribe los temas traducidos en el mismo orden que en español).

## 9. Color de cada ficha

El campo **Color** puede ser automático o elegido: magenta, cian, amarillo o gris. En automático, cada ficha recibe siempre el mismo color según su código.

## 10. PDF

Cada página tiene un botón pequeño, **Imprimir o guardar en PDF**. En el cuadro de impresión del navegador elige "Guardar como PDF". La versión impresa oculta los menús y usa letra más chica.

## 11. Tipos de ficha y su signo

| Signo | Tipos |
|---|---|
| ● Punto | Escrito: artículos, ponencias, ensayos, borradores |
| — Línea | Investigación: líneas de investigación |
| ■ Plano | Docencia y gestión, asesoría, herramienta, proyecto, obra y curaduría y mediación (aparecen en Taller y en el currículum) |
| ◣ Triángulo amarillo | Observatorio: casos con pregunta, método, fuentes y estado |

## 12. Dominio propio (cuando quieras)

Compra el dominio (por ejemplo `robertolayi.art`). En GitHub, **Settings → Pages → Custom domain**, escribe el dominio y guarda. Luego, en el panel del dominio, crea los registros DNS que indica la ayuda de GitHub Pages ("Managing a custom domain").

## 13. Subir un documento en PDF

En la ficha, usa el campo **Documento en PDF**. Al guardar aparece el botón "Descargar documento (PDF)". El archivo queda público, también en el historial de GitHub.

## 14. Formulario de contacto

Está en la Oficina y envía los mensajes por Formspree a tu correo. El enlace se cambia en **Perfil y currículum**. Si lo dejas vacío, el formulario abre el programa de correo de quien escribe.

## 15. Visitas

Las visitas se ven en https://rlayi.goatcounter.com. El panel cuenta por separado cada ficha (`/f-3a`) y cada sección (`/taller`), sin cookies. Solo cuenta en robertolayi.art.

## 16. Lo más reciente

La portada muestra las tres fichas con **Fecha de publicación** más nueva. Pon esa fecha al publicar una ficha y no la cambies al corregir; para las correcciones está **Última actualización**. Si dos fichas tienen la misma fecha, va primero la que está más abajo en la lista.

## 17. Imágenes dentro del texto y ampliadas

Para poner una imagen en medio del texto, escribe en un párrafo aparte `[imagen 2]`. Aparece ahí la segunda imagen de la ficha, y deja de mostrarse arriba. Todas las imágenes de una ficha se agrandan al pulsarlas, así que conviene subirlas de unos 1600 píxeles en su lado más largo.
