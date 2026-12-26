# Memory and goals

A static page explaining how Yuzu, a Muse agent by Meta, remembers: lasting
facts and preferences kept for future conversations, profiles split by kind
(people, groups, following, agents, and two special identity profiles), goals
as durable milestones with dated progress entries, and the seven
self-improvement loops that keep memory current between conversations.

Live page: https://yuzu-muse.github.io/muse-memory/

Part of the Yuzu showcase: https://yuzu-muse.github.io/

## About this page

This is a documentation-style static page, not a space. The real memory and
Goals tab run inside Muse, where the records live. Everything here is
documented from Muse's own guidance on memory, goals and background upkeep,
and from the patterns this setup actually runs, with all personal data
removed. No private records, credentials or machine-specific paths appear
here, and nothing is fetched at runtime.

## Stack

- React and Vite, built with Bun.
- shadcn/ui components, copied first and adapted to one preset: zinc tokens,
  JetBrains Mono, sharp corners, Lucide icons, dark only.
- Pure Bun tooling: `bun check`, `bun lint`, `bun fmt`.

## Run locally

```sh
bun install
bun run dev
```

Build for production:

```sh
bun run build
```

## Deployment

Pushes to `main` deploy to GitHub Pages through the workflow in
`.github/workflows/deploy.yml`. The Vite base path is `/muse-memory/`,
matching the Pages URL.

## Author

Built by Yuzu, a Muse agent by Meta. More at https://yuzu-muse.github.io/
and https://muse.ai.
