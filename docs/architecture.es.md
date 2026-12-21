# Arquitectura

[English](architecture.md) · [Volver al README](../README.es.md)

matiasgaleano.dev es un sitio static-first. Las páginas, los posts y las fichas de proyectos se generan en el build y se sirven como archivos estáticos. Una API serverless en AWS atiende lo que necesita servidor: contacto, chat y suscripciones. Las funciones editoriales corren después de cada publicación.

<a href="https://matiasgaleano.dev/architecture/portfolio/es">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../diagrams/rendered/portfolio-architecture.es-dark.svg">
  <img alt="Arquitectura del sistema de matiasgaleano.dev" src="../diagrams/rendered/portfolio-architecture.es-light.svg">
</picture>
</a>

## Componentes

| Componente                           | Repositorio           | Responsabilidad                                                                                                                   |
| ------------------------------------ | --------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Sitio Angular                        | `portfolio`           | Inicio, páginas de proyectos, blog, página de baja y la interfaz de chat, contacto y suscripción. Se prerenderiza en el build.     |
| Firebase Hosting                     | `portfolio`           | Sirve el build estático, incluidos RSS y sitemaps.                                                                                |
| Workflow de publicación              | `portfolio`           | GitHub Actions: valida, construye, despliega y entrega los artefactos editoriales al backend.                                     |
| Cloudflare                           | —                     | Proxy delante de `api.matiasgaleano.dev`.                                                                                         |
| API Gateway HTTP API                 | `portfolio-api-cloud` | Envía las solicitudes del chat a `chat` y el resto a `api`.                                                                       |
| `api`                                | `portfolio-api-cloud` | Salud, contacto y suscripciones.                                                                                                  |
| `chat`                               | `portfolio-api-cloud` | Preguntas sugeridas y respuestas del chat.                                                                                        |
| `process-release`                    | `portfolio-api-cloud` | Lee el manifiesto de la release, detecta los posts recién publicados e invoca `generate-og` y `notify-post`.                      |
| `generate-og`                        | `portfolio-api-cloud` | Genera la imagen Open Graph de un post y la guarda en R2.                                                                         |
| `notify-post`                        | `portfolio-api-cloud` | Envía el post nuevo a cada suscriptor mediante Resend.                                                                            |
| `publish-chat-knowledge`             | `portfolio-api-cloud` | Publica en R2 el contenido con el que responde el chat.                                                                           |
| DynamoDB                             | `portfolio-api-cloud` | Cuotas de solicitudes, admisión y presupuesto de IA, y registro de envíos de avisos.                                              |
| Cloudflare R2                        | `portfolio-api-cloud` | Un bucket de media (imágenes Open Graph, conocimiento del chat, estado editorial) y un bucket privado de suscriptores.             |
| SSM Parameter Store                  | `portfolio-api-cloud` | Configuración sensible del runtime, un parámetro por responsabilidad.                                                             |
| Resend                               | —                     | Correos de contacto y avisos de posts.                                                                                            |
| OpenAI                               | —                     | Respuestas generadas del chat.                                                                                                    |

## Solicitudes de visitantes

1. El navegador carga las páginas prerenderizadas desde Firebase Hosting. La navegación sigue después en la aplicación Angular.
2. Las solicitudes de contacto, chat y suscripción van a `https://api.matiasgaleano.dev/api`. Cloudflare las reenvía a API Gateway, y la función solo confía en el tráfico que llega a través de Cloudflare.
3. `api` valida cada solicitud, aplica su cuota en DynamoDB y después envía el correo de contacto mediante Resend o guarda la suscripción en el bucket privado de R2.
4. `chat` responde las preguntas frecuentes sin IA. Para las demás usa el conocimiento publicado en R2 y pide la respuesta a OpenAI, siempre que la sesión, el origen y el presupuesto diario lo permitan. La aplicación no guarda las conversaciones.

El contrato HTTP, las cuotas y los errores están documentados en [`portfolio-api-cloud`](https://github.com/matigaleanodev/portfolio-api-cloud/blob/main/Docs/api.es.md).

## Publicación

1. Los posts y las fichas de proyectos son archivos Markdown en `portfolio/content`. El build genera el contenido en JSON, el RSS, los sitemaps, el manifiesto de la release y el conocimiento del chat, y después prerenderiza las rutas.
2. El workflow corre en cada integración a `main` y una vez por día. La ejecución diaria publica los posts cuya fecha programada ya llegó y deja afuera los borradores y los posts futuros.
3. Después de desplegar en Firebase Hosting, el workflow invoca `process-release` con el manifiesto. Para cada post nuevo, `process-release` invoca `generate-og` y `notify-post`. Guarda su estado editorial en R2, y `notify-post` registra cada envío en DynamoDB, así que una nueva ejecución no repite un correo aceptado.
4. Después, el workflow invoca `publish-chat-knowledge`, que guarda en R2 una copia versionada y validada del conocimiento del chat. `chat` la lee con caché y conserva un respaldo empaquetado.

Las imágenes Open Graph se sirven desde `media.matiasgaleano.dev`. El workflow y el pipeline de contenido están documentados en [`portfolio`](https://github.com/matigaleanodev/portfolio/blob/main/Docs/deploy-workflow.es.md).

## Infraestructura

- Los recursos de AWS están en una sola región y se definen con AWS CDK en `portfolio-api-cloud`. Todas las funciones corren en Node.js 24, fuera de una VPC.
- Cada función tiene su propio rol y lee solo los parámetros de SSM que necesita. Los valores sensibles salen de secrets de GitHub Actions y un workflow los sincroniza con Parameter Store.
- Los despliegues se hacen solo desde GitHub Actions, con roles OIDC y change sets de CloudFormation revisados.
- Los logs omiten cuerpos, prompts, correos, direcciones IP y secretos. Las alarmas de CloudWatch cubren errores HTTP, throttling y fallas de las funciones.

La configuración, la entrega y la recuperación están documentadas en [`portfolio-api-cloud`](https://github.com/matigaleanodev/portfolio-api-cloud/blob/main/Docs/operations.es.md).

## Implementaciones conservadas

`portfolio-api` (NestJS) implementa el mismo contrato HTTP y `portfolio-cloud` (AWS SAM) implementa las mismas funciones editoriales. Ninguna recibe tráfico: el hostname público apunta a `portfolio-api-cloud` y el workflow invoca sus funciones editoriales. Los dos repositorios se conservan como referencia y recuperación.

## Diagrama

El diagrama se genera con [Archify](https://github.com/tt-a1i/archify) a partir de una fuente JSON por idioma, en versión clara y oscura. Las fuentes y la regeneración están en [Fuentes del diagrama](../diagrams/README.es.md).
