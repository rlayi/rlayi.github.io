# ECEP 2026 · Artes Visuales (Media) — app de estudio

App web autocontenida con el **resumen** del temario y **flashcards** interactivas.

- 🃏 **Flashcards**: toca la tarjeta para voltearla. «Lo sé» / «Repasar» guardan el avance en el dispositivo (localStorage).
- 📚 **Resumen**: los tres dominios completos + facsímil resuelto + erratas, en acordeones.
- 📱 **PWA**: se puede «Añadir a pantalla de inicio» en el iPhone y estudiar **sin conexión** tras la primera visita.

## Archivos

| Archivo | Función |
| --- | --- |
| `index.html` | La app completa (HTML + CSS + JS + datos, todo en uno). |
| `manifest.webmanifest` | Manifiesto PWA (nombre, íconos, color). |
| `sw.js` | Service worker para caché offline. |
| `icon-192.png` / `icon-512.png` / `apple-touch-icon.png` | Íconos de la app. |

## Cómo usarla en el iPhone

1. Abre la URL en Safari: `https://rlayi.github.io/ecep-2026/`
2. Toca **Compartir** (📤) → **Añadir a pantalla de inicio** → **Añadir**.
3. Se crea un ícono «ECEP Artes». Ábrelo y funciona como app, incluso sin conexión.

También puedes guardar solo el `index.html` en Archivos y abrirlo en Safari (funciona, aunque sin el modo offline automático del service worker).

## Publicar en GitHub Pages

La carpeta vive dentro del repo `rlayi/rlayi.github.io` en la ruta `ecep-2026/`, por lo que se publica automáticamente en `https://rlayi.github.io/ecep-2026/`.

Para actualizarla, copia los archivos a esa carpeta del repo y haz commit/push.
