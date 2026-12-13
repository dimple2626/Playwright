# Playwright Test Automation Suite - SauceDemo

This is a small end-to-end test suite written with Playwright and JavaScript against the free practice site saucedemo.com. It covers login, product listing, cart, and checkout. Copy each file below into the folder structure shown, then run the tests.

## Setup

1. Install Node.js (version 18 or higher) from nodejs.org.
2. Create a folder named `playwright-saucedemo` and open it in VS Code or a terminal.
3. Run `npm init -y` to create the package file.
4. Run `npm init playwright@latest` and choose JavaScript when asked. Accept the defaults.
5. Replace or add the files below, then run `npx playwright test`.
6. View the report with `npx playwright show-report`.

## Folder structure

```
playwright-saucedemo/
  playwright.config.js
  package.json
  README.md
  pages/
    LoginPage.js
    InventoryPage.js
    CartPage.js
    CheckoutPage.js
  tests/
    login.spec.js
    cart.spec.js
    checkout.spec.js
```

## playwright.config.js

```javascript
const { defineConfig, devices } = require('@playwright/test');

module.exports = defineConfig({
  testDir: './tests',
  fullyParallel: true,
  retries: 1,
  reporter: [['html'], ['list']],
  use: {
    baseURL: 'https://www.saucedemo.com',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
  ],
});
```

## pages/LoginPage.js

```javascript
class LoginPage {
  constructor(page) {
    this.page = page;
    this.username = page.locator('[data-test="username"]');
    this.password = page.locator('[data-test="password"]');
    this.loginButton = page.locator('[data-test="login-button"]');
    this.errorMessage = page.locator('[data-test="error"]');
  }

  async goto() {
    await this.page.goto('/');
  }

  async login(user, pass) {
    await this.username.fill(user);
    await this.password.fill(pass);
    await this.loginButton.click();
  }
}

module.exports = { LoginPage };
```

## pages/InventoryPage.js

```javascript
class InventoryPage {
  constructor(page) {
    this.page = page;
    this.title = page.locator('[data-test="title"]');
    this.items = page.locator('[data-test="inventory-item"]');
    this.cartBadge = page.locator('[data-test="shopping-cart-badge"]');
    this.cartLink = page.locator('[data-test="shopping-cart-link"]');
  }

  async addToCart(productSlug) {
    await this.page.locator(`[data-test="add-to-cart-${productSlug}"]`).click();
  }

  async openCart() {
    await this.cartLink.click();
  }
}

module.exports = { InventoryPage };
```

## pages/CartPage.js

```javascript
class CartPage {
  constructor(page) {
    this.page = page;
    this.items = page.locator('[data-test="inventory-item"]');
    this.checkoutButton = page.locator('[data-test="checkout"]');
  }

  async removeItem(productSlug) {
    await this.page.locator(`[data-test="remove-${productSlug}"]`).click();
  }

  async startCheckout() {
    await this.checkoutButton.click();
  }
}

module.exports = { CartPage };
```

## pages/CheckoutPage.js

```javascript
class CheckoutPage {
  constructor(page) {
    this.page = page;
    this.firstName = page.locator('[data-test="firstName"]');
    this.lastName = page.locator('[data-test="lastName"]');
    this.postalCode = page.locator('[data-test="postalCode"]');
    this.continueButton = page.locator('[data-test="continue"]');
    this.finishButton = page.locator('[data-test="finish"]');
    this.confirmation = page.locator('[data-test="complete-header"]');
    this.errorMessage = page.locator('[data-test="error"]');
  }

  async fillDetails(first, last, zip) {
    await this.firstName.fill(first);
    await this.lastName.fill(last);
    await this.postalCode.fill(zip);
    await this.continueButton.click();
  }

  async finish() {
    await this.finishButton.click();
  }
}

module.exports = { CheckoutPage };
```

## tests/login.spec.js

```javascript
const { test, expect } = require('@playwright/test');
const { LoginPage } = require('../pages/LoginPage');

test.describe('Login', () => {
  test('valid user can log in', async ({ page }) => {
    const login = new LoginPage(page);
    await login.goto();
    await login.login('standard_user', 'secret_sauce');
    await expect(page).toHaveURL(/inventory/);
  });

  test('locked out user sees an error', async ({ page }) => {
    const login = new LoginPage(page);
    await login.goto();
    await login.login('locked_out_user', 'secret_sauce');
    await expect(login.errorMessage).toContainText('locked out');
  });

  test('wrong password shows an error', async ({ page }) => {
    const login = new LoginPage(page);
    await login.goto();
    await login.login('standard_user', 'wrong_password');
    await expect(login.errorMessage).toContainText('do not match');
  });

  test('empty username shows a required error', async ({ page }) => {
    const login = new LoginPage(page);
    await login.goto();
    await login.login('', 'secret_sauce');
    await expect(login.errorMessage).toContainText('Username is required');
  });
});
```

## tests/cart.spec.js

```javascript
const { test, expect } = require('@playwright/test');
const { LoginPage } = require('../pages/LoginPage');
const { InventoryPage } = require('../pages/InventoryPage');
const { CartPage } = require('../pages/CartPage');

test.describe('Cart', () => {
  test.beforeEach(async ({ page }) => {
    const login = new LoginPage(page);
    await login.goto();
    await login.login('standard_user', 'secret_sauce');
  });

  test('inventory shows six products', async ({ page }) => {
    const inventory = new InventoryPage(page);
    await expect(inventory.items).toHaveCount(6);
  });

  test('adding a product updates the cart badge', async ({ page }) => {
    const inventory = new InventoryPage(page);
    await inventory.addToCart('sauce-labs-backpack');
    await expect(inventory.cartBadge).toHaveText('1');
  });

  test('removing a product empties the cart', async ({ page }) => {
    const inventory = new InventoryPage(page);
    const cart = new CartPage(page);
    await inventory.addToCart('sauce-labs-backpack');
    await inventory.openCart();
    await cart.removeItem('sauce-labs-backpack');
    await expect(cart.items).toHaveCount(0);
  });
});
```

## tests/checkout.spec.js

```javascript
const { test, expect } = require('@playwright/test');
const { LoginPage } = require('../pages/LoginPage');
const { InventoryPage } = require('../pages/InventoryPage');
const { CartPage } = require('../pages/CartPage');
const { CheckoutPage } = require('../pages/CheckoutPage');

test.describe('Checkout', () => {
  test.beforeEach(async ({ page }) => {
    const login = new LoginPage(page);
    await login.goto();
    await login.login('standard_user', 'secret_sauce');
    const inventory = new InventoryPage(page);
    await inventory.addToCart('sauce-labs-backpack');
    await inventory.openCart();
    await new CartPage(page).startCheckout();
  });

  test('user can complete an order end to end', async ({ page }) => {
    const checkout = new CheckoutPage(page);
    await checkout.fillDetails('Dimple', 'Kanwar', '302001');
    await checkout.finish();
    await expect(checkout.confirmation).toHaveText('Thank you for your order!');
  });

  test('missing first name shows an error', async ({ page }) => {
    const checkout = new CheckoutPage(page);
    await checkout.fillDetails('', 'Kanwar', '302001');
    await expect(checkout.errorMessage).toContainText('First Name is required');
  });
});
```

## README.md

```markdown
# Playwright Test Automation Suite - SauceDemo

End-to-end UI tests for https://www.saucedemo.com written with Playwright and JavaScript, using the Page Object Model.

## What is covered
- Login: valid, locked-out, wrong password, empty username
- Inventory: product count, add to cart, cart badge
- Cart: remove item
- Checkout: complete order, missing field validation

## Tech
Playwright, JavaScript (Node.js), Page Object Model, HTML reports

## How to run
1. npm install
2. npx playwright install
3. npx playwright test
4. npx playwright show-report

## Author
Dimple Kanwar
```

## Pushing it to GitHub

1. Create a new empty repository on github.com named `playwright-saucedemo`.
2. In your project folder run `git init`, then `git add .`, then `git commit -m "Add Playwright test suite"`.
3. Run `git branch -M main`, then `git remote add origin <your repository link>`, then `git push -u origin main`.
4. Add a `.gitignore` file containing `node_modules`, `playwright-report`, and `test-results` before the first commit.
