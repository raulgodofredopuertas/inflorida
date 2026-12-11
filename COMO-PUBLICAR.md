# Cómo publicar un artículo

1. Sube las fotos a `assets/img/` (mejor en .jpg y de menos de 2000 px de ancho).
2. Crea un archivo en `_articulos/` con un nombre sin espacios ni tildes, por ejemplo `n8-viaje-a-roma.html`.
3. Empieza el archivo con este bloque de datos y debajo pega el texto en HTML:

```
---
title: "Título del artículo"
antetitulo: "Opcional: Entrevista, Opinión…"
subtitulo: "Opcional"
entradilla: "Opcional: el párrafo de entrada"
seccion: "erasmus"          # florida-news, erasmus, english-corner, filosofia, arte-y-cultura, comic-zone
numero: 8                   # número de la revista al que pertenece
orden: 1                    # posición dentro del número
autores: "Nombre Apellido, Nombre Apellido"
fecha: "12/03/2027"         # opcional
imagen: "/assets/img/n8/foto.jpg"   # foto de la tarjeta en portada (opcional)
imagen_cabecera: true       # opcional: muestra esa foto grande arriba del artículo
destacado: true             # opcional: artículo principal de la portada (solo uno)
---
<p class="capital">Primer párrafo (con letra capital)…</p>
<h3 class="intertitulo">Un intertítulo</h3>
<p>Más texto…</p>
<figure><img src="{{ site.baseurl }}/assets/img/n8/foto.jpg" alt=""><figcaption>Pie de foto</figcaption></figure>
```

4. Al guardar el cambio en `main`, la web se actualiza sola en uno o dos minutos.

## Cómo añadir un número nuevo a la hemeroteca

1. Sube el PDF a `numeros/pdf/` (si pesa más de 25 MB, comprímelo antes).
2. Sube la portada a `assets/img/portadas/`.
3. Añade un bloque arriba del todo en `_data/numeros.yml` y cambia `numero_actual` en `_config.yml`.
