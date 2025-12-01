# 📘 38-Kun: E2E Testing - Playwright bilan Real Browser Testing

## 🎯 Bugungi Maqsad

Bugun End-to-End testing ni Playwright bilan o'rganamiz:
- E2E testing tushunchasi
- Playwright setup
- Test yozish
- Page Object Model
- CI/CD integration

---

## 🤔 E2E Testing Nima?

### Unit Test vs E2E Test

```
Unit Test:
┌─────────────────────────────────────┐
│  function add(a, b) {               │
│    return a + b                     │
│  }                                  │
│                                     │
│  test: expect(add(2, 3)).toBe(5)    │
└─────────────────────────────────────┘
Faqat bitta funksiyani test qiladi

E2E Test:
┌─────────────────────────────────────┐
│  1. Brauzer ochiladi                │
│  2. Login sahifasiga o'tiladi       │
│  3. Email va parol kiritiladi       │
│  4. Login tugmasi bosiladi          │
│  5. Dashboard sahifasi ko'rinadi    │
│  6. User nomi to'g'ri ko'rsatiladi  │
└─────────────────────────────────────┘
Butun ilova real brauzerda test qilinadi
```

### Qachon E2E Test Kerak?

- ✅ Muhim user flow lar (login, checkout, registration)
- ✅ Critical business logic
- ✅ Integration between multiple pages
- ❌ Har bir kichik component (unit test yaxshiroq)
- ❌ Styling/visual tests (visual regression tools yaxshiroq)

---

## 🛠️ Playwright Setup

### O'rnatish

```bash
npm init playwright@latest

# Savollar:
# ✔ Where to put your end-to-end tests? › e2e
# ✔ Add a GitHub Actions workflow? › true
# ✔ Install Playwright browsers? › true
```

### Konfiguratsiya

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  // Test fayllari joylashuvi
  testDir: './e2e',
  
  // Parallel ishga tushirish
  fullyParallel: true,
  
  // CI da forbidOnly
  forbidOnly: !!process.env.CI,
  
  // Retry (CI da ko'proq)
  retries: process.env.CI ? 2 : 0,
  
  // Workers
  workers: process.env.CI ? 1 : undefined,
  
  // Reporter
  reporter: [
    ['html', { open: 'never' }],
    ['list']
  ],
  
  // Global settings
  use: {
    // Base URL
    baseURL: 'http://localhost:5173',
    
    // Trace (xatolikda)
    trace: 'on-first-retry',
    
    // Screenshot (xatolikda)
    screenshot: 'only-on-failure',
    
    // Video (xatolikda)
    video: 'on-first-retry',
    
    // Viewport
    viewport: { width: 1280, height: 720 }
  },
  
  // Brauzerlar
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] }
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] }
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] }
    },
    // Mobile
    {
      name: 'Mobile Chrome',
      use: { ...devices['Pixel 5'] }
    },
    {
      name: 'Mobile Safari',
      use: { ...devices['iPhone 12'] }
    }
  ],
  
  // Dev server
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:5173',
    reuseExistingServer: !process.env.CI,
    timeout: 120 * 1000
  }
})
```

### Package.json Scripts

```json
{
  "scripts": {
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui",
    "test:e2e:debug": "playwright test --debug",
    "test:e2e:report": "playwright show-report"
  }
}
```

---

## ✍️ Test Yozish

### Asosiy Test

```typescript
// e2e/home.spec.ts
import { test, expect } from '@playwright/test'

test.describe('Home Page', () => {
  test('should display welcome message', async ({ page }) => {
    // Navigate
    await page.goto('/')
    
    // Assert
    await expect(page.getByRole('heading', { name: /welcome/i })).toBeVisible()
  })
  
  test('should have correct title', async ({ page }) => {
    await page.goto('/')
    
    await expect(page).toHaveTitle(/My App/)
  })
  
  test('should navigate to about page', async ({ page }) => {
    await page.goto('/')
    
    // Click link
    await page.click('text=About')
    
    // Assert URL
    await expect(page).toHaveURL('/about')
    
    // Assert content
    await expect(page.getByRole('heading', { name: 'About Us' })).toBeVisible()
  })
})
```

### Authentication Test

```typescript
// e2e/auth.spec.ts
import { test, expect } from '@playwright/test'

test.describe('Authentication', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/login')
  })
  
  test('should login successfully with valid credentials', async ({ page }) => {
    // Fill form
    await page.fill('[data-testid="email-input"]', 'test@example.com')
    await page.fill('[data-testid="password-input"]', 'password123')
    
    // Submit
    await page.click('[data-testid="login-button"]')
    
    // Wait for navigation
    await page.waitForURL('/dashboard')
    
    // Assert
    await expect(page).toHaveURL('/dashboard')
    await expect(page.getByText('Welcome back')).toBeVisible()
  })
  
  test('should show error for invalid credentials', async ({ page }) => {
    await page.fill('[data-testid="email-input"]', 'wrong@example.com')
    await page.fill('[data-testid="password-input"]', 'wrongpassword')
    await page.click('[data-testid="login-button"]')
    
    // Assert error message
    await expect(page.getByText('Invalid credentials')).toBeVisible()
    
    // Should stay on login page
    await expect(page).toHaveURL('/login')
  })
  
  test('should show validation errors for empty fields', async ({ page }) => {
    // Submit empty form
    await page.click('[data-testid="login-button"]')
    
    // Assert validation errors
    await expect(page.getByText('Email is required')).toBeVisible()
    await expect(page.getByText('Password is required')).toBeVisible()
  })
  
  test('should logout successfully', async ({ page }) => {
    // Login first
    await page.fill('[data-testid="email-input"]', 'test@example.com')
    await page.fill('[data-testid="password-input"]', 'password123')
    await page.click('[data-testid="login-button"]')
    await page.waitForURL('/dashboard')
    
    // Logout
    await page.click('[data-testid="logout-button"]')
    
    // Assert redirect to login
    await expect(page).toHaveURL('/login')
  })
})
```

### CRUD Operations Test

```typescript
// e2e/tasks.spec.ts
import { test, expect } from '@playwright/test'

test.describe('Task Management', () => {
  // Login before each test
  test.beforeEach(async ({ page }) => {
    await page.goto('/login')
    await page.fill('[data-testid="email-input"]', 'test@example.com')
    await page.fill('[data-testid="password-input"]', 'password123')
    await page.click('[data-testid="login-button"]')
    await page.waitForURL('/dashboard')
  })
  
  test('should create a new task', async ({ page }) => {
    await page.goto('/tasks')
    
    // Click create button
    await page.click('[data-testid="create-task-btn"]')
    
    // Fill form
    await page.fill('[data-testid="task-title"]', 'New Test Task')
    await page.fill('[data-testid="task-description"]', 'This is a test task')
    await page.selectOption('[data-testid="task-priority"]', 'high')
    
    // Submit
    await page.click('[data-testid="save-task-btn"]')
    
    // Assert success
    await expect(page.getByText('Task created successfully')).toBeVisible()
    await expect(page.getByText('New Test Task')).toBeVisible()
  })
  
  test('should edit an existing task', async ({ page }) => {
    await page.goto('/tasks')
    
    // Click edit on first task
    await page.click('[data-testid="edit-task-btn"]:first-child')
    
    // Update title
    await page.fill('[data-testid="task-title"]', 'Updated Task Title')
    
    // Save
    await page.click('[data-testid="save-task-btn"]')
    
    // Assert
    await expect(page.getByText('Task updated successfully')).toBeVisible()
    await expect(page.getByText('Updated Task Title')).toBeVisible()
  })
  
  test('should delete a task', async ({ page }) => {
    await page.goto('/tasks')
    
    // Get task count before
    const tasksBefore = await page.locator('[data-testid="task-item"]').count()
    
    // Click delete
    await page.click('[data-testid="delete-task-btn"]:first-child')
    
    // Confirm deletion
    await page.click('[data-testid="confirm-delete"]')
    
    // Assert
    await expect(page.getByText('Task deleted')).toBeVisible()
    
    // Check count decreased
    const tasksAfter = await page.locator('[data-testid="task-item"]').count()
    expect(tasksAfter).toBe(tasksBefore - 1)
  })
  
  test('should filter tasks by status', async ({ page }) => {
    await page.goto('/tasks')
    
    // Filter by completed
    await page.click('[data-testid="filter-completed"]')
    
    // All visible tasks should be completed
    const tasks = page.locator('[data-testid="task-item"]')
    const count = await tasks.count()
    
    for (let i = 0; i < count; i++) {
      await expect(tasks.nth(i)).toHaveClass(/completed/)
    }
  })
  
  test('should search tasks', async ({ page }) => {
    await page.goto('/tasks')
    
    // Search
    await page.fill('[data-testid="search-input"]', 'important')
    
    // Wait for results
    await page.waitForTimeout(500) // Debounce
    
    // All visible tasks should contain search term
    const tasks = page.locator('[data-testid="task-item"]')
    const count = await tasks.count()
    
    for (let i = 0; i < count; i++) {
      await expect(tasks.nth(i)).toContainText(/important/i)
    }
  })
})
```


---

## 📦 Page Object Model (POM)

Page Object Model - testlarni maintainable qilish uchun pattern.

### Page Objects

```typescript
// e2e/pages/LoginPage.ts
import { type Page, type Locator, expect } from '@playwright/test'

export class LoginPage {
  readonly page: Page
  readonly emailInput: Locator
  readonly passwordInput: Locator
  readonly loginButton: Locator
  readonly errorMessage: Locator
  readonly forgotPasswordLink: Locator
  
  constructor(page: Page) {
    this.page = page
    this.emailInput = page.getByTestId('email-input')
    this.passwordInput = page.getByTestId('password-input')
    this.loginButton = page.getByTestId('login-button')
    this.errorMessage = page.getByTestId('error-message')
    this.forgotPasswordLink = page.getByText('Forgot password?')
  }
  
  async goto() {
    await this.page.goto('/login')
  }
  
  async login(email: string, password: string) {
    await this.emailInput.fill(email)
    await this.passwordInput.fill(password)
    await this.loginButton.click()
  }
  
  async expectError(message: string) {
    await expect(this.errorMessage).toContainText(message)
  }
  
  async expectLoginSuccess() {
    await expect(this.page).toHaveURL('/dashboard')
  }
}
```

```typescript
// e2e/pages/DashboardPage.ts
import { type Page, type Locator, expect } from '@playwright/test'

export class DashboardPage {
  readonly page: Page
  readonly welcomeMessage: Locator
  readonly userMenu: Locator
  readonly logoutButton: Locator
  readonly statsCards: Locator
  
  constructor(page: Page) {
    this.page = page
    this.welcomeMessage = page.getByTestId('welcome-message')
    this.userMenu = page.getByTestId('user-menu')
    this.logoutButton = page.getByTestId('logout-button')
    this.statsCards = page.getByTestId('stats-card')
  }
  
  async goto() {
    await this.page.goto('/dashboard')
  }
  
  async logout() {
    await this.userMenu.click()
    await this.logoutButton.click()
  }
  
  async expectWelcomeMessage(name: string) {
    await expect(this.welcomeMessage).toContainText(`Welcome, ${name}`)
  }
  
  async getStatsCount() {
    return await this.statsCards.count()
  }
}
```

```typescript
// e2e/pages/TasksPage.ts
import { type Page, type Locator, expect } from '@playwright/test'

export class TasksPage {
  readonly page: Page
  readonly createButton: Locator
  readonly searchInput: Locator
  readonly taskList: Locator
  readonly taskItems: Locator
  readonly emptyState: Locator
  
  constructor(page: Page) {
    this.page = page
    this.createButton = page.getByTestId('create-task-btn')
    this.searchInput = page.getByTestId('search-input')
    this.taskList = page.getByTestId('task-list')
    this.taskItems = page.getByTestId('task-item')
    this.emptyState = page.getByTestId('empty-state')
  }
  
  async goto() {
    await this.page.goto('/tasks')
  }
  
  async createTask(title: string, description: string, priority: string = 'medium') {
    await this.createButton.click()
    await this.page.getByTestId('task-title').fill(title)
    await this.page.getByTestId('task-description').fill(description)
    await this.page.getByTestId('task-priority').selectOption(priority)
    await this.page.getByTestId('save-task-btn').click()
  }
  
  async searchTasks(query: string) {
    await this.searchInput.fill(query)
    await this.page.waitForTimeout(500) // Debounce
  }
  
  async deleteTask(index: number = 0) {
    await this.taskItems.nth(index).getByTestId('delete-task-btn').click()
    await this.page.getByTestId('confirm-delete').click()
  }
  
  async getTaskCount() {
    return await this.taskItems.count()
  }
  
  async expectTaskVisible(title: string) {
    await expect(this.page.getByText(title)).toBeVisible()
  }
  
  async expectEmptyState() {
    await expect(this.emptyState).toBeVisible()
  }
}
```

### POM bilan Test

```typescript
// e2e/auth-pom.spec.ts
import { test, expect } from '@playwright/test'
import { LoginPage } from './pages/LoginPage'
import { DashboardPage } from './pages/DashboardPage'

test.describe('Authentication with POM', () => {
  let loginPage: LoginPage
  let dashboardPage: DashboardPage
  
  test.beforeEach(async ({ page }) => {
    loginPage = new LoginPage(page)
    dashboardPage = new DashboardPage(page)
  })
  
  test('should login successfully', async () => {
    await loginPage.goto()
    await loginPage.login('test@example.com', 'password123')
    await loginPage.expectLoginSuccess()
    await dashboardPage.expectWelcomeMessage('Test User')
  })
  
  test('should show error for invalid credentials', async () => {
    await loginPage.goto()
    await loginPage.login('wrong@example.com', 'wrongpassword')
    await loginPage.expectError('Invalid credentials')
  })
  
  test('should logout successfully', async () => {
    await loginPage.goto()
    await loginPage.login('test@example.com', 'password123')
    await loginPage.expectLoginSuccess()
    
    await dashboardPage.logout()
    
    await expect(loginPage.page).toHaveURL('/login')
  })
})
```

---

## 🔧 Test Fixtures

```typescript
// e2e/fixtures.ts
import { test as base } from '@playwright/test'
import { LoginPage } from './pages/LoginPage'
import { DashboardPage } from './pages/DashboardPage'
import { TasksPage } from './pages/TasksPage'

// Extend base test with page objects
type Fixtures = {
  loginPage: LoginPage
  dashboardPage: DashboardPage
  tasksPage: TasksPage
  authenticatedPage: void
}

export const test = base.extend<Fixtures>({
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page))
  },
  
  dashboardPage: async ({ page }, use) => {
    await use(new DashboardPage(page))
  },
  
  tasksPage: async ({ page }, use) => {
    await use(new TasksPage(page))
  },
  
  // Auto-login fixture
  authenticatedPage: async ({ page, loginPage }, use) => {
    await loginPage.goto()
    await loginPage.login('test@example.com', 'password123')
    await page.waitForURL('/dashboard')
    await use()
  }
})

export { expect } from '@playwright/test'
```

```typescript
// e2e/tasks-fixture.spec.ts
import { test, expect } from './fixtures'

test.describe('Tasks with Fixtures', () => {
  // Auto-login before each test
  test.beforeEach(async ({ authenticatedPage }) => {
    // authenticatedPage fixture handles login
  })
  
  test('should create task', async ({ tasksPage }) => {
    await tasksPage.goto()
    await tasksPage.createTask('New Task', 'Description', 'high')
    await tasksPage.expectTaskVisible('New Task')
  })
  
  test('should delete task', async ({ tasksPage }) => {
    await tasksPage.goto()
    const countBefore = await tasksPage.getTaskCount()
    
    await tasksPage.deleteTask(0)
    
    const countAfter = await tasksPage.getTaskCount()
    expect(countAfter).toBe(countBefore - 1)
  })
})
```

---

## 🚀 CI/CD Integration

### GitHub Actions

```yaml
# .github/workflows/e2e.yml
name: E2E Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  e2e-tests:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Install Playwright Browsers
        run: npx playwright install --with-deps
      
      - name: Build app
        run: npm run build
      
      - name: Run E2E tests
        run: npx playwright test
      
      - name: Upload test results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
      
      - name: Upload test videos
        uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: test-videos
          path: test-results/
          retention-days: 7
```

---

## 🎯 Xulosa

| Tushuncha | Tavsif |
|-----------|--------|
| `page.goto()` | Sahifaga o'tish |
| `page.fill()` | Input to'ldirish |
| `page.click()` | Element bosish |
| `expect()` | Assertion |
| `getByTestId()` | data-testid bilan topish |
| `getByRole()` | ARIA role bilan topish |
| `getByText()` | Matn bilan topish |
| Page Object | Maintainable test pattern |
| Fixtures | Reusable test setup |

---

## 🔗 Keyingi Mavzu

[39-Kun: CI/CD va DevOps →](./39-cicd.md)
