# Orchestrating AI-Native Testing with Playwright

Workshop Repository on 08/Jul/2026. Introducing the orchestration pattern, a practical architecture that allows AI to work within structured boundaries using reusable skills, strong system design, and maintainable testing standards.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE) [![Node.js: >=20](https://img.shields.io/badge/Node.js-%3E%3D20-green.svg)](https://nodejs.org/) [![Playwright: ^1.61](https://img.shields.io/badge/Playwright-%5E1.61-orange.svg)](https://playwright.dev/) [![Zod: ^4](https://img.shields.io/badge/Zod-%5E4-blue.svg)](https://zod.dev/)

A Playwright + TypeScript test automation project targeting the [**Toolshop / Practice Software Testing**](https://practicesoftwaretesting.com) demo application. It ships with working UI, API, and E2E suites (`brands`, `products`, `checkout`, `login`) built on a Page Object Model, DI fixtures, and Zod-validated API contracts.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [Running Tests](#running-tests)
- [Test Tags](#test-tags)
- [Project Layout](#project-layout)
- [Code Quality](#code-quality)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Prerequisites

- **Node.js** v20.x or later
- **npm** v10.x or later

## Installation

1. **Clone the repository:**

    ```bash
    git clone <your-repository-url>
    cd Orchestrating-AI-Native-Testing-with-Playwright
    ```

2. **Install dependencies:**

    ```bash
    npm install
    ```

3. **Install Playwright browsers:**

    ```bash
    npx playwright install --with-deps
    ```

4. **Create the environment file** (see [Environment Variables](#environment-variables) below). You can create the environment file **manually** in the env folder or use the following command:

    ```bash
    cp env/.env.example env/.env.dev      # macOS / Linux
    # Windows (PowerShell): Copy-Item env\.env.example env\.env.dev
    ```

    Then edit `env/.env.dev` with your URLs and credentials.

5. **Run the tests:**

    ```bash
    npm test
    ```

Verify the CLI tools are available with `npx playwright --version` and `npx playwright-cli --version`.

## Environment Variables

Copy `env/.env.example` to `env/.env.dev` and fill it in:

```bash
# Application URLs
APP_URL = "https://practicesoftwaretesting.com"
API_URL = "https://api.practicesoftwaretesting.com"

# Standard user credentials
USER_EMAIL = "customer3@practicesoftwaretesting.com"
USER_PASSWORD = "pass123"
USER_NAME = "Bob Smith"
USER_ROLE = "user"

# Admin credentials
ADMIN_EMAIL = "admin@practicesoftwaretesting.com"
ADMIN_PASSWORD = "welcome01"
ADMIN_NAME = "John Doe"
ADMIN_ROLE = "admin"
```

`APP_URL` / `API_URL` are consumed via `config/app.ts`; the credential blocks are exposed as typed `user` and `admin` objects.

### Switching Environments

Create `env/.env.<environment>` files (`.env.dev`, `.env.staging`, `.env.prod`) and select one with the `ENVIRONMENT` variable:

```bash
npm test                      # default (dev)
ENVIRONMENT=staging npm test  # staging
ENVIRONMENT=prod npm test     # production
```

## Running Tests

```bash
# All tests (excludes @destructive)
npm test

# By browser
npm run test:chromium
npm run test:firefox
npm run test:webkit

# Interactive / debug
npm run test:headed     # see the browser
npm run test:debug      # Playwright Inspector
npm run test:ui         # UI mode

# By tag
npm run test:smoke
npm run test:sanity
npm run test:regression
npm run test:api
npm run test:e2e
npm run test:destructive   # single worker, isolated

# CI (single worker)
npm run test:ci

# View the HTML report
npm run report
```

## Test Tags

Each test carries **exactly one** tag, applied on the individual test (`{ tag: '@smoke' }`), never on `test.describe()`.

| Tag            | Purpose                                                                      | Command                    |
| -------------- | ---------------------------------------------------------------------------- | -------------------------- |
| `@smoke`       | Critical path -- run first and frequently                                    | `npm run test:smoke`       |
| `@sanity`      | Key functionality verification                                               | `npm run test:sanity`      |
| `@regression`  | Full regression of a single behaviour                                        | `npm run test:regression`  |
| `@e2e`         | End-to-end multi-feature user journey                                        | `npm run test:e2e`         |
| `@api`         | API contract and schema validation                                           | `npm run test:api`         |
| `@destructive` | Mutates **shared/global** state (always wins, never combined, single worker) | `npm run test:destructive` |

`npm test` excludes `@destructive` (parallel run); those run only via `npm run test:destructive`.

## Project Layout

```
config/         App config + user/admin credential objects
documentation/  Toolshop OpenAPI contract (source of truth for API schemas)
enums/          Messages, PaymentMethods, ApiEndpoints, StorageStatePaths
env/            Environment files (.env.example tracked, .env.* git-ignored)
fixtures/       DI fixtures: page objects, apiRequest, Zod schemas, helpers
helpers/        Auth / storage-state helpers, utilities
pages/          Page objects (AppPage, LoginPage, ProductDetailPage, CheckoutPage) + components
test-data/      Static invalid data + Faker/Zod factories
tests/          Specs: api/, e2e/, functional/, auth.setup.ts
presentation/   Workshop materials
```

Import `test` and `expect` in specs from `fixtures/pom/test-options.ts` (the single merged fixture entry point).

## Code Quality

```bash
npm run lint       # ESLint check
npm run lint:fix   # ESLint auto-fix
npm run format     # Prettier
```

Husky runs `lint-staged` (ESLint + Prettier) on staged files before each commit.

## Troubleshooting

- **`APP_URL is undefined` / navigates to `undefined`** -- `env/.env.dev` is missing. Run `cp env/.env.example env/.env.dev` and fill it in.
- **`browserType.launch: Executable doesn't exist`** -- run `npx playwright install --with-deps`.
- **Auth setup fails, all tests skipped** -- the `setup` project runs first; check `APP_URL`/`API_URL` are reachable and `USER_*`/`ADMIN_*` credentials are valid.
- **`Cannot find module '../fixtures/pom/test-options'`** -- import paths are relative; from `tests/app/**/` use `../../../fixtures/pom/test-options`.
- **Tests pass locally but fail in CI** -- ensure CI has all `env/.env.example` variables; reproduce with `npm run test:ci`.

## License

MIT -- see [LICENSE](LICENSE).
