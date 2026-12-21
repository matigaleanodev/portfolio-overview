# Architecture

[Español](architecture.es.md) · [Back to the README](../README.md)

matiasgaleano.dev is a static-first site. Pages, posts and project content are generated at build time and served as static files. A serverless API on AWS handles what needs a server: contact, chat and subscriptions. Editorial functions run after each publication.

<a href="https://matiasgaleano.dev/architecture/portfolio/en">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../diagrams/rendered/portfolio-architecture.en-dark.svg">
  <img alt="matiasgaleano.dev system architecture" src="../diagrams/rendered/portfolio-architecture.en-light.svg">
</picture>
</a>

## Components

| Component                            | Repository            | Responsibility                                                                                                   |
| ------------------------------------ | --------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Angular site                         | `portfolio`           | Home, project pages, blog, unsubscribe page and the chat, contact and subscription UI. Prerendered at build time. |
| Firebase Hosting                     | `portfolio`           | Serves the static build, including RSS and sitemaps.                                                             |
| Publication workflow                 | `portfolio`           | GitHub Actions: validates, builds, deploys and hands editorial artifacts to the backend.                         |
| Cloudflare                           | —                     | Proxy in front of `api.matiasgaleano.dev`.                                                                       |
| API Gateway HTTP API                 | `portfolio-api-cloud` | Routes chat requests to `chat` and every other request to `api`.                                                 |
| `api`                                | `portfolio-api-cloud` | Health, contact and subscriptions.                                                                               |
| `chat`                               | `portfolio-api-cloud` | Suggested questions and chat replies.                                                                            |
| `process-release`                    | `portfolio-api-cloud` | Reads the release manifest, detects newly published posts and invokes `generate-og` and `notify-post`.           |
| `generate-og`                        | `portfolio-api-cloud` | Renders the Open Graph image of a post and stores it in R2.                                                      |
| `notify-post`                        | `portfolio-api-cloud` | Emails a new post to each subscriber through Resend.                                                             |
| `publish-chat-knowledge`             | `portfolio-api-cloud` | Publishes the content the chat answers from to R2.                                                               |
| DynamoDB                             | `portfolio-api-cloud` | Request quotas, AI admission and budget, and the notification send ledger.                                       |
| Cloudflare R2                        | `portfolio-api-cloud` | A media bucket (Open Graph images, chat knowledge, editorial state) and a private subscribers bucket.            |
| SSM Parameter Store                  | `portfolio-api-cloud` | Sensitive runtime configuration, one parameter per responsibility.                                               |
| Resend                               | —                     | Contact emails and post notifications.                                                                           |
| OpenAI                               | —                     | Generated chat replies.                                                                                          |

## Visitor requests

1. The browser loads the prerendered pages from Firebase Hosting. Navigation then continues in the Angular application.
2. Contact, chat and subscription requests go to `https://api.matiasgaleano.dev/api`. Cloudflare forwards them to API Gateway, and the function only trusts traffic that arrives through Cloudflare.
3. `api` validates each request, applies its quota in DynamoDB and then sends the contact email through Resend or writes the subscription to the private R2 bucket.
4. `chat` answers frequent questions without AI. For other questions it uses the published knowledge stored in R2 and asks OpenAI for a reply, as long as the session, origin and daily budget allow it. The application does not store conversations.

The HTTP contract, quotas and errors are documented in [`portfolio-api-cloud`](https://github.com/matigaleanodev/portfolio-api-cloud/blob/main/Docs/api.md).

## Publication

1. Posts and project content are Markdown files in `portfolio/content`. The build generates the JSON content, RSS, sitemaps, the release manifest and the chat knowledge, then prerenders the routes.
2. The workflow runs on every merge into `main` and once a day. The daily run publishes posts whose scheduled date has arrived and skips drafts and future posts.
3. After deploying to Firebase Hosting, the workflow invokes `process-release` with the manifest. For each new post, `process-release` invokes `generate-og` and `notify-post`. It keeps its editorial state in R2, and `notify-post` records each send in DynamoDB, so a new run does not repeat an accepted email.
4. The workflow then invokes `publish-chat-knowledge`, which stores a versioned and validated copy of the chat knowledge in R2. `chat` reads it with caching and keeps a packaged fallback.

Open Graph images are served from `media.matiasgaleano.dev`. The workflow and content pipeline are documented in [`portfolio`](https://github.com/matigaleanodev/portfolio/blob/main/Docs/deploy-workflow.md).

## Infrastructure

- AWS resources live in a single region and are defined with AWS CDK in `portfolio-api-cloud`. All functions run on Node.js 24 outside a VPC.
- Each function has its own role and reads only the SSM parameters it needs. Sensitive values come from GitHub Actions secrets and are synchronized to Parameter Store by a workflow.
- Deployments run only from GitHub Actions, through OIDC roles and reviewed CloudFormation change sets.
- Logs omit request bodies, prompts, emails, IP addresses and secrets. CloudWatch alarms cover HTTP errors, throttling and function failures.

Configuration, delivery and recovery are documented in [`portfolio-api-cloud`](https://github.com/matigaleanodev/portfolio-api-cloud/blob/main/Docs/operations.md).

## Retained implementations

`portfolio-api` (NestJS) implements the same HTTP contract, and `portfolio-cloud` (AWS SAM) implements the same editorial functions. Neither receives traffic: the public hostname points to `portfolio-api-cloud`, and the workflow invokes its editorial functions. Both repositories are kept for reference and recovery.

## Diagram

The diagram is generated with [Archify](https://github.com/tt-a1i/archify) from one JSON source per language, with light and dark versions. Sources and regeneration are described in [Diagram sources](../diagrams/README.md).
