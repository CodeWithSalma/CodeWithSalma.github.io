# Web Automation – SauceDemo (Katalon Studio)

Automated UI tests for [SauceDemo](https://www.saucedemo.com/) covering login, cart, checkout and a full purchase flow.

---

## Technology Stack

| Technology                   | Purpose             |
| ---------------------------- | ------------------- |
| Katalon Studio 11.5.0        | Test automation     |
| Groovy                       | Scripts and keyword |
| Microsoft Edge (Chromium)    | Browser             |

## Framework Features

- Smoke and regression test suites
- Data files for login and checkout test data
- Reusable objects in `Object Repository/`
- Custom keyword `verifyTotals`, which compares item total, tax (8%) and grand total against a price catalog kept separate from the page

## Test Suites and Results

| Suite           | Test cases | Latest recorded result  |
| --------------- | ---------- | ----------------------- |
| `TS-SMOKE`      | 4          | 4 passed (1 Dec 2026)   |
| `TS-REGRESSION` | 18         | 18 passed (1 Dec 2026)  |

The regression suite includes 7 login, 3 cart, 7 checkout and 1 end-to-end test case.

## How to Run

1. Clone the repository.
2. In Katalon Studio, choose **File > Open Project** and select `SaucedemoKatalon`.
3. Open `Test Suites/TS-SMOKE` or `Test Suites/TS-REGRESSION`.
4. Select **Edge Chromium** and click **Run**.

## Related Project

This suite was later [migrated to Playwright](../playwright-saucedemo/index.md).

## Repository

[SaucedemoKatalon](https://github.com/CodeWithSalma/SaucedemoKatalon)
