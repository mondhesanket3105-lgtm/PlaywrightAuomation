# Playwright Test Automation Project

A modern test automation framework built with Playwright and TypeScript.

## Project Structure

```
.
├── tests/
│   ├── example.spec.ts          # Example test suite
│   └── fixtures/                # Page object models and fixtures (optional)
├── playwright.config.ts         # Playwright configuration
├── package.json                 # Project dependencies
└── README.md                    # This file
```

## Installation

1. Ensure you have Node.js (v16 or higher) installed
2. Install dependencies:

```bash
npm install
```

3. Install Playwright browsers:

```bash
npx playwright install
```

## Running Tests

### Run all tests
```bash
npm test
```

### Run tests in headed mode (see browser UI)
```bash
npm run test:headed
```

### Run tests in debug mode
```bash
npm run test:debug
```

### Run tests in UI mode (interactive)
```bash
npm run test:ui
```

### View test report
```bash
npm run test:report
```

### Run specific test file
```bash
npx playwright test tests/example.spec.ts
```

### Run tests matching a pattern
```bash
npx playwright test -g "should navigate"
```

## Configuration

Edit `playwright.config.ts` to customize:

- **baseURL**: Change the target website URL
- **Projects**: Add Firefox, WebKit browsers
- **webServer**: Configure local development server if needed
- **retries**: Set retry count for flaky tests
- **workers**: Adjust parallel test execution

## Example Tests

The `tests/example.spec.ts` file contains sample tests demonstrating:
- Page navigation
- Element visibility checks
- Text content assertions
- Link counting

## Creating New Tests

1. Create a new test file in the `tests/` directory (e.g., `login.spec.ts`)
2. Import test utilities:

```typescript
import { test, expect } from '@playwright/test';

test('your test name', async ({ page }) => {
  await page.goto('/');
  // Add your test steps here
});
```

3. Use Playwright's powerful locators and assertions

## Key Playwright Concepts

- **Locators**: Find elements on the page (`page.locator()`, `page.getByRole()`, `page.getByText()`)
- **Actions**: Interact with elements (`click()`, `fill()`, `selectOption()`)
- **Assertions**: Verify expected behavior (`expect()`)
- **Fixtures**: Reusable test setup (configure in `playwright.config.ts`)

## Useful Links

- [Playwright Documentation](https://playwright.dev)
- [API Reference](https://playwright.dev/docs/api/class-page)
- [Best Practices](https://playwright.dev/docs/best-practices)
- [Debugging Tests](https://playwright.dev/docs/debug)

## Troubleshooting

**Tests fail with "Target page, context or browser has been closed"**
- Ensure test execution completes before browser closes
- Check for proper async/await usage

**Timeout errors**
- Increase timeout in `playwright.config.ts` or per-test
- Check if page selector is correct

**Browser not found**
- Run `npx playwright install` to install browsers

## License

ISC
