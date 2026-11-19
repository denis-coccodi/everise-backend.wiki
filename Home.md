> This wiki is a copy of the repository's [`docs/`](https://github.com/denis-coccodi/everise-backend/tree/main/docs) folder, written again on every merge to `main`. Edit `docs/`, not the wiki. The same pages, in the site's look: [everise.dev/docs/backend/](https://everise.dev/docs/backend/).


# Everise backend

The TypeScript backend of [everise.dev](https://everise.dev), the Everise FC community site. It runs on Cloudflare Workers and keeps its data in SQLite inside a Durable Object. The [frontend](https://everise.dev/docs/frontend/) is an Angular app on Cloudflare Workers that forwards `/api` here.

These pages are the backend's technical reference, served at everise.dev/docs/backend/. They live in the repository's `docs/` folder and change in the same pull requests as the code. For what the site offers and how to use it, see the [site guide](https://everise.dev/guide/).

| Page | What it covers |
|---|---|
| [Architecture](Architecture) | Stack, modules, Durable Objects, request flow, cron |
| [API](API) | How endpoints are defined, auth levels, errors, every endpoint |
| [Data model](Data-model) | The document store, collections, consistency, where else data lives |
| [Authentication](Authentication) | Tokens, passwords, email confirmation, Turnstile, Google and Discord |
| [Configuration and local development](Configuration-and-local-development) | Every setting, running locally, testing |
| [Operations](Operations) | Environments, CI/CD, deploying, staging access, one-time setup |
| [Features](Features) | How each feature works inside |

The repository's README has only the stack and how to start; everything else is here. The live API description is at [apis.everise.dev/api/docs](https://apis.everise.dev/api/docs).
