# 📘 36-Kun: TypeScript Integration - Type-Safe Vue

## 🎯 Bugungi Maqsad

Bugun Vue.js da TypeScript ni to'liq o'rganamiz:
- TypeScript asoslari
- Vue + TypeScript setup
- Component typing
- Props, Emits, Slots typing
- Composables typing
- Pinia bilan TypeScript

---

## 🤔 TypeScript Nima va Nima Uchun Kerak?

### JavaScript Muammosi

```javascript
// JavaScript - xato faqat RUNTIME da topiladi
function greet(user) {
  return user.name.toUpperCase()
}

greet({ name: 'Ali' })  // ✅ Ishlaydi
greet({ nama: 'Ali' })  // ❌ Runtime error: Cannot read property 'toUpperCase' of undefined
greet(null)             // ❌ Runtime error
greet()                 // ❌ Runtime error
```

### TypeScript Yechimi

```typescript
// TypeScript - xato COMPILE vaqtida topiladi
interface User {
  name: string
  email: string
}

function greet(user: User): string {
  return user.name.toUpperCase()
}

greet({ name: 'Ali', email: 'ali@test.com' })  // ✅ Ishlaydi
greet({ nama: 'Ali' })  // ❌ Compile error: Property 'name' is missing
greet(null)             // ❌ Compile error: Argument cannot be null
greet()                 // ❌ Compile error: Expected 1 argument
```

### TypeScript Afzalliklari

1. **Xatolarni erta topish** - Runtime emas, compile vaqtida
2. **Autocomplete** - IDE yaxshi taklif beradi
3. **Refactoring** - Xavfsiz kod o'zgartirish
4. **Documentation** - Type lar hujjat vazifasini bajaradi
5. **Team work** - Katta jamoalarda muhim

---

## 🛠️ Vue + TypeScript Setup

### Yangi Loyiha

```bash
npm create vue@latest my-app

# Savollar:
# ✔ Add TypeScript? › Yes
# ✔ Add JSX Support? › No
# ✔ Add Vue Router? › Yes
# ✔ Add Pinia? › Yes
# ✔ Add Vitest? › Yes
# ✔ Add ESLint? › Yes
# ✔ Add Prettier? › Yes
```

### Mavjud Loyihaga Qo'shish

```bash
npm install -D typescript vue-tsc @vue/tsconfig
```

```json
// tsconfig.json
{
  "extends": "@vue/tsconfig/tsconfig.dom.json",
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": [
    "src/**/*.ts",
    "src/**/*.tsx",
    "src/**/*.vue"
  ],
  "exclude": ["node_modules"]
}
```

### Vite Config

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import { fileURLToPath, URL } from 'node:url'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url))
    }
  }
})
```

---

## 📝 Asosiy TypeScript Tushunchalari

### Primitive Types

```typescript
// String
const name: string = 'Ali'

// Number
const age: number = 25
const price: number = 99.99

// Boolean
const isActive: boolean = true

// Array
const numbers: number[] = [1, 2, 3]
const names: Array<string> = ['Ali', 'Vali']

// Tuple (fixed length array)
const tuple: [string, number] = ['Ali', 25]

// Any (har qanday tur - ISHLATMANG!)
const anything: any = 'hello'

// Unknown (xavfsiz any)
const unknown: unknown = 'hello'
if (typeof unknown === 'string') {
  console.log(unknown.toUpperCase())
}

// Void (hech narsa qaytarmaydi)
function log(message: string): void {
  console.log(message)
}

// Null va Undefined
const nullable: string | null = null
const optional: string | undefined = undefined
```

### Interface va Type

```typescript
// Interface - obyekt strukturasi
interface User {
  id: number
  name: string
  email: string
  age?: number  // Optional
  readonly createdAt: Date  // O'zgartirib bo'lmaydi
}

// Type alias
type ID = number | string

type Status = 'pending' | 'active' | 'inactive'  // Union type

type Point = {
  x: number
  y: number
}

// Interface extends
interface Admin extends User {
  role: 'admin' | 'super-admin'
  permissions: string[]
}

// Type intersection
type AdminUser = User & {
  role: string
  permissions: string[]
}
```

### Generics

```typescript
// Generic function
function identity<T>(value: T): T {
  return value
}

identity<string>('hello')  // T = string
identity<number>(42)       // T = number
identity(true)             // T = boolean (inferred)

// Generic interface
interface ApiResponse<T> {
  data: T
  status: number
  message: string
}

const userResponse: ApiResponse<User> = {
  data: { id: 1, name: 'Ali', email: 'ali@test.com' },
  status: 200,
  message: 'Success'
}

// Generic with constraints
interface HasId {
  id: number
}

function findById<T extends HasId>(items: T[], id: number): T | undefined {
  return items.find(item => item.id === id)
}
```


---

## 🧩 Vue Component Typing

### Script Setup bilan

```vue
<!-- src/components/UserCard.vue -->
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

// Interface
interface User {
  id: number
  name: string
  email: string
  avatar?: string
}

// Typed refs
const user = ref<User | null>(null)
const isLoading = ref<boolean>(false)
const error = ref<string | null>(null)

// Typed computed
const initials = computed<string>(() => {
  if (!user.value) return ''
  return user.value.name
    .split(' ')
    .map(n => n[0])
    .join('')
    .toUpperCase()
})

// Typed function
async function fetchUser(id: number): Promise<void> {
  isLoading.value = true
  error.value = null
  
  try {
    const response = await fetch(`/api/users/${id}`)
    if (!response.ok) throw new Error('User not found')
    user.value = await response.json()
  } catch (e) {
    error.value = (e as Error).message
  } finally {
    isLoading.value = false
  }
}

// Lifecycle
onMounted(() => {
  fetchUser(1)
})
</script>

<template>
  <div class="user-card">
    <div v-if="isLoading">Loading...</div>
    <div v-else-if="error">{{ error }}</div>
    <div v-else-if="user">
      <div class="avatar">{{ initials }}</div>
      <h3>{{ user.name }}</h3>
      <p>{{ user.email }}</p>
    </div>
  </div>
</template>
```

---

## 🏷️ Props Typing

### Type-based Declaration (Tavsiya)

```vue
<script setup lang="ts">
// Interface
interface Props {
  // Required props
  title: string
  count: number
  
  // Optional props
  subtitle?: string
  disabled?: boolean
  
  // Complex types
  items: string[]
  user: {
    id: number
    name: string
  }
  
  // Union types
  variant: 'primary' | 'secondary' | 'danger'
  size: 'sm' | 'md' | 'lg'
  
  // Function props
  onClick?: (event: MouseEvent) => void
  formatter?: (value: number) => string
}

// defineProps bilan type
const props = defineProps<Props>()

// Default values bilan
const props = withDefaults(defineProps<Props>(), {
  subtitle: '',
  disabled: false,
  items: () => [],
  variant: 'primary',
  size: 'md'
})

// Props ishlatish
console.log(props.title)
console.log(props.user.name)
</script>
```

### Runtime Declaration (Alternativ)

```vue
<script setup lang="ts">
import type { PropType } from 'vue'

interface User {
  id: number
  name: string
}

const props = defineProps({
  // Oddiy type
  title: {
    type: String,
    required: true
  },
  
  // Number with default
  count: {
    type: Number,
    default: 0
  },
  
  // Object type
  user: {
    type: Object as PropType<User>,
    required: true
  },
  
  // Array type
  items: {
    type: Array as PropType<string[]>,
    default: () => []
  },
  
  // Union type
  variant: {
    type: String as PropType<'primary' | 'secondary'>,
    default: 'primary',
    validator: (value: string) => ['primary', 'secondary'].includes(value)
  },
  
  // Function type
  formatter: {
    type: Function as PropType<(value: number) => string>,
    default: (value: number) => value.toString()
  }
})
</script>
```

---

## 📤 Emits Typing

```vue
<script setup lang="ts">
// Interface for emit payloads
interface FormData {
  name: string
  email: string
}

// Type-based emits
const emit = defineEmits<{
  // Event with no payload
  (e: 'close'): void
  
  // Event with single payload
  (e: 'update', value: string): void
  
  // Event with multiple payloads
  (e: 'change', id: number, value: string): void
  
  // Event with object payload
  (e: 'submit', data: FormData): void
  
  // v-model event
  (e: 'update:modelValue', value: string): void
}>()

// Vue 3.3+ qisqa sintaksis
const emit = defineEmits<{
  close: []
  update: [value: string]
  change: [id: number, value: string]
  submit: [data: FormData]
  'update:modelValue': [value: string]
}>()

// Emit ishlatish
function handleClose() {
  emit('close')
}

function handleUpdate(newValue: string) {
  emit('update', newValue)
}

function handleSubmit() {
  emit('submit', { name: 'Ali', email: 'ali@test.com' })
}
</script>
```

---

## 🎰 Slots Typing

```vue
<!-- src/components/DataTable.vue -->
<script setup lang="ts" generic="T">
// Generic component
interface Props {
  items: T[]
  loading?: boolean
}

const props = defineProps<Props>()

// Slots typing
defineSlots<{
  // Default slot
  default(props: { item: T; index: number }): any
  
  // Named slots
  header(): any
  footer(): any
  
  // Empty state slot
  empty(): any
  
  // Loading slot
  loading(): any
}>()
</script>

<template>
  <div class="data-table">
    <div class="table-header">
      <slot name="header" />
    </div>
    
    <div v-if="loading" class="loading">
      <slot name="loading">
        Loading...
      </slot>
    </div>
    
    <div v-else-if="items.length === 0" class="empty">
      <slot name="empty">
        No data
      </slot>
    </div>
    
    <div v-else class="table-body">
      <div v-for="(item, index) in items" :key="index" class="table-row">
        <slot :item="item" :index="index" />
      </div>
    </div>
    
    <div class="table-footer">
      <slot name="footer" />
    </div>
  </div>
</template>
```

### Ishlatish

```vue
<script setup lang="ts">
interface User {
  id: number
  name: string
  email: string
}

const users: User[] = [
  { id: 1, name: 'Ali', email: 'ali@test.com' },
  { id: 2, name: 'Vali', email: 'vali@test.com' }
]
</script>

<template>
  <DataTable :items="users">
    <template #header>
      <h2>Users</h2>
    </template>
    
    <!-- item va index typed! -->
    <template #default="{ item, index }">
      <span>{{ index + 1 }}. {{ item.name }} - {{ item.email }}</span>
    </template>
    
    <template #empty>
      <p>No users found</p>
    </template>
  </DataTable>
</template>
```

---

## 🔄 Composables Typing

```typescript
// src/composables/useCounter.ts
import { ref, computed, type Ref, type ComputedRef } from 'vue'

// Return type interface
interface UseCounterReturn {
  count: Ref<number>
  doubled: ComputedRef<number>
  increment: () => void
  decrement: () => void
  reset: () => void
  set: (value: number) => void
}

// Options interface
interface UseCounterOptions {
  min?: number
  max?: number
  step?: number
}

export function useCounter(
  initialValue: number = 0,
  options: UseCounterOptions = {}
): UseCounterReturn {
  const { min = -Infinity, max = Infinity, step = 1 } = options
  
  const count = ref<number>(initialValue)
  
  const doubled = computed<number>(() => count.value * 2)
  
  function increment(): void {
    if (count.value + step <= max) {
      count.value += step
    }
  }
  
  function decrement(): void {
    if (count.value - step >= min) {
      count.value -= step
    }
  }
  
  function reset(): void {
    count.value = initialValue
  }
  
  function set(value: number): void {
    if (value >= min && value <= max) {
      count.value = value
    }
  }
  
  return {
    count,
    doubled,
    increment,
    decrement,
    reset,
    set
  }
}
```

### Generic Composable

```typescript
// src/composables/useFetch.ts
import { ref, type Ref } from 'vue'

interface UseFetchReturn<T> {
  data: Ref<T | null>
  error: Ref<string | null>
  isLoading: Ref<boolean>
  execute: () => Promise<void>
}

interface UseFetchOptions {
  immediate?: boolean
  onSuccess?: (data: any) => void
  onError?: (error: Error) => void
}

export function useFetch<T>(
  url: string | Ref<string>,
  options: UseFetchOptions = {}
): UseFetchReturn<T> {
  const { immediate = true, onSuccess, onError } = options
  
  const data = ref<T | null>(null) as Ref<T | null>
  const error = ref<string | null>(null)
  const isLoading = ref<boolean>(false)
  
  async function execute(): Promise<void> {
    isLoading.value = true
    error.value = null
    
    try {
      const urlValue = typeof url === 'string' ? url : url.value
      const response = await fetch(urlValue)
      
      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`)
      }
      
      const result = await response.json()
      data.value = result
      onSuccess?.(result)
    } catch (e) {
      const err = e as Error
      error.value = err.message
      onError?.(err)
    } finally {
      isLoading.value = false
    }
  }
  
  if (immediate) {
    execute()
  }
  
  return {
    data,
    error,
    isLoading,
    execute
  }
}

// Ishlatish
interface User {
  id: number
  name: string
}

const { data: users, isLoading } = useFetch<User[]>('/api/users')
// users.value type: User[] | null
```


---

## 🗃️ Pinia bilan TypeScript

```typescript
// src/stores/user.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import type { Ref, ComputedRef } from 'vue'

// Types
interface User {
  id: number
  name: string
  email: string
  role: 'user' | 'admin'
}

interface LoginCredentials {
  email: string
  password: string
}

interface AuthState {
  user: User | null
  token: string | null
  isLoading: boolean
  error: string | null
}

// Store
export const useUserStore = defineStore('user', () => {
  // State
  const user: Ref<User | null> = ref(null)
  const token: Ref<string | null> = ref(null)
  const isLoading: Ref<boolean> = ref(false)
  const error: Ref<string | null> = ref(null)
  
  // Getters
  const isAuthenticated: ComputedRef<boolean> = computed(() => {
    return !!token.value && !!user.value
  })
  
  const isAdmin: ComputedRef<boolean> = computed(() => {
    return user.value?.role === 'admin'
  })
  
  const fullName: ComputedRef<string> = computed(() => {
    return user.value?.name ?? 'Guest'
  })
  
  // Actions
  async function login(credentials: LoginCredentials): Promise<void> {
    isLoading.value = true
    error.value = null
    
    try {
      const response = await fetch('/api/auth/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(credentials)
      })
      
      if (!response.ok) {
        throw new Error('Login failed')
      }
      
      const data = await response.json()
      user.value = data.user
      token.value = data.token
    } catch (e) {
      error.value = (e as Error).message
      throw e
    } finally {
      isLoading.value = false
    }
  }
  
  function logout(): void {
    user.value = null
    token.value = null
  }
  
  async function updateProfile(updates: Partial<User>): Promise<void> {
    if (!user.value) return
    
    const response = await fetch('/api/auth/profile', {
      method: 'PUT',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${token.value}`
      },
      body: JSON.stringify(updates)
    })
    
    if (response.ok) {
      const updatedUser = await response.json()
      user.value = updatedUser
    }
  }
  
  return {
    // State
    user,
    token,
    isLoading,
    error,
    // Getters
    isAuthenticated,
    isAdmin,
    fullName,
    // Actions
    login,
    logout,
    updateProfile
  }
})

// Store type export (component da ishlatish uchun)
export type UserStore = ReturnType<typeof useUserStore>
```

### Component da Ishlatish

```vue
<script setup lang="ts">
import { storeToRefs } from 'pinia'
import { useUserStore } from '@/stores/user'

const userStore = useUserStore()

// Reactive refs (typed automatically)
const { user, isAuthenticated, isLoading, error } = storeToRefs(userStore)

// Actions (no storeToRefs needed)
const { login, logout } = userStore

async function handleLogin() {
  try {
    await login({
      email: 'test@example.com',
      password: 'password123'
    })
  } catch (e) {
    console.error('Login failed')
  }
}
</script>
```

---

## 🛤️ Vue Router bilan TypeScript

```typescript
// src/router/index.ts
import { createRouter, createWebHistory, type RouteRecordRaw } from 'vue-router'

// Route meta typing
declare module 'vue-router' {
  interface RouteMeta {
    requiresAuth?: boolean
    requiredRole?: 'user' | 'admin'
    title?: string
  }
}

const routes: RouteRecordRaw[] = [
  {
    path: '/',
    name: 'home',
    component: () => import('@/views/HomeView.vue'),
    meta: {
      title: 'Home'
    }
  },
  {
    path: '/dashboard',
    name: 'dashboard',
    component: () => import('@/views/DashboardView.vue'),
    meta: {
      requiresAuth: true,
      title: 'Dashboard'
    }
  },
  {
    path: '/admin',
    name: 'admin',
    component: () => import('@/views/AdminView.vue'),
    meta: {
      requiresAuth: true,
      requiredRole: 'admin',
      title: 'Admin Panel'
    }
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

// Typed navigation guard
router.beforeEach((to, from, next) => {
  // to.meta is now typed!
  if (to.meta.requiresAuth) {
    // Auth check
  }
  
  if (to.meta.requiredRole === 'admin') {
    // Role check
  }
  
  next()
})

export default router
```

---

## 📁 Types Folder Structure

```
src/
├── types/
│   ├── index.ts        # Re-export all types
│   ├── user.ts         # User related types
│   ├── product.ts      # Product related types
│   ├── api.ts          # API response types
│   └── common.ts       # Common/shared types
```

```typescript
// src/types/user.ts
export interface User {
  id: number
  name: string
  email: string
  avatar?: string
  role: UserRole
  createdAt: string
  updatedAt: string
}

export type UserRole = 'user' | 'admin' | 'moderator'

export interface CreateUserDTO {
  name: string
  email: string
  password: string
  role?: UserRole
}

export interface UpdateUserDTO {
  name?: string
  email?: string
  avatar?: string
}

// src/types/api.ts
export interface ApiResponse<T> {
  data: T
  message: string
  status: number
}

export interface PaginatedResponse<T> {
  data: T[]
  meta: {
    total: number
    page: number
    perPage: number
    lastPage: number
  }
}

export interface ApiError {
  message: string
  errors?: Record<string, string[]>
  status: number
}

// src/types/index.ts
export * from './user'
export * from './product'
export * from './api'
export * from './common'
```

---

## 🎯 Xulosa

| Tushuncha | Sintaksis |
|-----------|-----------|
| ref typing | `ref<Type>(value)` |
| Props | `defineProps<Props>()` |
| Emits | `defineEmits<{...}>()` |
| Slots | `defineSlots<{...}>()` |
| Computed | `computed<Type>(() => ...)` |
| Composable | `function useSomething(): ReturnType` |
| Generic | `<T>`, `<T extends Base>` |

---

## 🔗 Keyingi Mavzu

[37-Kun: Unit Testing →](./37-testing-unit.md)
