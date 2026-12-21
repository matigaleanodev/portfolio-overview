# Diagram sources

[Español](README.es.md)

The architecture diagram is generated with [Archify](https://github.com/tt-a1i/archify). Each language has one editable JSON source and two rendered SVG files, one for the light theme and one for the dark theme.

| Language | Source                                                                                   | Rendered                                                                                                                              |
| -------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| English  | [`portfolio-architecture.en.architecture.json`](portfolio-architecture.en.architecture.json) | [light](rendered/portfolio-architecture.en-light.svg) · [dark](rendered/portfolio-architecture.en-dark.svg) |
| Spanish  | [`portfolio-architecture.es.architecture.json`](portfolio-architecture.es.architecture.json) | [light](rendered/portfolio-architecture.es-light.svg) · [dark](rendered/portfolio-architecture.es-dark.svg) |

When a component or relationship changes, update both sources and regenerate both languages from this folder:

```bash
archify validate architecture portfolio-architecture.en.architecture.json --quality showcase
archify export-svg architecture portfolio-architecture.en.architecture.json rendered/portfolio-architecture.en --theme both --quality showcase
```

Repeat with the `es` source. Check the relationships against the [technical sources](../docs/architecture.md) before regenerating. The rendered SVG files include Archify's license notices. The interactive viewers are published at [matiasgaleano.dev/architecture/portfolio/en](https://matiasgaleano.dev/architecture/portfolio/en) and [matiasgaleano.dev/architecture/portfolio/es](https://matiasgaleano.dev/architecture/portfolio/es).
