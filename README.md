# Portfolio Overview

[Español](README.es.md)

System documentation for [matiasgaleano.dev](https://matiasgaleano.dev): my personal site, my technical blog and the serverless backend behind its chat, contact form and blog subscriptions.

[Site](https://matiasgaleano.dev) · [Blog](https://matiasgaleano.dev/blog) · [RSS](https://matiasgaleano.dev/rss.xml) · [Architecture](docs/architecture.md)

<a href="https://matiasgaleano.dev/architecture/portfolio/en">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/rendered/portfolio-architecture.en-dark.svg">
  <img alt="matiasgaleano.dev system architecture" src="diagrams/rendered/portfolio-architecture.en-light.svg">
</picture>
</a>

## What it does

- Presents my professional profile, experience and projects, each project with its own page.
- Publishes a technical blog in Spanish, written in Markdown and prerendered. Scheduled posts go live on their date, with RSS and sitemaps.
- Answers questions about my work through a chat. Frequent questions get a direct answer. Other replies are generated with OpenAI from the published projects and posts, within quotas and a daily budget.
- Receives messages through a contact form.
- Emails blog subscribers when a new post is published, with one-click unsubscribe, and generates an Open Graph image for each post.
- Follows the system's light or dark theme.

## Repositories

| Repository                                                                     | Responsibility                                                                                                          |
| ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| [`portfolio`](https://github.com/matigaleanodev/portfolio)                     | Angular frontend, Markdown content, static build, Firebase Hosting and the publication workflow.                        |
| [`portfolio-api-cloud`](https://github.com/matigaleanodev/portfolio-api-cloud) | Public API (contact, chat and subscriptions) and editorial functions on AWS Lambda, with infrastructure defined in CDK. |

Two earlier implementations are kept outside the active path, for reference and recovery:

| Repository                                                             | Contents                                           |
| ---------------------------------------------------------------------- | -------------------------------------------------- |
| [`portfolio-api`](https://github.com/matigaleanodev/portfolio-api)     | NestJS implementation of the same HTTP contract.   |
| [`portfolio-cloud`](https://github.com/matigaleanodev/portfolio-cloud) | AWS SAM implementation of the editorial functions. |

## How the pieces connect

1. The browser loads the prerendered site from Firebase Hosting.
2. Contact, chat and subscriptions go to `https://api.matiasgaleano.dev/api`. Cloudflare sits in front of API Gateway, which routes to two functions: `api` (health, contact and subscriptions) and `chat`.
3. On every merge into `main`, and once a day for scheduled posts, GitHub Actions in `portfolio` builds and deploys the site. It then invokes `process-release`, which generates Open Graph images and notifies subscribers, and `publish-chat-knowledge`, which updates the content the chat answers from.

Components, flows and infrastructure are described in [Architecture](docs/architecture.md). Each implementation repository documents its own contracts, development and operations.

## Stack

| Area           | Technologies                                                           |
| -------------- | ---------------------------------------------------------------------- |
| Frontend       | Angular 21, TypeScript, Tailwind CSS 4, prerendering, Firebase Hosting |
| Backend        | Node.js 24, TypeScript, AWS Lambda with Middy, API Gateway HTTP API    |
| Data           | DynamoDB, Cloudflare R2, SSM Parameter Store                           |
| Services       | Cloudflare, Resend, OpenAI                                             |
| Infrastructure | AWS CDK, GitHub Actions with OIDC                                      |
