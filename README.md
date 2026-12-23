# Web academica personal

Sitio estatico (HTML/CSS plano) para GitHub Pages.

## Estructura

- `index.html`: portada. Solo trabajo academico, con secciones ancladas About
  (#about), Research (#research) y Contact (#contact).
- `writing.html`: Other Publications. Refereed publications, book chapters,
  policy reports, articles and blogposts y book
  reviews. Los titulos en castellano llevan la traduccion al ingles detras, en
  un `<span class="translation">[...]</span>`.
- `blog.html`: indice del blog, mismo formato que `writing.html` (titulo en
  castellano + traduccion).
- `blog/`: un HTML por post (`lang="es"`), con rutas relativas `../`.
- `gallery.html`: dos pestanas, Photography y Books I find interesting
  (`gallery.html#books`). Pestanas y visor de fotos en un `<script>` al final.
- `css/style.css`: unica hoja de estilos, compartida por todas las paginas.
- `files/`: PDFs (cv.pdf). Nombres en minusculas y sin espacios.
- `photos/`: imagenes optimizadas para web (JPG, <=2000 px de lado largo). Los
  originales en alta resolucion van en `photos/originals/`, excluida del repo.

- `photos/gallery/`: fotos grandes (visor); `photos/gallery/small/`: las mismas
  a 900 px de ancho (1200 la panoramica), para la cuadricula y los moviles.
- `photos/books/`: portadas de libros, <=400 px de ancho.
- `photos/blog/`: imagenes de los posts, con el slug del post como prefijo.

La nav es identica en todas las paginas (incluidos los posts de `blog/`). Al
anadir o quitar una entrada hay que tocarlas todas. La pagina activa lleva
`class="active"` en su enlace; en los posts, el activo es Blog.

## Publicar

1. Crear en GitHub el repositorio `carlos-sunyer.github.io`.
2. `git push -u origin main` (el remote ya esta configurado).
3. En Settings > Pages, comprobar que sirve desde la rama `main` (raiz).

La web queda en https://carlos-sunyer.github.io

## Anadir un paper nuevo

Copiar un bloque `<article class="paper">...</article>` en la seccion
correspondiente de `index.html`, editar titulo, coautores y enlaces, y hacer
commit + push. Para una entrada nueva en `writing.html`, mismo bloque mas la
linea de traduccion si el titulo esta en castellano.

## Anadir un libro a la galeria

Guardar la portada en `photos/books/<slug>.jpg` (<=400 px de ancho) y copiar un
bloque `<li>...</li>` de la lista `.books` de `gallery.html`, con el ancho y alto
de la imagen. `lang="es"` si el titulo esta en castellano.

## Anadir una foto a la galeria

Guardar la grande y la ligera con el mismo nombre y anadir un `<a class="shot">`
a una fila `.row`. `--r` es ancho / alto; el pie del visor es el `alt`.

## Anadir un post

1. Copiar `blog/limitar-alquiler.html` a `blog/<slug>.html` y cambiar `<title>`,
   `description`, `h1`, fecha y cuerpo. Las figuras van en
   `<figure>` con `<figcaption>` para la fuente; `class="narrow"` para graficos
   altos que no deben ocupar todo el ancho.
2. Imagenes en `photos/blog/<slug>-*.jpg`.
3. Anadir la entrada arriba del todo en `blog.html` (orden cronologico inverso).
4. SEO: en la cabecera del post nuevo, cambiar canonical, `og:*`,
   `article:published_time` y el bloque JSON-LD `BlogPosting` (titulo,
   descripcion, fechas, URL). Anadir la URL a `sitemap.xml`.

## SEO

Cada pagina lleva canonical, favicon, Open Graph y Twitter Card en la cabecera.
La portada lleva un JSON-LD `Person`; cada post, un `BlogPosting`.
`robots.txt` y `sitemap.xml` en la raiz; actualizar `lastmod` al cambiar una
pagina de forma sustancial.

## Ver en local

`py -m http.server 8000` en la raiz, y abrir http://localhost:8000
(configurado ya en `.claude/launch.json`). El servidor de Python es de un solo
hilo y suelta ERR_CONNECTION_RESET cuando la galeria pide las 13 fotos a la vez.
Es del servidor, no de la web.
