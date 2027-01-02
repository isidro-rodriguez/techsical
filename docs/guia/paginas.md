---
hide:
  - toc
---

# Páginas

La portada, los artículos y cómo se comportan imágenes y tablas. Esta página
oculta el índice lateral: el artículo queda centrado.
{ .lead }

## Portada

`template: home.html` en el front matter de `docs/index.md`. El título, la
entradilla, los botones y hasta dos imágenes van en el front matter. Con
imágenes, el texto anterior al primer `##` (la introducción) va en la columna
del hero, al lado de ellas; el resto del Markdown aparece debajo, con el texto
corrido a la medida del artículo y tablas y tarjetas (`tx-cards`) a todo el
ancho. Ver el ejemplo en el [inicio](../index.md).

## Artículos

- **Entradilla**: el primer párrafo con `{ .lead }` (requiere `attr_list`).
- **Índice lateral**: se oculta por página con `hide: [toc]`.
- **Antetítulo**: las migas de pan (`navigation.path`) hacen de antetítulo.
- **Recuadro de datos**: las notas `abstract`, `example` y `quote` usan el
  color principal suave.

## Imágenes y tablas

Las imágenes solas en su párrafo, o dentro de `<figure>`, se centran y nunca se
amplían; su ancho máximo es `figure_max`. Las tablas ocupan todo el ancho del
artículo y se desplazan en horizontal en pantallas estrechas.

### Pies numerados

`pymdownx.blocks.caption` numera figuras y tablas. Con `link_text`, un enlace
vacío a una de ellas escribe su número, que cambia solo al añadir o mover
figuras. Los textos salen en inglés si no se traducen en `zensical.toml`:

```toml
pymdownx.blocks.caption.link_text = true
pymdownx.blocks.caption.types = [
    "caption",
    { name = "figure-caption", prefix = "Figura {}.", link = "figura {}" },
    { name = "table-caption", prefix = "Tabla {}.", link = "tabla {}" },
]
```

```markdown
Como se ve en la [](#fig-lorem), lorem ipsum.

![Lorem ipsum](lorem.png)

/// figure-caption
    attrs: {id: fig-lorem}
Lorem ipsum dolor sit amet.
///
```

Requiere `pymdown-extensions` 14.1 o posterior, y el enlace tiene que estar en
la misma página que la figura.

## Fecha de actualización

Zensical escribe al final de cada artículo la fecha de su último commit:

```toml
[project.plugins.git-revision-date-localized]
locale = "es"
```

Necesita el historial completo: en GitHub Actions, `fetch-depth: 0` en
`actions/checkout`. Las páginas que no tienen commits, como las generadas de la
API, se quitan con `exclude`. La portada (`home.html`) no la muestra.

## Transiciones entre páginas

Al cambiar de página, el contenido se funde con una transición corta y la
cabecera se queda quieta. Si el enlace pulsado contiene una imagen (una tarjeta,
un listado con fotos), esa imagen se desplaza hasta la primera imagen de la
página de destino.

Usa las transiciones de vista entre documentos del navegador (CSS
`@view-transition`): los navegadores que no las admiten cambian de página sin
animación, y con «reducir movimiento» activado tampoco hay animación. Son
incompatibles con la feature `navigation.instant` de Zensical, que cambia de
página sin recargar; el tema no la activa. Se desactivan con
`transitions = false`.
