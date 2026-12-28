# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: LoginFunc.spec.js >> Login Functionality with POM
- Location: tests\LoginFunc.spec.js:21:1

# Error details

```
ReferenceError: page is not defined
```

# Test source

```ts
  1  | import LoginPage from "../pages/LoginPage";
  2  | import { ROUTES, TITLES } from "../utils/constants.js";
  3  | import { test, expect } from "../fixtures/baseFixture.js"; // 👈 our file
  4  | import { logger } from "../utils/logger.js";
  5  | 
  6  | test("Login Functionality Test", async ({ page }) => {
  7  |   // Navigate to the login page
  8  |   await page.goto("https://www.saucedemo.com/");
  9  | 
  10 |   // Fill in the username and password fields
  11 |   await page.locator("#user-name").fill("standard_user");
  12 |   await page.locator("#password").fill("secret_sauce");
  13 | 
  14 |   // Click the login button
  15 |   await page.click("#login-button");
  16 | 
  17 |   // Assert that the user is redirected to the dashboard
  18 |   await expect(page).toHaveURL(ROUTES.INVENTORY);
  19 | });
  20 | 
  21 | test("Login Functionality with POM", async ({}) => {
> 22 |   const loginPage = new LoginPage(page);
     |                                   ^ ReferenceError: page is not defined
  23 |   await loginPage.open();
  24 |   await loginPage.login("standard_user", "secret_sauce");
  25 | });
  26 | 
  27 | test("Login Functionality with POM 1", async ({ page }) => {
  28 |   const loginPage = new LoginPage(page);
  29 |   await loginPage.open();
  30 |   await loginPage.login("standard_user", "secret_sauce");
  31 |   await expect(page.locator(".title")).toHaveText(TITLES.PRODUCTS);
  32 |   logger.info(`Opened login page: ${loginPage.page.url()}`);
  33 | });
  34 | 
  35 | test("Fixtures", async ({ loginPage, inventoryPage }) => {
  36 |   loginPage.open();
  37 |   await loginPage.login("standard_user", "secret_sauce");
  38 | });
  39 | 
```