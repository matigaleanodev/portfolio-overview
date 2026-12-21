# Portfolio · Visión general

[English](README.md)

Documentación del sistema de [matiasgaleano.dev](https://matiasgaleano.dev): mi sitio personal, mi blog técnico y el backend serverless que atiende el chat, el formulario de contacto y las suscripciones al blog.

[Sitio](https://matiasgaleano.dev) · [Blog](https://matiasgaleano.dev/blog) · [RSS](https://matiasgaleano.dev/rss.xml) · [Arquitectura](docs/architecture.es.md)

<a href="https://matiasgaleano.dev/architecture/portfolio/es">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/rendered/portfolio-architecture.es-dark.svg">
  <img alt="Arquitectura del sistema de matiasgaleano.dev" src="diagrams/rendered/portfolio-architecture.es-light.svg">
</picture>
</a>

## Qué hace

- Presenta mi perfil profesional, mi experiencia y mis proyectos, cada uno con su propia página.
- Publica un blog técnico en español, escrito en Markdown y prerenderizado. Los posts programados salen en su fecha, con RSS y sitemaps.
- Responde preguntas sobre mi trabajo mediante un chat. Las preguntas frecuentes tienen respuesta directa. El resto se genera con OpenAI a partir de los proyectos y posts publicados, dentro de cuotas y un presupuesto diario.
- Recibe mensajes por un formulario de contacto.
- Avisa por correo a los suscriptores del blog cuando se publica un post, con baja en un clic, y genera una imagen Open Graph para cada post.
- Sigue el tema claro u oscuro del sistema.

## Repositorios

| Repositorio                                                                    | Responsabilidad                                                                                                            |
| ------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| [`portfolio`](https://github.com/matigaleanodev/portfolio)                     | Frontend Angular, contenido Markdown, build estático, Firebase Hosting y workflow de publicación.                          |
| [`portfolio-api-cloud`](https://github.com/matigaleanodev/portfolio-api-cloud) | API pública (contacto, chat y suscripciones) y funciones editoriales en AWS Lambda, con la infraestructura definida en CDK. |

Dos implementaciones anteriores se conservan fuera del recorrido activo, como referencia y recuperación:

| Repositorio                                                            | Contenido                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------- |
| [`portfolio-api`](https://github.com/matigaleanodev/portfolio-api)     | Implementación NestJS del mismo contrato HTTP.       |
| [`portfolio-cloud`](https://github.com/matigaleanodev/portfolio-cloud) | Implementación AWS SAM de las funciones editoriales. |

## Cómo se conectan las piezas

1. El navegador carga el sitio prerenderizado desde Firebase Hosting.
2. Contacto, chat y suscripciones van a `https://api.matiasgaleano.dev/api`. Cloudflare está delante de API Gateway, que reparte entre dos funciones: `api` (salud, contacto y suscripciones) y `chat`.
3. En cada integración a `main`, y una vez por día para los posts programados, GitHub Actions en `portfolio` construye y despliega el sitio. Después invoca `process-release`, que genera las imágenes Open Graph y avisa a los suscriptores, y `publish-chat-knowledge`, que actualiza el contenido con el que responde el chat.

Los componentes, los flujos y la infraestructura están en [Arquitectura](docs/architecture.es.md). Cada repositorio de implementación documenta sus propios contratos, desarrollo y operación.

## Stack

| Área            | Tecnologías                                                         |
| --------------- | ------------------------------------------------------------------- |
| Frontend        | Angular 21, TypeScript, Tailwind CSS 4, prerender, Firebase Hosting |
| Backend         | Node.js 24, TypeScript, AWS Lambda con Middy, API Gateway HTTP API  |
| Datos           | DynamoDB, Cloudflare R2, SSM Parameter Store                        |
| Servicios       | Cloudflare, Resend, OpenAI                                          |
| Infraestructura | AWS CDK, GitHub Actions con OIDC                                    |
