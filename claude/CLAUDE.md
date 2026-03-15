# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Instructions

Be concise. Do not use conversational filler or creative status messages when working, just use "thinking" for planning or "running" for commands. Only output code or essential system updates.

## Primary Project

The main codebase is at `/Users/adamonishi/Sites/yoto-web-jamstack` — a Next.js web store and user account app for [yotoplay.com](http://uk.yotoplay.com), deployed via Netlify.

## Commands

All commands run from `/Users/adamonishi/Sites/yoto-web-jamstack`.

### Development

```bash
npm run region uk        # Switch to UK region (required before dev/build)
npm run dev              # Start dev server via netlify (localhost:8888)
npm run next:dev         # Start Next.js dev server directly (localhost:3000)
npm run storybook        # Start Storybook (localhost:6006)
```

### Testing

```bash
npm test                          # Full test suite: lint + format + typecheck + jest
npm run test:ci                   # Jest only (CI mode, no lint/format)
npm run test:watch                # Jest in watch mode
npx jest src/path/to/file.test.ts # Run a single test file
npx jest -t "test name"           # Run tests matching a pattern
npm run test:local:coverage       # Coverage for changed files since main
```

### Linting & Formatting

```bash
npm run lint             # ESLint + CSS lint
npm run format           # Check Prettier formatting
npm run format:write     # Auto-fix formatting
npm run lint:fix         # Fix lint + format issues
npm run typecheck        # TypeScript type check only
```

### GraphQL Types

```bash
npm run generate-types          # Generate TS types from DatoCMS schema (requires NEXT_DATOCMS_API_TOKEN)
npm run generate-types:watch    # Watch mode for active schema development
```
Types are generated into `src/generated/datocms-types.ts` and are **gitignored** — they auto-generate on `npm install`.

### Build & Deploy

```bash
npm run build                    # Next.js build
npm run build:uk                 # Region-specific build
npm run netlify:deploy           # Deploy to Netlify
npm run region <region>          # Switch region: uk | us | eu | au | ca | dev | dev-us
```

## Architecture

### Multi-Region Setup
The app serves multiple storefronts (UK, US, EU, AU, CA). Region config is switched via `./scripts/switch-region.sh` which sets env vars. Each region maps to a Shopify store and DatoCMS locale. Region-specific env files live at `src/yoto-<region>/`.

### Data Sources
- **DatoCMS** (`src/lib/datocms.ts`) — CMS content (pages, products metadata, CMS-driven components)
- **Shopify Storefront API** (`src/lib/shopifyStorefrontAPI.ts`) — Commerce (cart, products, checkout)
- **Shopify Admin API** (`src/lib/shopifyAdminRequest.ts`) — Admin operations
- **Yoto Product API** (`src/lib/api/`) — Internal Yoto API

### Key Source Structure (`src/`)
- `pages/` — Next.js pages including `[[...slug]].tsx` (CMS-driven catch-all), `my-account/`, `cart/`, `products/`, `collections/`
- `features/` — Self-contained feature modules (e.g. `ProductDetailsPage`, `Accounts`, `Cart`, `Auth0`)
- `components/` — Shared UI components (atoms, molecules)
- `lib/` — API clients, data mappings, config
- `contexts/` — React contexts: `userContext`, `notificationContext`, `wishlistContext`, `abtastySDKContext`
- `context/` — `CartProductNotificationProvider`
- `config/` — Regional config (accepted payments, player compatibility)
- `generated/` — Auto-generated GraphQL types (gitignored)

### Auth
Auth0 is used for authentication. Local dev requires `.env.local.auth` with `NEXT_PUBLIC_AUTH_USERNAME`, `NEXT_PUBLIC_AUTH_PASSWORD`, and `NEXT_PUBLIC_AUTH_CLIENT_ID`. Copy from `.env.local.auth.example`.

### Testing Setup
- **Unit/Integration**: Jest + `@testing-library/react` + `@swc/jest`. Tests live alongside source files as `*.test.ts(x)`. Live tests (`*.live.test.*`) and contract tests (`*.contract.test.*`) are excluded from the default run.
- **E2E**: Cypress (`cypress/`) run via `npm run cy:open` or `npm run cy:run`.

### Logger
Controlled via `"config": { "loggerMode": "..." }` in `package.json`. Values: `silent`, `default`, `verbose`, `debug`, `legacy`.
