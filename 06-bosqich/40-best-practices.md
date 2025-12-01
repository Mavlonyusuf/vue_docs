# 📘 40-Kun: Best Practices - Professional Vue Development

## 🎯 Bugungi Maqsad

Bugun Vue.js loyihalarida eng yaxshi amaliyotlarni o'rganamiz:
- Project structure
- Component best practices
- State management patterns
- Code style va conventions
- Performance tips
- Security checklist
- Code review guidelines

---

## 📁 Project Structure

### Tavsiya Etilgan Struktura

```
src/
├── assets/                 # Static files (images, fonts, styles)
│   ├── images/
│   ├── fonts/
│   └── styles/
│       ├── main.css
│       └── variables.css
│
├── components/             # Reusable components
│   ├── common/             # Generic components (Button, Input, Modal)
│   │   ├── BaseButton.vue
│   │   ├── BaseInput.vue
│   │   └── BaseModal.vue
│   ├── layout/             # Layout components
│   │   ├── TheHeader.vue
│   │   ├── TheSidebar.vue
│   │   └── TheFooter.vue
│   └── features/           # Feature-specific components
│       ├── auth/
│       ├── dashboard/
│       └── settings/
│
├── composables/            # Reusable composition functions
│   ├── useAuth.ts
│   ├── useFetch.ts
│   └── useLocalStorage.ts
│
├── stores/                 # Pinia stores
│   ├── index.ts
│   ├── auth.ts
│   ├── user.ts
│   └── settings.ts
│
├── services/               # API services
│   ├── api.ts
│   ├── authService.ts
│   └── userService.ts
│
├── types/                  # TypeScript types
│   ├── index.ts
│   ├── user.ts
│   └── api.ts
│
├── utils/                  # Utility functions
│   ├── formatters.ts
│   ├── validators.ts
│   └── helpers.ts
│
├── views/                  # Page components (router views)
│   ├── HomeView.vue
│   ├── auth/
│   │   ├── LoginView.vue
│   │   └── RegisterView.vue
│   └── dashboard/
│       ├── DashboardView.vue
│       └── SettingsView.vue
│
├── router/                 # Vue Router
│   ├── index.ts
│   └── guards.ts
│
├── plugins/                # Vue plugins
│   └── index.ts
│
├── lib/                    # Third-party configurations
│   ├── axios.ts
│   └── sentry.ts
│
├── App.vue
└── main.ts
```

### Naming Conventions

```typescript
// Components - PascalCase
BaseButton.vue
UserProfile.vue
TheHeader.vue      // Single instance components

// Composables - camelCase with "use" prefix
useAuth.ts
useFetch.ts
useLocalStorage.ts

// Stores - camelCase with "use" prefix
useAuthStore.ts
useUserStore.ts

// Services - camelCase with "Service" suffix
authService.ts
userService.ts

// Types - PascalCase
User.ts
ApiResponse.ts

// Utils - camelCase
formatDate.ts
validateEmail.ts
```

---

## 🧩 Component Best Practices

### 1. Single Responsibility

```vue
<!-- ❌ YOMON - Juda ko'p vazifa -->
<script setup>
// User data
// Cart data
// Product data
// 500+ lines of code
</script>

<!-- ✅ YAXSHI - Bitta vazifa -->
<!-- UserProfile.vue - faqat user profile -->
<!-- ShoppingCart.vue - faqat cart -->
<!-- ProductList.vue - faqat products -->
```

### 2. Props Best Practices

```vue
<script setup lang="ts">
// ✅ YAXSHI - Typed props with defaults
interface Props {
  title: string
  count?: number
  variant?: 'primary' | 'secondary'
  items?: string[]
}

const props = withDefaults(defineProps<Props>(), {
  count: 0,
  variant: 'primary',
  items: () => []
})

// ❌ YOMON - Untyped props
// defineProps(['title', 'count'])
</script>
```

### 3. Emits Best Practices

```vue
<script setup lang="ts">
// ✅ YAXSHI - Typed emits
const emit = defineEmits<{
  'update:modelValue': [value: string]
  'submit': [data: FormData]
  'delete': [id: number]
}>()

// ✅ YAXSHI - Kebab-case event names
emit('update:modelValue', value)

// ❌ YOMON - camelCase events
// emit('updateModelValue', value)
</script>
```

### 4. Component Size

```vue
<script setup>
// ✅ YAXSHI - 100-200 lines max
// Agar 300+ line bo'lsa, split qiling
</script>

<template>
  <!-- ✅ YAXSHI - Template ham kichik bo'lsin -->
  <!-- Murakkab logic ni computed yoki methods ga chiqaring -->
</template>
```

### 5. Script Setup Order

```vue
<script setup lang="ts">
// 1. Type imports
import type { User } from '@/types'

// 2. Component imports
import BaseButton from '@/components/common/BaseButton.vue'

// 3. Composable imports
import { useAuth } from '@/composables/useAuth'

// 4. Props & Emits
const props = defineProps<{ user: User }>()
const emit = defineEmits<{ update: [user: User] }>()

// 5. Composables usage
const { isAuthenticated } = useAuth()

// 6. Reactive state
const isLoading = ref(false)
const formData = reactive({ name: '', email: '' })

// 7. Computed properties
const fullName = computed(() => `${props.user.firstName} ${props.user.lastName}`)

// 8. Watchers
watch(() => props.user, (newUser) => {
  // ...
})

// 9. Methods
function handleSubmit() {
  // ...
}

// 10. Lifecycle hooks
onMounted(() => {
  // ...
})
</script>
```

---

## 🗃️ State Management Patterns

### Qachon Nima Ishlatish

```typescript
// 1. Local State - Component-specific
const count = ref(0)
const isOpen = ref(false)

// 2. Props/Emits - Parent-child communication
// Parent: <Child :value="value" @update="handleUpdate" />
// Child: emit('update', newValue)

// 3. Provide/Inject - Deep component tree
// Ancestor: provide('theme', theme)
// Descendant: const theme = inject('theme')

// 4. Composables - Reusable logic
const { user, login, logout } = useAuth()

// 5. Pinia - Global state
const userStore = useUserStore()
```

### Pinia Best Practices

```typescript
// ✅ YAXSHI - Setup Store (Composition API style)
export const useUserStore = defineStore('user', () => {
  // State
  const user = ref<User | null>(null)
  const isLoading = ref(false)
  
  // Getters
  const isAuthenticated = computed(() => !!user.value)
  
  // Actions
  async function login(credentials: Credentials) {
    isLoading.value = true
    try {
      user.value = await authService.login(credentials)
    } finally {
      isLoading.value = false
    }
  }
  
  return { user, isLoading, isAuthenticated, login }
})

// ✅ YAXSHI - Store naming
useUserStore      // ✅
useCartStore      // ✅
userStore         // ❌ "use" prefix yo'q
```


---

## 🎨 Code Style

### ESLint Configuration

```javascript
// .eslintrc.cjs
module.exports = {
  root: true,
  extends: [
    'eslint:recommended',
    '@vue/eslint-config-typescript',
    '@vue/eslint-config-prettier'
  ],
  parserOptions: {
    ecmaVersion: 'latest'
  },
  rules: {
    // Vue specific
    'vue/multi-word-component-names': 'error',
    'vue/component-api-style': ['error', ['script-setup']],
    'vue/define-macros-order': ['error', {
      order: ['defineProps', 'defineEmits']
    }],
    'vue/block-order': ['error', {
      order: ['script', 'template', 'style']
    }],
    'vue/no-unused-refs': 'error',
    'vue/no-useless-v-bind': 'error',
    
    // TypeScript
    '@typescript-eslint/no-unused-vars': 'error',
    '@typescript-eslint/explicit-function-return-type': 'off',
    '@typescript-eslint/no-explicit-any': 'warn',
    
    // General
    'no-console': process.env.NODE_ENV === 'production' ? 'warn' : 'off',
    'no-debugger': process.env.NODE_ENV === 'production' ? 'error' : 'off'
  }
}
```

### Prettier Configuration

```json
// .prettierrc
{
  "semi": false,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "none",
  "printWidth": 100,
  "bracketSpacing": true,
  "arrowParens": "avoid",
  "vueIndentScriptAndStyle": false
}
```

### Template Best Practices

```vue
<template>
  <!-- ✅ YAXSHI - Attribute order -->
  <BaseButton
    v-if="isVisible"
    v-model="value"
    :id="buttonId"
    :class="buttonClass"
    :disabled="isDisabled"
    @click="handleClick"
  >
    Click me
  </BaseButton>
  
  <!-- ✅ YAXSHI - v-for with :key -->
  <div v-for="item in items" :key="item.id">
    {{ item.name }}
  </div>
  
  <!-- ❌ YOMON - v-if with v-for -->
  <!-- <div v-for="item in items" v-if="item.active"> -->
  
  <!-- ✅ YAXSHI - computed bilan filter -->
  <div v-for="item in activeItems" :key="item.id">
    {{ item.name }}
  </div>
</template>
```

---

## ⚡ Performance Tips

### 1. Lazy Loading

```typescript
// Routes
const routes = [
  {
    path: '/dashboard',
    component: () => import('@/views/DashboardView.vue')
  }
]

// Components
const HeavyChart = defineAsyncComponent(() => 
  import('@/components/HeavyChart.vue')
)
```

### 2. Computed vs Methods

```vue
<script setup>
// ✅ YAXSHI - computed (cached)
const filteredItems = computed(() => 
  items.value.filter(item => item.active)
)

// ❌ YOMON - method (har safar qayta hisoblanadi)
function getFilteredItems() {
  return items.value.filter(item => item.active)
}
</script>

<template>
  <!-- ✅ computed -->
  <div v-for="item in filteredItems" :key="item.id" />
  
  <!-- ❌ method -->
  <!-- <div v-for="item in getFilteredItems()" :key="item.id" /> -->
</template>
```

### 3. v-memo for Lists

```vue
<template>
  <div 
    v-for="item in items" 
    :key="item.id"
    v-memo="[item.id, item.selected]"
  >
    <!-- Faqat id yoki selected o'zgarganda re-render -->
    <ExpensiveComponent :item="item" />
  </div>
</template>
```

### 4. shallowRef for Large Objects

```typescript
// ❌ Deep reactivity (sekin)
const bigData = ref({ /* 1000+ properties */ })

// ✅ Shallow reactivity (tez)
const bigData = shallowRef({ /* 1000+ properties */ })
```

### 5. Virtual Scrolling

```vue
<script setup>
import { RecycleScroller } from 'vue-virtual-scroller'
</script>

<template>
  <!-- 10,000+ items uchun -->
  <RecycleScroller
    :items="items"
    :item-size="50"
    key-field="id"
    v-slot="{ item }"
  >
    <div>{{ item.name }}</div>
  </RecycleScroller>
</template>
```

---

## 🔒 Security Checklist

```
✅ XSS Prevention
  □ v-html faqat sanitize qilingan content bilan
  □ User input ni escape qilish
  □ DOMPurify ishlatish

✅ Authentication
  □ Token ni memory da saqlash
  □ httpOnly cookies
  □ Route guards

✅ Data Validation
  □ Client-side validation (Zod)
  □ Server-side validation
  □ Input sanitization

✅ Sensitive Data
  □ Secrets in environment variables
  □ No hardcoded credentials
  □ HTTPS only

✅ Dependencies
  □ npm audit regularly
  □ Keep dependencies updated
  □ Review new dependencies
```

---

## ✅ Code Review Checklist

### Component Review

```
□ Single responsibility
□ Props are typed with defaults
□ Emits are typed
□ No unused imports/variables
□ Proper error handling
□ Loading states handled
□ Accessible (a11y)
□ Responsive design
```

### Logic Review

```
□ No memory leaks (cleanup in onUnmounted)
□ Async operations handled properly
□ Error boundaries in place
□ Input validation
□ Edge cases handled
□ No infinite loops/watchers
```

### Performance Review

```
□ Large lists use virtual scrolling
□ Images are optimized and lazy loaded
□ Lazy loading where appropriate
□ No unnecessary re-renders
□ Computed used instead of methods
□ Proper :key usage in v-for
```

### Security Review

```
□ No XSS vulnerabilities
□ User input sanitized
□ Sensitive data not exposed
□ Authentication checked
□ Authorization enforced
□ No console.log in production
```

---

## 📝 Documentation

### Component Documentation

```vue
<script setup lang="ts">
/**
 * BaseButton - Reusable button component
 * 
 * @example
 * <BaseButton variant="primary" @click="handleClick">
 *   Click me
 * </BaseButton>
 */

interface Props {
  /** Button variant style */
  variant?: 'primary' | 'secondary' | 'danger'
  /** Button size */
  size?: 'sm' | 'md' | 'lg'
  /** Disable the button */
  disabled?: boolean
  /** Show loading spinner */
  loading?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  variant: 'primary',
  size: 'md',
  disabled: false,
  loading: false
})
</script>
```

### README Template

```markdown
# Project Name

## Setup

```bash
npm install
npm run dev
```

## Scripts

- `npm run dev` - Development server
- `npm run build` - Production build
- `npm run test` - Run tests
- `npm run lint` - Lint code

## Project Structure

```
src/
├── components/
├── views/
├── stores/
└── ...
```

## Environment Variables

```
VITE_API_URL=https://api.example.com
```
```

---

## 🎯 Xulosa

| Kategoriya | Best Practice |
|------------|---------------|
| Structure | Feature-based folders |
| Components | Single responsibility, typed props/emits |
| State | Right tool for the job |
| Performance | Lazy loading, computed, v-memo |
| Security | Sanitize, validate, protect |
| Code Style | ESLint + Prettier |

---

## 🔗 Keyingi Mavzu

[41-Kun: Final Project →](../07-final/41-final-project.md)
