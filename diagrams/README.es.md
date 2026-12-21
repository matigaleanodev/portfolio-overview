# Fuentes del diagrama

[English](README.md)

El diagrama de arquitectura se genera con [Archify](https://github.com/tt-a1i/archify). Cada idioma tiene una fuente JSON editable y dos SVG generados, uno para el tema claro y otro para el oscuro.

| Idioma  | Fuente                                                                                   | Generado                                                                                                                              |
| ------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Español | [`portfolio-architecture.es.architecture.json`](portfolio-architecture.es.architecture.json) | [claro](rendered/portfolio-architecture.es-light.svg) · [oscuro](rendered/portfolio-architecture.es-dark.svg) |
| Inglés  | [`portfolio-architecture.en.architecture.json`](portfolio-architecture.en.architecture.json) | [claro](rendered/portfolio-architecture.en-light.svg) · [oscuro](rendered/portfolio-architecture.en-dark.svg) |

Cuando cambie un componente o una relación, actualizá las dos fuentes y regenerá los dos idiomas desde esta carpeta:

```bash
archify validate architecture portfolio-architecture.es.architecture.json --quality showcase
archify export-svg architecture portfolio-architecture.es.architecture.json rendered/portfolio-architecture.es --theme both --quality showcase
```

Repetí con la fuente `en`. Antes de regenerar, contrastá las relaciones con las [fuentes técnicas](../docs/architecture.es.md). Los SVG generados incluyen los avisos de licencia de Archify. Los visores interactivos están publicados en [matiasgaleano.dev/architecture/portfolio/es](https://matiasgaleano.dev/architecture/portfolio/es) y [matiasgaleano.dev/architecture/portfolio/en](https://matiasgaleano.dev/architecture/portfolio/en).
