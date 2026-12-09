# Guía rápida — editar tu portafolio

Todo el portafolio vive en **un solo archivo**: `index.html` (en la carpeta del repo).

## 1. Cambiar el texto (las "carpetas")

Busca `const FOLDERS = [...]`. Cada carpeta es un objeto:

```js
{ label:'Sobre mí', meta:'Bio', style:'white', text:'Artista-educador y grabador…' },
```

| Campo | Qué es |
|---|---|
| `label` | Nombre de la pestaña |
| `meta` | Texto chico a la derecha (`'Bio'`, `'Obra'`, `'2026'`) |
| `text` | Lo que aparece en la ficha al abrirla |
| `style` | Color de carpeta: `'white'`, `'red'`, `'gray'`, `'black'` o `'img'` (foto) |
| `link` | *(opcional)* enlace "Abrir →" (ej. Sonríe, GitHub) |

## 2. Agregar una sección nueva

Copia una línea y pégala antes del `];`, cambiando los datos:

```js
{ label:'Fotografía', meta:'Serie', style:'img', art:'dusk', text:'Mi serie nueva.' },
```

Con enlace:

```js
{ label:'Fotografía', meta:'Serie', style:'img', art:'dusk', text:'Mi serie nueva.', link:'https://…' },
```

## 3. Cambiar colores

En el bloque `:root` (arriba del `<style>`):

```css
--bg:#000;      /* fondo de la página */
--red:#e3341f;  /* color de acento (carpetas rojas) */
--gray:#5d6466; /* gris */
```

## 4. Cambiar la letra

La tipografía es **Inter**, cargada en 3 líneas `<link>` (CDN). Para otra fuente: cambia esas 3 líneas y el `--sans:'Inter',…` por tu fuente.

## 5. Poner fotografías

**a) La carpeta grande (fondo):** usa `style:'img'` y el campo `img` con la ruta:

```js
{ label:'Xilografía', meta:'2025', style:'img', img:'img/xilo-01.jpg', text:'Serie de xilografías.' },
```

Crea una carpeta `img/` al lado de `index.html` y mete ahí tus fotos.

*Sin `img`, usa un degradado de muestra con `art:'grain'`, `'earth'`, `'sky'`, `'ink'`, `'dusk'` o `'ochre'`.*

**b) Las 3 miniaturas dentro de la ficha:** hoy son degradados de prueba. Para fotos reales ahí se edita la función `open()` (pedir ayuda para esto).

## 6. Cambiar nombre / cabecera

En el `<body>`:

```html
<header>
  <h1>Roberto Layi</h1>
  <span>artista-educador · docente · investigador</span>
</header>
```

## Publicar los cambios

1. **Pedírmelo a mí** (lo más fácil): "cambia X por Y" y yo edito + subo.
2. **Tú con GitHub Desktop**: edita `index.html` → abre GitHub Desktop → repo `rlayi.github.io` → **Commit** → **Push origin**.

En ~1 minuto queda en vivo en https://rlayi.github.io.
