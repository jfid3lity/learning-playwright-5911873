# Production Readiness Action Plan

**Project**: learning-playwright-5911873  
**Plan Created**: November 18, 2025  
**Target Completion**: 4-5 weeks  

---

## Overview

This action plan outlines the specific steps needed to transform this educational Playwright project into a production-ready test automation framework. Items are prioritized by criticality and organized into sprints.

---

## Sprint 0: Critical Security Fixes (Week 1, Days 1-3)

**Goal**: Address critical security vulnerabilities that block production use.

### Task 1.1: Update Playwright Dependencies ⚠️ CRITICAL
**Owner**: DevOps/Security Team  
**Effort**: 2 hours  
**Priority**: P0

**Steps**:
```bash
# 1. Backup current package-lock.json
cp package-lock.json package-lock.json.backup

# 2. Update Playwright
npm install @playwright/test@latest

# 3. Verify the update
npm audit

# 4. Test compatibility
npm test

# 5. Re-install browsers
npx playwright install

# 6. Verify all tests pass
npm run test:chromium
```

**Acceptance Criteria**:
- [ ] No high/critical vulnerabilities in `npm audit`
- [ ] All existing tests pass
- [ ] Playwright version >= 1.55.1

---

### Task 1.2: Implement Secrets Management
**Owner**: Development Team  
**Effort**: 4 hours  
**Priority**: P0

**Steps**:

1. **Create environment variable structure**:
```bash
# Create .env.example
cat > .env.example << EOF
# Application URLs
URL=https://practicesoftwaretesting.com
BASE_URL=https://practicesoftwaretesting.com
API_URL=https://api.practicesoftwaretesting.com

# Test Credentials (DO NOT use production credentials)
TEST_USER_EMAIL=customer@practicesoftwaretesting.com
TEST_USER_PASSWORD=welcome01

# Playwright Configuration
HEADLESS=true
WORKERS=1
RETRIES=1
EOF
```

2. **Update .gitignore**:
```bash
echo "" >> .gitignore
echo "# Environment variables" >> .gitignore
echo ".env" >> .gitignore
echo ".env.local" >> .gitignore
```

3. **Remove .env from Git**:
```bash
git rm --cached .env
git commit -m "Remove .env from version control"
```

4. **Update test files** (see Task 1.3)

**Acceptance Criteria**:
- [ ] `.env` not tracked in Git
- [ ] `.env.example` provides template
- [ ] Documentation updated with setup steps

---

### Task 1.3: Refactor Hardcoded Credentials
**Owner**: QA Engineers  
**Effort**: 6 hours  
**Priority**: P0

**Files to Update**:
1. `tests/auth.setup.ts`
2. `tests/login/login.spec.ts`
3. `pages/login/loginPage.ts`

**Implementation**:

```typescript
// tests/auth.setup.ts
import { test as setup, expect } from "@playwright/test";

setup("Create customer 01 auth", async ({ page, context }) => {
  const email = process.env.TEST_USER_EMAIL;
  const password = process.env.TEST_USER_PASSWORD;
  
  if (!email || !password) {
    throw new Error('TEST_USER_EMAIL and TEST_USER_PASSWORD must be set in .env file');
  }
  
  const customer01AuthFile = ".auth/customer01.json";

  await page.goto("/auth/login");

  await page.getByTestId("email").fill(email);
  await page.getByTestId("password").fill(password);
  await page.getByTestId("login-submit").click();

  await expect(page.getByTestId("nav-menu")).toContainText("Jane Doe");
  await context.storageState({ path: customer01AuthFile });
});
```

```typescript
// tests/login/login.spec.ts
test("login without page object", async ({ page }) => {
  const email = process.env.TEST_USER_EMAIL!;
  const password = process.env.TEST_USER_PASSWORD!;
  
  await page.goto("/");
  await page.locator('[data-test="nav-sign-in"]').click();
  await page.locator('[data-test="email"]').fill(email);
  await page.locator('[data-test="password"]').fill(password);
  await page.locator('[data-test="login-submit"]').click();
  await expect(page.locator('[data-test="nav-menu"]')).toContainText("Jane Doe");
  await expect(page.locator('[data-test="page-title"]')).toContainText("My account");
});
```

**Acceptance Criteria**:
- [ ] No credentials hardcoded in any test files
- [ ] All credentials from environment variables
- [ ] Error handling for missing credentials
- [ ] All tests pass with new configuration

---

### Task 1.4: Fix SSL Certificate Validation
**Owner**: Development Team  
**Effort**: 1 hour  
**Priority**: P0

**Implementation**:

```typescript
// playwright.config.ts
export default defineConfig({
  // ... existing config
  use: {
    baseURL: process.env.BASE_URL || "https://practicesoftwaretesting.com",
    testIdAttribute: "data-test",
    trace: "retain-on-failure",
    actionTimeout: 0,
    // Only ignore HTTPS errors in local development
    ignoreHTTPSErrors: process.env.IGNORE_HTTPS_ERRORS === 'true',
    video: "retain-on-failure",
    screenshot: "only-on-failure",
    headless: process.env.HEADLESS !== 'false',
  },
  // ... rest of config
});
```

**Acceptance Criteria**:
- [ ] SSL validation enabled by default
- [ ] Can be disabled via environment variable if needed
- [ ] Tests pass against valid SSL certificates

---

## Sprint 1: CI/CD & Code Quality (Week 1, Days 4-5 & Week 2)

**Goal**: Establish automated testing and code quality standards.

### Task 2.1: Create GitHub Actions CI Workflow
**Owner**: DevOps Team  
**Effort**: 8 hours  
**Priority**: P1

**Implementation**:

```yaml
# .github/workflows/playwright-tests.yml
name: Playwright Tests

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:

jobs:
  test:
    timeout-minutes: 60
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v4
    
    - uses: actions/setup-node@v4
      with:
        node-version: 20
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Install Playwright Browsers
      run: npx playwright install --with-deps
    
    - name: Run security audit
      run: npm audit --audit-level=moderate
      continue-on-error: true
    
    - name: Run Playwright tests
      run: npm test
      env:
        TEST_USER_EMAIL: ${{ secrets.TEST_USER_EMAIL }}
        TEST_USER_PASSWORD: ${{ secrets.TEST_USER_PASSWORD }}
    
    - uses: actions/upload-artifact@v4
      if: always()
      with:
        name: playwright-report
        path: playwright-report/
        retention-days: 30
    
    - uses: actions/upload-artifact@v4
      if: failure()
      with:
        name: test-results
        path: test-results/
        retention-days: 7
```

**Acceptance Criteria**:
- [ ] CI runs on all PRs and main branch commits
- [ ] Test results available as artifacts
- [ ] Security audit runs automatically
- [ ] Secrets properly configured in GitHub

---

### Task 2.2: Add ESLint Configuration
**Owner**: Development Team  
**Effort**: 4 hours  
**Priority**: P1

**Steps**:

```bash
# Install ESLint and plugins
npm install -D eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin \
  eslint-plugin-playwright

# Create .eslintrc.json
cat > .eslintrc.json << EOF
{
  "root": true,
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaVersion": 2022,
    "sourceType": "module",
    "project": "./tsconfig.json"
  },
  "plugins": ["@typescript-eslint", "playwright"],
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:playwright/recommended"
  ],
  "rules": {
    "@typescript-eslint/no-unused-vars": ["error", { "argsIgnorePattern": "^_" }],
    "@typescript-eslint/explicit-function-return-type": "off",
    "@typescript-eslint/no-explicit-any": "warn",
    "playwright/no-hardcoded-urls": "warn"
  },
  "env": {
    "node": true,
    "es2022": true
  }
}
EOF
```

**Update package.json**:
```json
{
  "scripts": {
    "lint": "eslint . --ext .ts",
    "lint:fix": "eslint . --ext .ts --fix"
  }
}
```

**Acceptance Criteria**:
- [ ] ESLint configured for TypeScript
- [ ] Playwright-specific rules enabled
- [ ] No linting errors in existing code
- [ ] Lint command in package.json

---

### Task 2.3: Add Prettier Configuration
**Owner**: Development Team  
**Effort**: 2 hours  
**Priority**: P1

**Steps**:

```bash
# Install Prettier
npm install -D prettier eslint-config-prettier

# Create .prettierrc.json
cat > .prettierrc.json << EOF
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": false,
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "arrowParens": "always"
}
EOF

# Create .prettierignore
cat > .prettierignore << EOF
node_modules
playwright-report
test-results
.auth
*.json
*.md
EOF
```

**Update package.json**:
```json
{
  "scripts": {
    "format": "prettier --write \"**/*.{ts,js,json}\"",
    "format:check": "prettier --check \"**/*.{ts,js,json}\""
  }
}
```

**Acceptance Criteria**:
- [ ] Prettier configured and working
- [ ] All files formatted consistently
- [ ] Format scripts in package.json

---

### Task 2.4: Add TypeScript Configuration
**Owner**: Development Team  
**Effort**: 2 hours  
**Priority**: P1

**Implementation**:

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "commonjs",
    "lib": ["ES2022"],
    "moduleResolution": "node",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "types": ["node", "@playwright/test"],
    "baseUrl": ".",
    "paths": {
      "@pages/*": ["pages/*"],
      "@tests/*": ["tests/*"]
    }
  },
  "include": ["tests/**/*", "pages/**/*", "playwright.config.ts"],
  "exclude": ["node_modules", "test-results", "playwright-report"]
}
```

**Update package.json**:
```json
{
  "scripts": {
    "typecheck": "tsc --noEmit"
  }
}
```

**Acceptance Criteria**:
- [ ] TypeScript strict mode enabled
- [ ] No type errors in codebase
- [ ] Path aliases configured
- [ ] Type checking in package.json scripts

---

### Task 2.5: Add Pre-commit Hooks
**Owner**: Development Team  
**Effort**: 2 hours  
**Priority**: P2

**Steps**:

```bash
# Install Husky and lint-staged
npm install -D husky lint-staged

# Initialize Husky
npx husky install

# Create pre-commit hook
npx husky add .husky/pre-commit "npx lint-staged"
```

**Add to package.json**:
```json
{
  "lint-staged": {
    "*.ts": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{json,md}": [
      "prettier --write"
    ]
  },
  "scripts": {
    "prepare": "husky install"
  }
}
```

**Acceptance Criteria**:
- [ ] Pre-commit hooks configured
- [ ] Lint and format run before commit
- [ ] Failed checks prevent commit

---

## Sprint 2: Test Architecture Improvements (Week 3)

**Goal**: Expand page object model and improve test structure.

### Task 3.1: Create Base Page Class
**Owner**: QA Engineers  
**Effort**: 4 hours  
**Priority**: P2

**Implementation**:

```typescript
// pages/basePage.ts
import { type Page, type Locator } from "@playwright/test";

export abstract class BasePage {
  protected readonly page: Page;
  protected readonly baseURL: string;

  constructor(page: Page) {
    this.page = page;
    this.baseURL = process.env.BASE_URL || "https://practicesoftwaretesting.com";
  }

  async goto(path: string = "") {
    await this.page.goto(`${this.baseURL}${path}`);
  }

  async waitForPageLoad() {
    await this.page.waitForLoadState("networkidle");
  }

  protected getByTestId(testId: string): Locator {
    return this.page.getByTestId(testId);
  }

  async takeScreenshot(name: string) {
    await this.page.screenshot({ path: `screenshots/${name}.png`, fullPage: true });
  }
}
```

**Acceptance Criteria**:
- [ ] Base page class created
- [ ] Common methods extracted
- [ ] Reusable across all page objects

---

### Task 3.2: Create Homepage Page Object
**Owner**: QA Engineers  
**Effort**: 6 hours  
**Priority**: P2

**Implementation**:

```typescript
// pages/homepage/homePage.ts
import { type Page, type Locator } from "@playwright/test";
import { BasePage } from "../basePage";

export class HomePage extends BasePage {
  readonly signInLink: Locator;
  readonly navMenu: Locator;
  readonly searchInput: Locator;
  readonly searchButton: Locator;
  readonly productGrid: Locator;
  readonly navCart: Locator;

  constructor(page: Page) {
    super(page);
    this.signInLink = this.getByTestId("nav-sign-in");
    this.navMenu = this.getByTestId("nav-menu");
    this.searchInput = this.getByTestId("search-query");
    this.searchButton = this.getByTestId("search-submit");
    this.productGrid = page.locator(".col-md-9");
    this.navCart = this.getByTestId("nav-cart");
  }

  async goto() {
    await super.goto("/");
  }

  async search(query: string) {
    await this.searchInput.fill(query);
    await this.searchButton.click();
  }

  async getProductCount(): Promise<number> {
    return await this.productGrid.getByRole("link").count();
  }

  async isUserSignedIn(): Promise<boolean> {
    return await this.navMenu.isVisible();
  }
}
```

**Acceptance Criteria**:
- [ ] HomePage class extends BasePage
- [ ] All home page elements defined
- [ ] Common actions implemented
- [ ] Tests refactored to use HomePage

---

### Task 3.3: Create Checkout Page Object
**Owner**: QA Engineers  
**Effort**: 6 hours  
**Priority**: P2

**Implementation**:

```typescript
// pages/checkout/checkoutPage.ts
import { type Page, type Locator } from "@playwright/test";
import { BasePage } from "../basePage";

export class CheckoutPage extends BasePage {
  readonly proceed1Button: Locator;
  readonly proceed2Button: Locator;
  readonly proceed3Button: Locator;
  readonly finishButton: Locator;
  readonly addressInput: Locator;
  readonly cityInput: Locator;
  readonly stateInput: Locator;
  readonly countryInput: Locator;
  readonly postcodeInput: Locator;
  readonly paymentMethodSelect: Locator;
  readonly monthlyInstallmentsSelect: Locator;
  readonly successMessage: Locator;

  constructor(page: Page) {
    super(page);
    this.proceed1Button = this.getByTestId("proceed-1");
    this.proceed2Button = this.getByTestId("proceed-2");
    this.proceed3Button = this.getByTestId("proceed-3");
    this.finishButton = this.getByTestId("finish");
    this.addressInput = this.getByTestId("address");
    this.cityInput = this.getByTestId("city");
    this.stateInput = this.getByTestId("state");
    this.countryInput = this.getByTestId("country");
    this.postcodeInput = this.getByTestId("postcode");
    this.paymentMethodSelect = this.getByTestId("payment-method");
    this.monthlyInstallmentsSelect = this.getByTestId("monthly_installments");
    this.successMessage = page.locator(".help-block");
  }

  async fillShippingAddress(address: ShippingAddress) {
    await this.addressInput.fill(address.street);
    await this.cityInput.fill(address.city);
    await this.stateInput.fill(address.state);
    await this.countryInput.fill(address.country);
    await this.postcodeInput.fill(address.postcode);
  }

  async selectPaymentMethod(method: string, installments?: string) {
    await this.paymentMethodSelect.selectOption(method);
    if (installments) {
      await this.monthlyInstallmentsSelect.selectOption(installments);
    }
  }

  async completeCheckout(address: ShippingAddress, paymentMethod: string) {
    await this.proceed1Button.click();
    await this.proceed2Button.click();
    await this.fillShippingAddress(address);
    await this.proceed3Button.click();
    await this.selectPaymentMethod(paymentMethod);
    await this.finishButton.click();
  }
}

export interface ShippingAddress {
  street: string;
  city: string;
  state: string;
  country: string;
  postcode: string;
}
```

**Acceptance Criteria**:
- [ ] CheckoutPage class created
- [ ] Checkout flow methods implemented
- [ ] Type-safe address interface
- [ ] Tests refactored to use CheckoutPage

---

### Task 3.4: Create Test Data Factory
**Owner**: QA Engineers  
**Effort**: 4 hours  
**Priority**: P2

**Implementation**:

```typescript
// tests/helpers/testDataFactory.ts
import { faker } from '@faker-js/faker';
import type { ShippingAddress } from '../../pages/checkout/checkoutPage';

export class TestDataFactory {
  static createShippingAddress(): ShippingAddress {
    return {
      street: faker.location.streetAddress(),
      city: faker.location.city(),
      state: faker.location.state(),
      country: faker.location.country(),
      postcode: faker.location.zipCode(),
    };
  }

  static createUser() {
    return {
      email: faker.internet.email(),
      password: faker.internet.password({ length: 12 }),
      firstName: faker.person.firstName(),
      lastName: faker.person.lastName(),
    };
  }

  static getTestCredentials() {
    return {
      email: process.env.TEST_USER_EMAIL!,
      password: process.env.TEST_USER_PASSWORD!,
    };
  }
}
```

**Steps**:
```bash
npm install -D @faker-js/faker
```

**Acceptance Criteria**:
- [ ] Test data factory created
- [ ] Faker library integrated
- [ ] Reusable across all tests
- [ ] Type-safe data generation

---

### Task 3.5: Create Custom Fixtures
**Owner**: QA Engineers  
**Effort**: 6 hours  
**Priority**: P2

**Implementation**:

```typescript
// tests/fixtures/pageFixtures.ts
import { test as base } from '@playwright/test';
import { HomePage } from '../../pages/homepage/homePage';
import { LoginPage } from '../../pages/login/loginPage';
import { CheckoutPage } from '../../pages/checkout/checkoutPage';

type Pages = {
  homePage: HomePage;
  loginPage: LoginPage;
  checkoutPage: CheckoutPage;
};

export const test = base.extend<Pages>({
  homePage: async ({ page }, use) => {
    await use(new HomePage(page));
  },
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
  checkoutPage: async ({ page }, use) => {
    await use(new CheckoutPage(page));
  },
});

export { expect } from '@playwright/test';
```

**Usage Example**:
```typescript
// tests/homepage/home.spec.ts
import { test, expect } from '../fixtures/pageFixtures';

test.describe("Home page", () => {
  test("search for product", async ({ homePage }) => {
    await homePage.goto();
    await homePage.search("Thor Hammer");
    expect(await homePage.getProductCount()).toBe(1);
  });
});
```

**Acceptance Criteria**:
- [ ] Custom fixtures created
- [ ] Page objects auto-instantiated
- [ ] Tests use fixtures
- [ ] Cleaner test code

---

## Sprint 3: Multi-Browser & Advanced Features (Week 4)

**Goal**: Enable cross-browser testing and add advanced features.

### Task 4.1: Enable Multi-Browser Testing
**Owner**: QA Engineers  
**Effort**: 4 hours  
**Priority**: P2

**Implementation**:

```typescript
// playwright.config.ts - Update projects section
projects: [
  {
    name: "setup",
    testMatch: /.*\.setup\.ts/,
  },
  {
    name: "chromium",
    dependencies: ["setup"],
    use: { ...devices["Desktop Chrome"], permissions: ["clipboard-read"] },
  },
  {
    name: "firefox",
    dependencies: ["setup"],
    use: { ...devices["Desktop Firefox"] },
  },
  {
    name: "webkit",
    dependencies: ["setup"],
    use: { ...devices["Desktop Safari"] },
  },
  {
    name: "mobile-chrome",
    dependencies: ["setup"],
    use: { ...devices["Pixel 5"] },
  },
  {
    name: "mobile-safari",
    dependencies: ["setup"],
    use: { ...devices["iPhone 13"] },
  },
],
```

**Update package.json**:
```json
{
  "scripts": {
    "test:all-browsers": "npx playwright test --project chromium firefox webkit",
    "test:mobile": "npx playwright test --project mobile-chrome mobile-safari"
  }
}
```

**Acceptance Criteria**:
- [ ] Firefox and WebKit enabled
- [ ] All tests pass on all browsers
- [ ] Browser-specific scripts added
- [ ] CI updated to test multiple browsers

---

### Task 4.2: Add Test Categorization
**Owner**: QA Engineers  
**Effort**: 4 hours  
**Priority**: P3

**Implementation**:

```typescript
// Tag tests with annotations
test("login @smoke @critical", async ({ loginPage }) => {
  // test code
});

test("search products @regression", async ({ homePage }) => {
  // test code
});

test("checkout flow @e2e @critical", async ({ checkoutPage }) => {
  // test code
});
```

**Update package.json**:
```json
{
  "scripts": {
    "test:smoke": "npx playwright test --grep @smoke",
    "test:critical": "npx playwright test --grep @critical",
    "test:e2e": "npx playwright test --grep @e2e",
    "test:regression": "npx playwright test"
  }
}
```

**Acceptance Criteria**:
- [ ] All tests tagged appropriately
- [ ] Tag-based execution works
- [ ] Scripts for different test suites
- [ ] Documentation updated

---

### Task 4.3: Add API Helper Class
**Owner**: QA Engineers  
**Effort**: 6 hours  
**Priority**: P2

**Implementation**:

```typescript
// tests/helpers/apiClient.ts
import { APIRequestContext } from '@playwright/test';

export class ApiClient {
  private readonly baseURL: string;
  private readonly request: APIRequestContext;

  constructor(request: APIRequestContext) {
    this.request = request;
    this.baseURL = process.env.API_URL || 'https://api.practicesoftwaretesting.com';
  }

  async getProducts(params?: { page?: number; limit?: number; search?: string }) {
    const queryParams = new URLSearchParams();
    if (params?.page) queryParams.set('page', params.page.toString());
    if (params?.limit) queryParams.set('limit', params.limit.toString());
    if (params?.search) queryParams.set('q', params.search);

    const response = await this.request.get(
      `${this.baseURL}/products?${queryParams.toString()}`
    );
    return response;
  }

  async login(email: string, password: string) {
    const response = await this.request.post(`${this.baseURL}/users/login`, {
      data: { email, password },
    });
    return response;
  }

  async getProduct(id: string) {
    const response = await this.request.get(`${this.baseURL}/products/${id}`);
    return response;
  }

  async searchProducts(query: string) {
    const response = await this.request.get(
      `${this.baseURL}/products/search?q=${encodeURIComponent(query)}`
    );
    return response;
  }
}
```

**Fixture Integration**:
```typescript
// tests/fixtures/apiFixtures.ts
import { test as base } from '@playwright/test';
import { ApiClient } from '../helpers/apiClient';

export const test = base.extend({
  apiClient: async ({ request }, use) => {
    await use(new ApiClient(request));
  },
});
```

**Acceptance Criteria**:
- [ ] API client class created
- [ ] All API endpoints wrapped
- [ ] Type-safe methods
- [ ] Tests refactored to use API client

---

### Task 4.4: Add Retry Strategies
**Owner**: QA Engineers  
**Effort**: 3 hours  
**Priority**: P3

**Implementation**:

```typescript
// tests/helpers/retryHelper.ts
import { Page } from '@playwright/test';

export async function retryOnNetworkError<T>(
  fn: () => Promise<T>,
  maxRetries: number = 3,
  delay: number = 1000
): Promise<T> {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn();
    } catch (error: any) {
      if (i === maxRetries - 1) throw error;
      if (error.message?.includes('net::')) {
        console.log(`Network error, retrying... (${i + 1}/${maxRetries})`);
        await new Promise(resolve => setTimeout(resolve, delay));
      } else {
        throw error;
      }
    }
  }
  throw new Error('Max retries exceeded');
}

export async function waitForStableElement(
  page: Page,
  selector: string,
  timeout: number = 5000
) {
  await page.waitForSelector(selector, { state: 'visible', timeout });
  await page.waitForTimeout(100); // Wait for animations
}
```

**Acceptance Criteria**:
- [ ] Retry helper created
- [ ] Network error handling
- [ ] Stable element waiting
- [ ] Applied to flaky tests

---

### Task 4.5: Add Performance Monitoring
**Owner**: QA Engineers  
**Effort**: 6 hours  
**Priority**: P3

**Implementation**:

```typescript
// tests/helpers/performanceMonitor.ts
import { Page } from '@playwright/test';

export class PerformanceMonitor {
  static async measurePageLoad(page: Page): Promise<PerformanceMetrics> {
    const performanceTiming = await page.evaluate(() => {
      const timing = performance.timing;
      return {
        loadTime: timing.loadEventEnd - timing.navigationStart,
        domContentLoaded: timing.domContentLoadedEventEnd - timing.navigationStart,
        firstPaint: performance.getEntriesByType('paint')[0]?.startTime || 0,
      };
    });

    return performanceTiming;
  }

  static async assertPerformance(page: Page, thresholds: PerformanceThresholds) {
    const metrics = await this.measurePageLoad(page);
    
    if (thresholds.maxLoadTime && metrics.loadTime > thresholds.maxLoadTime) {
      console.warn(`Page load time ${metrics.loadTime}ms exceeds threshold ${thresholds.maxLoadTime}ms`);
    }
  }
}

export interface PerformanceMetrics {
  loadTime: number;
  domContentLoaded: number;
  firstPaint: number;
}

export interface PerformanceThresholds {
  maxLoadTime?: number;
  maxDomContentLoaded?: number;
  maxFirstPaint?: number;
}
```

**Usage**:
```typescript
test("homepage loads within budget", async ({ page }) => {
  await page.goto("/");
  await PerformanceMonitor.assertPerformance(page, {
    maxLoadTime: 3000,
    maxDomContentLoaded: 2000,
  });
});
```

**Acceptance Criteria**:
- [ ] Performance monitor created
- [ ] Metrics collection working
- [ ] Threshold assertions
- [ ] Performance tests added

---

## Sprint 4: Documentation & Final Polish (Week 5)

**Goal**: Complete documentation and finalize the framework.

### Task 5.1: Create Comprehensive Testing Guide
**Owner**: QA Lead  
**Effort**: 8 hours  
**Priority**: P2

**Create**: `docs/TESTING_GUIDE.md`

**Content Outline**:
1. Framework Overview
2. Getting Started
3. Writing Tests
4. Page Object Model
5. Test Data Management
6. Running Tests
7. Debugging Tests
8. CI/CD Integration
9. Best Practices
10. Troubleshooting

**Acceptance Criteria**:
- [ ] Comprehensive testing guide created
- [ ] Code examples included
- [ ] Best practices documented
- [ ] Reviewed by team

---

### Task 5.2: Create Architecture Documentation
**Owner**: Tech Lead  
**Effort**: 6 hours  
**Priority**: P2

**Create**: `docs/ARCHITECTURE.md`

**Content Outline**:
1. System Architecture
2. Test Structure
3. Design Patterns Used
4. Technology Stack
5. Configuration Management
6. Dependency Management
7. Scaling Considerations

**Acceptance Criteria**:
- [ ] Architecture documentation created
- [ ] Diagrams included
- [ ] Design decisions explained

---

### Task 5.3: Update Main README
**Owner**: Tech Lead  
**Effort**: 4 hours  
**Priority**: P2

**Updates Needed**:
1. Installation instructions
2. Environment setup
3. Running tests guide
4. CI/CD integration
5. Contributing guidelines
6. Troubleshooting section
7. Links to detailed docs

**Acceptance Criteria**:
- [ ] README updated
- [ ] All sections complete
- [ ] Links validated
- [ ] Examples working

---

### Task 5.4: Add Troubleshooting Guide
**Owner**: QA Engineers  
**Effort**: 4 hours  
**Priority**: P3

**Create**: `docs/TROUBLESHOOTING.md`

**Content**:
1. Common Issues
   - Installation problems
   - Browser issues
   - Network errors
   - Authentication failures
2. Debugging Techniques
3. Log Analysis
4. Contact Information

**Acceptance Criteria**:
- [ ] Troubleshooting guide created
- [ ] Common issues documented
- [ ] Solutions provided

---

### Task 5.5: Code Review & Cleanup
**Owner**: Entire Team  
**Effort**: 8 hours  
**Priority**: P1

**Activities**:
1. Review all code changes
2. Remove commented code
3. Ensure consistent formatting
4. Verify all tests pass
5. Run full security audit
6. Update dependencies
7. Clean up temporary files

**Acceptance Criteria**:
- [ ] Code review completed
- [ ] No linting errors
- [ ] All tests pass
- [ ] No security vulnerabilities
- [ ] Clean git history

---

## Definition of Done

A task is considered "Done" when:
- [ ] Code is written and follows project standards
- [ ] Unit/integration tests pass
- [ ] Code is reviewed and approved
- [ ] Documentation is updated
- [ ] No new security vulnerabilities introduced
- [ ] Changes are merged to main branch

---

## Success Metrics

Track these metrics throughout implementation:

| Metric | Target | Current | Status |
|--------|--------|---------|--------|
| Security Vulnerabilities | 0 | 2 High | 🔴 |
| Test Coverage | >80% | N/A | ⚪ |
| Code Quality (ESLint) | 0 errors | N/A | ⚪ |
| Type Safety | 100% typed | N/A | ⚪ |
| CI Pipeline | Automated | Manual | 🔴 |
| Documentation | Complete | Partial | 🟡 |
| Browser Coverage | 3+ browsers | 1 | 🔴 |
| Test Execution Time | <10 min | Unknown | ⚪ |

---

## Risk Management

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Breaking changes in tests | High | Medium | Comprehensive testing after each change |
| Dependency conflicts | Medium | Medium | Lock file management, careful updates |
| External site unavailability | High | High | Mock endpoints for critical tests |
| Team capacity | Medium | High | Prioritize P0/P1 items, defer P3/P4 |
| Browser compatibility | Low | Medium | Test early and often |

---

## Resources Required

- **Team**: 2-3 QA Engineers, 1 DevOps Engineer, 1 Tech Lead
- **Time**: 4-5 weeks (1 sprint for critical fixes, 3-4 sprints for full implementation)
- **Tools**: 
  - GitHub Actions (included)
  - ESLint, Prettier (free)
  - Playwright (free)
  - Optional: Snyk for security scanning

---

## Post-Implementation

After completing this action plan:

1. **Monitor & Maintain**
   - Weekly security audits
   - Monthly dependency updates
   - Quarterly framework review

2. **Continuous Improvement**
   - Collect feedback from team
   - Track test flakiness
   - Optimize execution time
   - Expand test coverage

3. **Team Training**
   - Onboard new team members
   - Share best practices
   - Document lessons learned

---

*This action plan should be reviewed and updated at the start of each sprint.*
