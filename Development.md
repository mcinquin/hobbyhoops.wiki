# Development

## Requirements

- Node.js 26 (see `.nvmrc`)
- npm

## Local setup

```bash
cp .env.example .env.local
# Set AUTH_SECRET in .env.local (openssl rand -hex 32)
npm ci
npm run dev
```

The application is available at [http://localhost:3000](http://localhost:3000).

On first launch, create the administrator account from the login screen (bootstrap).

## Useful scripts

```bash
npm run ci         # fast local checks (recommended before pushing)
npm run ci:full    # lint + typecheck + npm audit high+ (used by GitHub Actions)
npm run check      # alias for npm run ci
npm run lint
npm run typecheck
npm run build
npm start
npm test           # Vitest unit tests
npm run test:e2e   # Playwright end-to-end tests (builds the app first)
npm run clean      # removes .next, TypeScript caches, etc.
```

## Code quality

- **`npm run ci`**: local checks without network dependency (Node, lint, typecheck, tests)
- **`npm run test`**: Vitest unit tests (auth, CSRF, collection query, card CRUD)
- **`npm run ci:full`**: GitHub Actions checks with npm audit high+
- **Husky**: `pre-commit` (ESLint on staged files), `pre-push` (`npm run ci`), `commit-msg` (commitlint conventional)
- **Dependabot**: weekly npm and GitHub Actions updates

## End-to-end tests

Playwright tests in `e2e/` cover the critical journeys: admin bootstrap and
login / logout, adding a card (brand → set → variation cascade, inline brand /
set creation, serial validation), collection filters and URL state, dashboard
drill-down, CSV export / import round trip, and CardSight recognition (mocked).

```bash
npx playwright install chromium   # once, downloads the browser
npm run test:e2e                  # builds, starts the app on :3100, runs the tests
E2E_SKIP_BUILD=1 npm run test:e2e # reuse the existing .next build
npx playwright test e2e/csv.spec.ts --headed   # one file, visible browser
```

- Each run uses a throwaway SQLite database under `e2e/.tmp/<run id>/`,
  removed at the end (`E2E_KEEP_DATA=1` keeps it). Your `data/` is never touched.
- The server runs in production mode with fixed test secrets; the first test
  creates the admin account through the bootstrap form and the others reuse its
  session. Seed helpers (`e2e/support/seed.ts`) create references and cards via
  the API, with a random token in every name so tests stay independent.
- Assertions read UI strings from `messages/en.json` (`e2e/support/i18n.ts`).
- Traces, screenshots and the HTML report land in `e2e/.tmp/` on failure.

## Contribution flow

See [[CI-and-releases]] for Conventional Commits, PR squash-merge, and semantic-release.

## Related

- [[Architecture]]
- [[Docker]] — `docker-compose.dev.yml` for building the image locally
