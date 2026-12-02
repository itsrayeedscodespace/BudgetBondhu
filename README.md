# Financial literacy website

*Automatically synced with your [v0.dev](https://v0.dev) deployments*

[![Deployed on Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black?style=for-the-badge&logo=vercel)](https://vercel.com/itsrayeedscodespaces-projects/v0-financial-literacy-website)
[![Built with v0](https://img.shields.io/badge/Built%20with-v0.dev-black?style=for-the-badge)](https://v0.dev/chat/projects/zL8UukwIqbf)

## Overview

This repository will stay in sync with your deployed chats on [v0.dev](https://v0.dev).
Any changes you make to your deployed app will be automatically pushed to this repository from [v0.dev](https://v0.dev).

## Deployment

Your project is live at:

**[https://vercel.com/itsrayeedscodespaces-projects/v0-financial-literacy-website](https://vercel.com/itsrayeedscodespaces-projects/v0-financial-literacy-website)**

## Build your app

Continue building your app on:

**[https://v0.dev/chat/projects/zL8UukwIqbf](https://v0.dev/chat/projects/zL8UukwIqbf)**

## How It Works

1. Create and modify your project using [v0.dev](https://v0.dev)
2. Deploy your chats from the v0 interface
3. Changes are automatically pushed to this repository
4. Vercel deploys the latest version from this repository

## Local verification

Use Node 24.22.3 (`.nvmrc`) and npm. `package-lock.json` is the canonical lockfile; the obsolete pnpm lock was removed. `.npmrc` preserves installation of the generated UI library's existing React peer ranges.

```sh
npm ci --ignore-scripts
npm audit --audit-level=moderate
NEXT_TELEMETRY_DISABLED=1 npm run build
```

CI performs these checks without deployment credentials. The existing Next configuration still skips TypeScript and ESLint checks during builds; a successful build is not a type/lint validation. Dependency monitoring covers npm and Actions.
