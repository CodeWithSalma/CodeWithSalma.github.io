# SauceDemo – Katalon to Playwright (TypeScript)

A migration of the [SauceDemo Katalon project](https://github.com/CodeWithSalma/SaucedemoKatalon) to Playwright Test with TypeScript, keeping the original test case IDs.

---

## Technology Stack

| Technology      | Purpose                |
| --------------- | ---------------------- |
| Playwright Test | UI automation          |
| TypeScript      | Test code              |
| Node.js / npm   | Runtime and packages   |

## Key Design Decisions

- **Independent tests:** each test gets a fresh browser context; an `authenticatedPage` fixture handles login.
- **Stable locators:** mainly `getByTestId()`, based on SauceDemo's `data-test` attributes.
- **No fixed sleeps:** web-first assertions wait for the required state.
- **Independent price oracle:** expected totals come from `tests/data/catalog.ts`, calculated in integer cents.
- **Tags:** `@smoke` and `@regression`.
- **Migration fix:** the Last Name validation (`TC-CHK-003`) now checks the actual error message text.

## Test Coverage

| Spec file          | Test case IDs                           | Tests  |
| ------------------ | --------------------------------------- | ------ |
| `auth.spec.ts`     | TC-LOG-001, 002, 004, 005, 007, 015, 016 | 7     |
| `cart.spec.ts`     | TC-CRT-001, 004, 005                    | 3      |
| `checkout.spec.ts` | TC-CHK-001, 002, 003, 004, 009, 010, 013 | 7     |
| `e2e.spec.ts`      | TC-E2E-001                              | 1      |
| **Total**          |                                         | **18** |

**Latest run: 18/18 passed.**

Tests run on Chromium with the Desktop Edge device profile. Traces and videos are retained on failure, with screenshots for failed tests.

## How to Run

```bash
git clone https://github.com/CodeWithSalma/saucedemo-playwright-typescript.git
cd saucedemo-playwright-typescript
npm install
npx playwright install
npm test
```

Other commands: `npm run test:smoke`, `npm run test:regression`, `npm run test:headed`, `npm run test:report`.

## Repository

[saucedemo-playwright-typescript](https://github.com/CodeWithSalma/saucedemo-playwright-typescript)
