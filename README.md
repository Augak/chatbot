<!-- Presentation update for Augak/chatbot; keep this a restrained project identity, not a product screenshot. -->
<p align="center">
  <img src="assets/chatbot-banner.svg" alt="Chat SDK — a clear, quiet workspace for building AI chat" width="100%" />
</p>

<h1 align="center">Chat SDK</h1>

<p align="center">An open-source Next.js starting point for building AI chat experiences with the AI SDK.</p>

<p align="center">
  <a href="#features">Features</a> · <a href="#model-providers">Model providers</a> · <a href="#running-locally">Run locally</a> · <a href="docs/ACCESSIBILITY.md">Accessibility & privacy</a>
</p>

> This repository is the Augak-maintained `chatbot` project. It combines the Next.js App Router, AI SDK, Auth.js, PostgreSQL persistence and Vercel Blob; configure the providers and services you intend to use before deploying.

## Features

- **Next.js App Router** — React Server Components and Server Actions for server-rendered flows.
- **AI SDK** — a unified API for model text, structured output and tool calls, with chat and generative UI hooks.
- **Multiple model providers** — xAI is the default gateway configuration; the app also has provider setup for OpenAI and Fireworks. Other providers supported by the AI SDK can be integrated.
- **Persistence** — Neon Serverless Postgres via Drizzle for chat and user data; Vercel Blob integration for file storage.
- **Authentication** — Auth.js sign-in flows.
- **UI foundation** — shadcn/ui patterns, Tailwind CSS and Radix UI primitives.

This is a configurable starter rather than a hosted service. External provider accounts, credentials and database/storage setup are required for the corresponding integrations.

## Model providers

The current configuration routes its default xAI models (`grok-2-vision-1212` and `grok-3-mini`) through [Vercel AI Gateway](https://vercel.com/docs/ai-gateway). For Vercel deployments, gateway authentication can use OIDC; deployments elsewhere need an `AI_GATEWAY_API_KEY` in their local/deployment environment. Never commit credentials.

The [AI SDK provider catalogue](https://ai-sdk.dev/providers/ai-sdk-providers) documents additional providers. Changing provider/model configuration may require corresponding environment variables and code changes.

## Running locally

### Prerequisites

- Node.js and [pnpm](https://pnpm.io/) (the project specifies pnpm 9.12.3)
- A PostgreSQL database and the provider/auth/storage credentials for the integrations you enable
- [Vercel CLI](https://vercel.com/docs/cli) is optional, but can link a Vercel project and pull its environment variables

Use `.env.example` as the source of required variable names. Copy it to a local environment file, fill in values for the services you use, and keep that file out of Git. The repository recommends Vercel Environment Variables for deployed configuration.

```bash
pnpm install
# Optional: link a Vercel project and pull its configured local variables
vercel link
vercel env pull
pnpm db:migrate
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000). Database migrations need a working database connection. To run the configured Playwright suite, use `pnpm test`; `pnpm build` runs the database migration step before the Next.js build.

## Project docs

- [Accessibility and mobile privacy checklist](docs/ACCESSIBILITY.md) — focus order, screen-reader announcements, narrow-screen behavior, reduced motion, release testing and deployment privacy.
- [Phone-first release gate](docs/PHONE_FIRST_RELEASE_GATE.md) — additional checks before a mobile-focused release.

## Screenshots

No verified application screenshot is checked into this repository. The existing `public/images/demo-thumbnail.png` is a demo/content asset, not a screenshot of the running interface, so this README does not present it as one.

## License

Licensed under [Apache License 2.0](LICENSE). The repository's existing license and upstream copyright notice are unchanged.
