# Playwright OrangeHRM Project

This project uses Playwright with TypeScript to automate the OrangeHRM demo application. The tests follow the Page Object Model pattern and cover the login and system-user management flows.

## Project structure

```text
tests/                  Playwright test scenarios
pages/                  Page objects for login, dashboard, and admin pages
componants/             Shared page components, such as the side panel
utilities/              Reusable actions, assertions, and wait helpers
test-data/              Test data and enums
playwright.config.ts    Playwright configuration
tsconfig.json           TypeScript configuration
playwright-report/      Generated HTML test report
test-results/           Generated traces and test artifacts
```

## Test scenarios

The main scenario in `tests/orangeHrm.spec.ts`:

1. Opens the OrangeHRM demo login page.
2. Logs in with the configured admin credentials.
3. Opens the Admin section.
4. Records the number of system users.
5. Adds a unique enabled admin user.
6. Verifies that the user count increases.
7. Searches for and deletes the newly created user.
8. Refreshes the page and verifies that the user count decreases.

## Prerequisites

- Node.js 18 or later
- npm

## Installation

From the project directory, install the dependencies:

```bash
npm install
npx playwright install chromium
```

On Windows, you can also install all required Playwright browser dependencies with:

```bash
npx playwright install
```

## Running the tests

Run the test suite in Chromium:

```bash
npx playwright test
```

Run a specific test file:

```bash
npx playwright test tests/orangeHrm.spec.ts
```

Run in headed mode is already enabled in `playwright.config.ts` through `headless: false`.

The HTML report is generated after the run and can be opened with:

```bash
npx playwright show-report
```

## Configuration

- Tests are discovered from the `tests` directory.
- Chromium is the configured browser project.
- Tests run in parallel.
- HTML reporting is enabled.
- Test traces are recorded when a retry is needed.

The OrangeHRM demo credentials are defined in `test-data/enums/loginData.ts`.
