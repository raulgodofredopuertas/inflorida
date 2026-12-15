# InFlorida Magazine · web

Periódico digital de **InFlorida Magazine**, la revista del IES La Florida (Las Torres de Cotillas): https://inflorida.es

La web se genera con [Jekyll](https://jekyllrb.com/), el sistema que GitHub Pages usa de serie: no hay que instalar nada, GitHub la construye sola cada vez que cambia algo en la rama `main`.

## Qué hay en cada carpeta

| Carpeta / archivo | Qué es |
|---|---|
| `_articulos/` | Un archivo por artículo (texto + datos: título, sección, autores, foto…) |
| `_data/secciones.yml` | Lista de secciones y su color |
| `_data/numeros.yml` | Hemeroteca: números publicados con su PDF y portada |
| `numeros/pdf/` | PDF de cada número (versión ligera para web) |
| `assets/img/` | Fotos e ilustraciones, portadas y formas geométricas del IES |
| `assets/css/estilo.css` | Diseño de la web (paleta y tipografías de la identidad del IES) |
| `_layouts/`, `_includes/` | Plantillas de las páginas |
| `index.html` | Portada |

Para publicar un artículo nuevo, mira [COMO-PUBLICAR.md](COMO-PUBLICAR.md).

## Verla en tu ordenador (opcional)

```
gem install jekyll
jekyll serve
```
y abre http://localhost:4000

Contenido © IES La Florida · CC BY-NC-ND 4.0
