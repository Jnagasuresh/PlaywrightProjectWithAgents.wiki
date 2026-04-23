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
