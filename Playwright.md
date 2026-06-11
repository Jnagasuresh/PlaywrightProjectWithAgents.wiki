# Playwright Assertions

[Playwright assertions](https://playwright.dev/docs/test-assertions)

| Check Type | Method | Description |
|---|---|---|
| Visibility | `toBeVisible()` | Checks if the element is visible to the user. |
| Enablement | `toBeEnabled()` | Verifies the element is not disabled. |
| Text Content | `toHaveText()` | Checks if the element contains specific text. |
| Value | `toHaveValue()` | Verifies the input value of a form field. |
| Attribute | `toHaveAttribute()` | Checks for specific HTML attributes (like `src` or `href`). |
| Count | `toHaveCount()` | Verifies the number of elements matching a locator. |
| Checked State | `toBeChecked()` | Ensures a checkbox or radio button is selected. |

Examples:

await expect(page).toHaveTitle("Google")

## Type script static function for login helper and clean up activity
# Playwright configuration file

```text
playwright.config.ts
  │
  ├── globalSetup          ← login admin + user, save .auth/*.json
  │
  ├── spec file loads
  │   ├── beforeAll        ← seed suite data via API
  │   │
  │   ├── beforeEach       ← navigate, set up state per test
  │   ├── test runs        ← steps execute with page objects
  │   ├── afterEach        ← screenshot on fail, clear session
  │   │
  │   └── afterAll         ← delete suite data via API
  │
  └── globalTeardown       ← delete .auth files, final cleanup
```
## Sample Spec File -Clean, Readable, Scalable

// specs/checkout/checkout.spec.ts
import { test, expect } from '../../fixtures/base.fixture';

test.describe('Checkout Flow', { tag: '@checkout' }, () => {

  // ── Hooks ──────────────────────────────────────────────

```
  test.beforeAll(async ({ request }) => {
    // Seed any suite-level test data via API
    await request.post('/api/test-data/checkout-products');
  });

  test.beforeEach(async ({ page, checkoutPage }) => {
    // Each test starts fresh at checkout with items in cart
    await page.goto('/shop');
    await page.locator('.add-to-cart').first().click();
    await checkoutPage.goto();
  });

  test.afterEach(async ({ page }, testInfo) => {
    // Screenshot on failure
    if (testInfo.status !== testInfo.expectedStatus) {
      await page.screenshot({
        path: `screenshots/fail-${testInfo.title}-${Date.now()}.png`
      });
    }

    // Clear session state between tests
    await AuthHelper.clearSession(page);
  });

  test.afterAll(async ({ request }) => {
    // Clean up suite-level seed data
    await request.delete('/api/test-data/checkout-products');
  });
```
  // ── Tests ──────────────────────────────────────────────
```
  test('should complete checkout with valid card',
    { tag: ['@smoke', '@critical'] },
    async ({ checkoutPage }) => {

      await test.step('Verify cart summary', async () => {
        await checkoutPage.verifyOrderSummary('$99.00');
      });

      await test.step('Enter payment details', async () => {
        await checkoutPage.fillCardDetails('4242424242424242', '12/26', '123');
      });

      await test.step('Place order', async () => {
        await checkoutPage.placeOrder();
      });

      await test.step('Verify confirmation', async () => {
        const toast = await checkoutPage.getToastMessage();
        expect(toast).toContain('Order placed successfully');
      });
    }
  );

  test('should show error for declined card',
    { tag: '@regression' },
    async ({ checkoutPage }) => {

      await checkoutPage.fillCardDetails('4000000000000002', '12/26', '123');
      await checkoutPage.placeOrder();

      const toast = await checkoutPage.getToastMessage();
      expect(toast).toContain('Your card was declined');
    }
  );

  test('admin can apply discount code',
    { tag: ['@regression', '@admin'] },
    async ({ page, checkoutPage }) => {
      // Override session for this test only
      await page.context().storageState({ path: '.auth/admin.json' });

      await page.locator('#discount-code').fill('SAVE20');
      await page.locator('#apply-discount').click();
      await checkoutPage.verifyOrderSummary('$79.20');
    }
  );

});
```
```
// Web-first assertion: waits for the dashboard to appear
  const welcomeMessage = page.locator('#welcome');
  await expect(welcomeMessage).toBeVisible();
  await expect(welcomeMessage).toHaveText('Welcome, testuser!');

// Verifies that the loading spinner is gone
await expect(page.locator('.spinner')).not.toBeVisible();


Equality: expect(value).toBe(100);
Truthiness: expect(response.ok()).toBeTruthy();
Objects: expect(data).toContainEqual({ id: 1 });
```

## test.step

```
import { test, expect } from '@playwright/test';

test('End-to-end checkout flow', async ({ page }) => {
  
  await test.step('Log into application', async () => {
    await page.goto('https://example.com/login');
    await page.fill('#username', 'user123');
    await page.fill('#password', 'securePassword');
    await page.click('#login-button');
    await expect(page).toHaveURL('https://example.com/dashboard');
  });

  await test.step('Add item to cart', async () => {
    await page.click('#search');
    await page.fill('#search', 'Mechanical Keyboard');
    await page.press('#search', 'Enter');
    await page.click('.add-to-cart-btn');
    await expect(page.locator('#cart-count')).toHaveText('1');
  });

  await test.step('Complete checkout', async () => {
    await page.click('#checkout-btn');
    await page.fill('#credit-card', '4111222233334444');
    await page.click('#submit-order');
    await expect(page.locator('.success-message')).toBeVisible();
  });
  
});
```
## Spread operator (...)
1. Used to expand elements from an array or properties from an object into another array/object or function call:

| Usage | Example | What it does |
|-------|---------|--------------|
| **Arrays** | `const arr2 = [...arr1]` | Creates a shallow copy of `arr1` |
| **Merging arrays** | `const merged = [...arr1, ...arr2]` | Combines two arrays |
| **Objects** | `const obj2 = {...obj1}` | Creates a shallow copy of `obj1` |
| **Merging objects** | `const merged = {...obj1, ...obj2}` | Combines properties from both objects |
| **Function arguments** | `myFunc(...argsArray)` | Passes array elements as individual arguments |

2. Used in function signatures to collect an indefinite number of arguments into an array:

```typescript
function sum(...numbers: number[]) {  // collects all remaining arguments
  return numbers.reduce((a, b) => a + b, 0);
}
sum(1, 2, 3); // numbers =[1][2][3]
```
---
# Interceptors
- route.continue
- route.fulfill
- route.abort

- playwright [link](https://playwright.dev/docs/api/class-route)
---
## Playwright Wait types
locator.waitFor()
Network Waits:
 - `waitForResponse()`
 - `waitForRequest()`
 - `waitForLoadState()`

WaitforFunction()
- Event Waits
     - waitForEvent()
- Page-level waits
      - WaitForURL()
      - waitForSelector()
      - waitForTimeout()
---

## Standard design

```
tests/
├── fixtures/
│   ├── base.fixture.ts        ← extends Playwright test with custom fixtures
│   └── page-objects.fixture.ts
├── page-objects/
│   ├── base.page.ts           ← shared methods all pages inherit
│   ├── login.page.ts
│   ├── dashboard.page.ts
│   └── checkout.page.ts
├── hooks/
│   ├── global-setup.ts        ← runs once before entire suite
│   └── global-teardown.ts     ← runs once after entire suite
├── helpers/
│   ├── auth.helper.ts         ← login logic, session management
│   ├── api.helper.ts          ← API seed/cleanup
│   └── data.helper.ts         ← test data factories
├── specs/
│   ├── auth/
│   │   └── login.spec.ts
│   ├── checkout/
│   │   └── checkout.spec.ts
│   └── dashboard/
│       └── dashboard.spec.ts
├── .auth/                     ← saved session states (gitignored)
│   ├── admin.json
│   └── user.json
└── playwright.config.ts
```

# Project Configuration file

[**Playwright documentation for configuration**](https://playwright.dev/docs/test-configuration)

- :white_check_mark: **To ignore ssl certificate error**, use setting `ignoreHttpsErrors:true` flag
- :white_check_mark: `viewport: {width:720, height:720}` will help to control browser size
- :white_check_mark:  `...devices['']` will help to set up devices configurations like **iphone 11**
- :white_check_mark:  To allow location permissions set `permissions:['geolocation']`

### Video Recording
   - [ ] video : 'retain-on-failure'
   - [x] screenshot: 'on'
   - [ ] tace: 'on'