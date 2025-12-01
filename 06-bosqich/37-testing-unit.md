# 📘 37-Kun: Unit Testing - Vitest bilan Test Yozish

## 🎯 Bugungi Maqsad

Bugun Vue componentlarni professional darajada test qilishni o'rganamiz:
- Testing asoslari va AAA pattern
- Vitest setup
- Component testing
- Composables testing
- Mocking
- Test coverage

---

## 🤔 Nima Uchun Test Yozish Kerak?

### Testsiz Kod

```javascript
// Kod yozdingiz, ishlayapti
function calculateTotal(items) {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0)
}

// 3 oy o'tdi, yangi feature qo'shdingiz
function calculateTotal(items, discount = 0) {
  const subtotal = items.reduce((sum, item) => sum + item.price * item.quantity, 0)
  return subtotal - discount  // ❌ Xato: discount foiz bo'lishi kerak edi!
}

// Production da bug topildi 😱
// Mijozlar noto'g'ri narx ko'rdi
// Kompaniya pul yo'qotdi
```

### Test bilan Kod

```javascript
// Test yozdingiz
test('should calculate total with percentage discount', () => {
  const items = [{ price: 100, quantity: 2 }]
  const result = calculateTotal(items, 10) // 10% discount
  expect(result).toBe(180) // 200 - 20 = 180
})

// Kod o'zgartirdingiz
function calculateTotal(items, discount = 0) {
  const subtotal = items.reduce((sum, item) => sum + item.price * item.quantity, 0)
  return subtotal - discount  // Test FAIL! ❌
}

// Xatoni darhol topdingiz va to'g'riladingiz ✅
function calculateTotal(items, discountPercent = 0) {
  const subtotal = items.reduce((sum, item) => sum + item.price * item.quantity, 0)
  return subtotal * (1 - discountPercent / 100)
}
```

---

## 📚 Testing Asoslari

### Test Turlari

```
┌─────────────────────────────────────────────────────────────┐
│                        E2E Tests                            │
│                   (Butun ilova, sekin)                      │
├─────────────────────────────────────────────────────────────┤
│                   Integration Tests                         │
│              (Bir nechta component birgalikda)              │
├─────────────────────────────────────────────────────────────┤
│                      Unit Tests                             │
│            (Alohida funksiya/component, tez)                │
└─────────────────────────────────────────────────────────────┘
        ↑ Kam                                    Ko'p ↓
        ↑ Sekin                                  Tez ↓
```

### AAA Pattern

```javascript
test('should add item to cart', () => {
  // Arrange - Tayyorlash
  const cart = []
  const product = { id: 1, name: 'Phone', price: 999 }
  
  // Act - Bajarish
  addToCart(cart, product)
  
  // Assert - Tekshirish
  expect(cart).toHaveLength(1)
  expect(cart[0].id).toBe(1)
})
```

---

## 🛠️ Vitest Setup

### O'rnatish

```bash
npm install -D vitest @vue/test-utils happy-dom @testing-library/vue
```

### Konfiguratsiya

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config'
import vue from '@vitejs/plugin-vue'
import { fileURLToPath } from 'url'

export default defineConfig({
  plugins: [vue()],
  
  test: {
    // Global test funksiyalari (describe, it, expect)
    globals: true,
    
    // DOM environment
    environment: 'happy-dom',
    
    // Test fayllari
    include: ['src/**/*.{test,spec}.{js,ts}'],
    
    // Setup fayl
    setupFiles: ['./src/test/setup.ts'],
    
    // Coverage
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html', 'lcov'],
      exclude: [
        'node_modules/',
        'src/test/',
        '**/*.d.ts'
      ]
    }
  },
  
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url))
    }
  }
})
```

### Setup File

```typescript
// src/test/setup.ts
import { config } from '@vue/test-utils'
import { createPinia, setActivePinia } from 'pinia'

// Global mocks
vi.mock('@/lib/axios', () => ({
  default: {
    get: vi.fn(),
    post: vi.fn(),
    put: vi.fn(),
    delete: vi.fn()
  }
}))

// Pinia setup
beforeEach(() => {
  setActivePinia(createPinia())
})

// Global components
config.global.stubs = {
  RouterLink: true,
  RouterView: true
}
```

### Package.json Scripts

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage",
    "test:ui": "vitest --ui"
  }
}
```

---

## 🧩 Component Testing

### Oddiy Component Test

```vue
<!-- src/components/Button.vue -->
<script setup lang="ts">
interface Props {
  variant?: 'primary' | 'secondary' | 'danger'
  size?: 'sm' | 'md' | 'lg'
  disabled?: boolean
  loading?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  variant: 'primary',
  size: 'md',
  disabled: false,
  loading: false
})

const emit = defineEmits<{
  click: [event: MouseEvent]
}>()

function handleClick(event: MouseEvent) {
  if (!props.disabled && !props.loading) {
    emit('click', event)
  }
}
</script>

<template>
  <button
    :class="['btn', `btn-${variant}`, `btn-${size}`]"
    :disabled="disabled || loading"
    @click="handleClick"
  >
    <span v-if="loading" class="spinner">⏳</span>
    <slot />
  </button>
</template>
```

```typescript
// src/components/__tests__/Button.test.ts
import { describe, it, expect, vi } from 'vitest'
import { mount } from '@vue/test-utils'
import Button from '../Button.vue'

describe('Button', () => {
  // Rendering tests
  describe('rendering', () => {
    it('renders slot content', () => {
      const wrapper = mount(Button, {
        slots: {
          default: 'Click me'
        }
      })
      
      expect(wrapper.text()).toContain('Click me')
    })
    
    it('applies variant class', () => {
      const wrapper = mount(Button, {
        props: { variant: 'danger' }
      })
      
      expect(wrapper.classes()).toContain('btn-danger')
    })
    
    it('applies size class', () => {
      const wrapper = mount(Button, {
        props: { size: 'lg' }
      })
      
      expect(wrapper.classes()).toContain('btn-lg')
    })
    
    it('shows spinner when loading', () => {
      const wrapper = mount(Button, {
        props: { loading: true }
      })
      
      expect(wrapper.find('.spinner').exists()).toBe(true)
    })
  })
  
  // Interaction tests
  describe('interactions', () => {
    it('emits click event when clicked', async () => {
      const wrapper = mount(Button)
      
      await wrapper.trigger('click')
      
      expect(wrapper.emitted('click')).toBeTruthy()
      expect(wrapper.emitted('click')).toHaveLength(1)
    })
    
    it('does not emit click when disabled', async () => {
      const wrapper = mount(Button, {
        props: { disabled: true }
      })
      
      await wrapper.trigger('click')
      
      expect(wrapper.emitted('click')).toBeFalsy()
    })
    
    it('does not emit click when loading', async () => {
      const wrapper = mount(Button, {
        props: { loading: true }
      })
      
      await wrapper.trigger('click')
      
      expect(wrapper.emitted('click')).toBeFalsy()
    })
  })
  
  // Accessibility tests
  describe('accessibility', () => {
    it('has disabled attribute when disabled', () => {
      const wrapper = mount(Button, {
        props: { disabled: true }
      })
      
      expect(wrapper.attributes('disabled')).toBeDefined()
    })
    
    it('has disabled attribute when loading', () => {
      const wrapper = mount(Button, {
        props: { loading: true }
      })
      
      expect(wrapper.attributes('disabled')).toBeDefined()
    })
  })
})
```


### Form Component Test

```typescript
// src/components/__tests__/LoginForm.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { mount, flushPromises } from '@vue/test-utils'
import LoginForm from '../LoginForm.vue'

describe('LoginForm', () => {
  let wrapper: ReturnType<typeof mount>
  
  beforeEach(() => {
    wrapper = mount(LoginForm)
  })
  
  describe('validation', () => {
    it('shows error when email is empty', async () => {
      await wrapper.find('form').trigger('submit')
      
      expect(wrapper.text()).toContain('Email kiritilishi shart')
    })
    
    it('shows error when email format is invalid', async () => {
      await wrapper.find('[data-testid="email-input"]').setValue('invalid-email')
      await wrapper.find('form').trigger('submit')
      
      expect(wrapper.text()).toContain('Email formati noto\'g\'ri')
    })
    
    it('shows error when password is too short', async () => {
      await wrapper.find('[data-testid="email-input"]').setValue('test@example.com')
      await wrapper.find('[data-testid="password-input"]').setValue('123')
      await wrapper.find('form').trigger('submit')
      
      expect(wrapper.text()).toContain('Parol kamida 6 ta belgi')
    })
  })
  
  describe('submission', () => {
    it('emits submit event with valid data', async () => {
      await wrapper.find('[data-testid="email-input"]').setValue('test@example.com')
      await wrapper.find('[data-testid="password-input"]').setValue('password123')
      await wrapper.find('form').trigger('submit')
      
      expect(wrapper.emitted('submit')).toBeTruthy()
      expect(wrapper.emitted('submit')![0]).toEqual([{
        email: 'test@example.com',
        password: 'password123'
      }])
    })
    
    it('disables submit button while loading', async () => {
      await wrapper.setProps({ loading: true })
      
      const button = wrapper.find('[data-testid="submit-button"]')
      expect(button.attributes('disabled')).toBeDefined()
    })
    
    it('shows loading text while submitting', async () => {
      await wrapper.setProps({ loading: true })
      
      expect(wrapper.text()).toContain('Kutilmoqda...')
    })
  })
})
```

---

## 🔧 Composables Testing

```typescript
// src/composables/__tests__/useCounter.test.ts
import { describe, it, expect, beforeEach } from 'vitest'
import { useCounter } from '../useCounter'

describe('useCounter', () => {
  describe('initialization', () => {
    it('initializes with default value 0', () => {
      const { count } = useCounter()
      expect(count.value).toBe(0)
    })
    
    it('initializes with custom value', () => {
      const { count } = useCounter(10)
      expect(count.value).toBe(10)
    })
  })
  
  describe('increment', () => {
    it('increments count by 1', () => {
      const { count, increment } = useCounter(0)
      
      increment()
      
      expect(count.value).toBe(1)
    })
    
    it('increments by custom step', () => {
      const { count, increment } = useCounter(0, { step: 5 })
      
      increment()
      
      expect(count.value).toBe(5)
    })
    
    it('does not exceed max value', () => {
      const { count, increment } = useCounter(9, { max: 10 })
      
      increment()
      increment() // Should not exceed 10
      
      expect(count.value).toBe(10)
    })
  })
  
  describe('decrement', () => {
    it('decrements count by 1', () => {
      const { count, decrement } = useCounter(5)
      
      decrement()
      
      expect(count.value).toBe(4)
    })
    
    it('does not go below min value', () => {
      const { count, decrement } = useCounter(1, { min: 0 })
      
      decrement()
      decrement() // Should not go below 0
      
      expect(count.value).toBe(0)
    })
  })
  
  describe('reset', () => {
    it('resets to initial value', () => {
      const { count, increment, reset } = useCounter(5)
      
      increment()
      increment()
      reset()
      
      expect(count.value).toBe(5)
    })
  })
  
  describe('doubled getter', () => {
    it('returns doubled value', () => {
      const { count, doubled } = useCounter(5)
      
      expect(doubled.value).toBe(10)
    })
    
    it('updates when count changes', () => {
      const { count, doubled, increment } = useCounter(5)
      
      increment()
      
      expect(doubled.value).toBe(12)
    })
  })
})
```

### Async Composable Test

```typescript
// src/composables/__tests__/useFetch.test.ts
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest'
import { useFetch } from '../useFetch'
import { flushPromises } from '@vue/test-utils'

// Mock fetch
const mockFetch = vi.fn()
global.fetch = mockFetch

describe('useFetch', () => {
  beforeEach(() => {
    mockFetch.mockReset()
  })
  
  it('fetches data successfully', async () => {
    const mockData = { id: 1, name: 'Test' }
    mockFetch.mockResolvedValueOnce({
      ok: true,
      json: () => Promise.resolve(mockData)
    })
    
    const { data, isLoading, error } = useFetch('/api/test')
    
    // Initially loading
    expect(isLoading.value).toBe(true)
    expect(data.value).toBeNull()
    
    await flushPromises()
    
    // After fetch
    expect(isLoading.value).toBe(false)
    expect(data.value).toEqual(mockData)
    expect(error.value).toBeNull()
  })
  
  it('handles fetch error', async () => {
    mockFetch.mockResolvedValueOnce({
      ok: false,
      status: 404
    })
    
    const { data, isLoading, error } = useFetch('/api/test')
    
    await flushPromises()
    
    expect(isLoading.value).toBe(false)
    expect(data.value).toBeNull()
    expect(error.value).toBeTruthy()
  })
  
  it('handles network error', async () => {
    mockFetch.mockRejectedValueOnce(new Error('Network error'))
    
    const { data, error } = useFetch('/api/test')
    
    await flushPromises()
    
    expect(data.value).toBeNull()
    expect(error.value).toBe('Network error')
  })
  
  it('does not fetch immediately when immediate is false', () => {
    useFetch('/api/test', { immediate: false })
    
    expect(mockFetch).not.toHaveBeenCalled()
  })
  
  it('refetches when execute is called', async () => {
    mockFetch.mockResolvedValue({
      ok: true,
      json: () => Promise.resolve({ id: 1 })
    })
    
    const { execute } = useFetch('/api/test', { immediate: false })
    
    await execute()
    await execute()
    
    expect(mockFetch).toHaveBeenCalledTimes(2)
  })
})
```

---

## 🎭 Mocking

### API Mocking

```typescript
// src/components/__tests__/UserList.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { mount, flushPromises } from '@vue/test-utils'
import UserList from '../UserList.vue'
import api from '@/lib/axios'

// Mock axios
vi.mock('@/lib/axios')

describe('UserList', () => {
  const mockUsers = [
    { id: 1, name: 'Ali', email: 'ali@test.com' },
    { id: 2, name: 'Vali', email: 'vali@test.com' }
  ]
  
  beforeEach(() => {
    vi.clearAllMocks()
  })
  
  it('displays users after loading', async () => {
    vi.mocked(api.get).mockResolvedValueOnce({ data: mockUsers })
    
    const wrapper = mount(UserList)
    
    // Loading state
    expect(wrapper.text()).toContain('Loading')
    
    await flushPromises()
    
    // Users displayed
    expect(wrapper.text()).toContain('Ali')
    expect(wrapper.text()).toContain('Vali')
  })
  
  it('shows error message on API failure', async () => {
    vi.mocked(api.get).mockRejectedValueOnce(new Error('API Error'))
    
    const wrapper = mount(UserList)
    await flushPromises()
    
    expect(wrapper.text()).toContain('Xatolik')
  })
  
  it('calls API with correct URL', async () => {
    vi.mocked(api.get).mockResolvedValueOnce({ data: [] })
    
    mount(UserList)
    await flushPromises()
    
    expect(api.get).toHaveBeenCalledWith('/users')
  })
})
```

### Store Mocking

```typescript
// src/views/__tests__/Dashboard.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest'
import { mount } from '@vue/test-utils'
import { createTestingPinia } from '@pinia/testing'
import Dashboard from '../Dashboard.vue'
import { useUserStore } from '@/stores/user'

describe('Dashboard', () => {
  it('shows user name when authenticated', () => {
    const wrapper = mount(Dashboard, {
      global: {
        plugins: [
          createTestingPinia({
            initialState: {
              user: {
                user: { id: 1, name: 'Ali', email: 'ali@test.com' },
                isAuthenticated: true
              }
            }
          })
        ]
      }
    })
    
    expect(wrapper.text()).toContain('Ali')
  })
  
  it('redirects to login when not authenticated', () => {
    const push = vi.fn()
    
    mount(Dashboard, {
      global: {
        plugins: [
          createTestingPinia({
            initialState: {
              user: {
                user: null,
                isAuthenticated: false
              }
            }
          })
        ],
        mocks: {
          $router: { push }
        }
      }
    })
    
    expect(push).toHaveBeenCalledWith('/login')
  })
})
```

---

## 📊 Test Coverage

```bash
# Coverage report
npm run test:coverage
```

```typescript
// vitest.config.ts
export default defineConfig({
  test: {
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html', 'lcov'],
      
      // Minimum coverage thresholds
      thresholds: {
        lines: 80,
        functions: 80,
        branches: 80,
        statements: 80
      },
      
      // Files to include
      include: ['src/**/*.{ts,vue}'],
      
      // Files to exclude
      exclude: [
        'src/main.ts',
        'src/router/index.ts',
        '**/*.d.ts',
        'src/test/**'
      ]
    }
  }
})
```

---

## ✅ Testing Best Practices

```typescript
// ✅ Test behavior, not implementation
it('shows success message after save', async () => {
  // Test what user sees
  expect(wrapper.text()).toContain('Saved successfully')
})

// ✅ Use data-testid for selectors
<button data-testid="submit-btn">Submit</button>
wrapper.find('[data-testid="submit-btn"]')

// ✅ One assertion per test (when possible)
it('increments count', () => {
  expect(count.value).toBe(1)
})

// ✅ Descriptive test names
it('should display error message when email is invalid')

// ✅ Arrange-Act-Assert pattern
it('adds item to cart', () => {
  // Arrange
  const cart = useCartStore()
  const product = { id: 1, price: 100 }
  
  // Act
  cart.addItem(product)
  
  // Assert
  expect(cart.items).toHaveLength(1)
})
```

---

## 🎯 Xulosa

| Tushuncha | Tavsif |
|-----------|--------|
| `describe` | Test guruhi |
| `it` / `test` | Bitta test |
| `expect` | Assertion |
| `mount` | Component render |
| `vi.mock` | Module mock |
| `vi.fn` | Function mock |
| `flushPromises` | Async kutish |
| `beforeEach` | Har testdan oldin |

---

## 🔗 Keyingi Mavzu

[38-Kun: E2E Testing →](./38-testing-e2e.md)
