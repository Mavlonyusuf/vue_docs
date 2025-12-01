# 📘 16-Kun: Loyiha - Professional Composables Library

> **Maqsad:** Qayta ishlatilishi mumkin composable funksiyalar kutubxonasi yaratish - VueUse uslubida
> **Vaqt:** 4-5 soat
> **Darajasi:** O'rta-Yuqori

---

## 📋 Mundarija

1. [Composables Nima?](#-1-composables-nima)
2. [Composable Yaratish Qoidalari](#-2-composable-yaratish-qoidalari)
3. [State Composables](#-3-state-composables)
4. [Browser Composables](#-4-browser-composables)
5. [Utility Composables](#-5-utility-composables)
6. [Async Composables](#-6-async-composables)
7. [Form Composables](#-7-form-composables)
8. [Testing Composables](#-8-testing-composables)
9. [Amaliy Loyiha](#-9-amaliy-loyiha)

---

## 🎯 1. Composables Nima?

### Hayotiy Misol

Tasavvur qiling, siz oshxonada ishlaysiz. Har kuni bir xil vazifalarni bajarasiz:
- Sabzavotlarni yuvish
- Piyozni to'g'rash
- Sousni tayyorlash

Bu vazifalarni har safar qaytadan o'ylab topmasdan, **tayyor retseptlar** ishlatasz.

**Composable** - bu Vue uchun "tayyor retsept". Bir marta yozasiz, istalgan joyda ishlatasz!

### Composable vs Oddiy Funksiya

```typescript
// ❌ Oddiy funksiya - reactive emas
function getCount() {
  let count = 0
  return count
}

// ✅ Composable - reactive!
function useCounter() {
  const count = ref(0)
  
  function increment() {
    count.value++
  }
  
  return { count, increment }
}
```

### Composable Afzalliklari

```
1. ♻️ Qayta ishlatish - bir marta yozib, ko'p joyda ishlatish
2. 🧪 Test qilish oson - alohida test yozish mumkin
3. 📦 Modular - kodni mantiqiy bloklarga ajratish
4. 🔄 Reactive - Vue reactivity bilan ishlaydi
5. 🎯 Type-safe - TypeScript bilan yaxshi ishlaydi
```

---

## 📏 2. Composable Yaratish Qoidalari

### Nomlash Qoidalari

```typescript
// ✅ TO'G'RI - "use" prefiksi bilan
function useCounter() { }
function useFetch() { }
function useLocalStorage() { }
function useMousePosition() { }

// ❌ XATO - "use" prefiksi yo'q
function counter() { }
function fetchData() { }
function storage() { }
```

### Struktura

```typescript
// Ideal composable strukturasi
import { ref, computed, onMounted, onUnmounted } from 'vue'

export function useExample(initialValue: string, options?: Options) {
  // 1. State (ref, reactive)
  const state = ref(initialValue)
  const isLoading = ref(false)
  const error = ref<Error | null>(null)
  
  // 2. Computed
  const isEmpty = computed(() => state.value === '')
  const length = computed(() => state.value.length)
  
  // 3. Methods
  function update(newValue: string) {
    state.value = newValue
  }
  
  function reset() {
    state.value = initialValue
  }
  
  // 4. Lifecycle
  onMounted(() => {
    // Setup
  })
  
  onUnmounted(() => {
    // Cleanup
  })
  
  // 5. Return
  return {
    // State
    state,
    isLoading,
    error,
    
    // Computed
    isEmpty,
    length,
    
    // Methods
    update,
    reset,
  }
}
```

### TypeScript Types

```typescript
// types.ts
export interface UseCounterOptions {
  min?: number
  max?: number
  step?: number
}

export interface UseCounterReturn {
  count: Ref<number>
  isMin: ComputedRef<boolean>
  isMax: ComputedRef<boolean>
  increment: () => void
  decrement: () => void
  reset: () => void
  set: (value: number) => void
}
```

---

## 🔢 3. State Composables

### useCounter - Counter Logikasi

```typescript
// composables/useCounter.ts
import { ref, computed, type Ref, type ComputedRef } from 'vue'

export interface UseCounterOptions {
  min?: number
  max?: number
  step?: number
}

export interface UseCounterReturn {
  count: Ref<number>
  isMin: ComputedRef<boolean>
  isMax: ComputedRef<boolean>
  increment: () => void
  decrement: () => void
  reset: () => void
  set: (value: number) => void
}

export function useCounter(
  initialValue = 0,
  options: UseCounterOptions = {}
): UseCounterReturn {
  const { min = -Infinity, max = Infinity, step = 1 } = options
  
  // State
  const count = ref(initialValue)
  
  // Computed
  const isMin = computed(() => count.value <= min)
  const isMax = computed(() => count.value >= max)
  
  // Methods
  function increment() {
    const newValue = count.value + step
    if (newValue <= max) {
      count.value = newValue
    }
  }
  
  function decrement() {
    const newValue = count.value - step
    if (newValue >= min) {
      count.value = newValue
    }
  }
  
  function reset() {
    count.value = initialValue
  }
  
  function set(value: number) {
    count.value = Math.min(Math.max(value, min), max)
  }
  
  return {
    count,
    isMin,
    isMax,
    increment,
    decrement,
    reset,
    set,
  }
}
```

### useCounter Ishlatish

```vue
<script setup lang="ts">
import { useCounter } from '@/composables/useCounter'

// Oddiy counter
const { count, increment, decrement, reset } = useCounter(0)

// Options bilan
const quantity = useCounter(1, { min: 1, max: 10, step: 1 })

// Narx counter (step: 1000)
const price = useCounter(10000, { min: 0, step: 1000 })
</script>

<template>
  <div class="space-y-8">
    <!-- Oddiy Counter -->
    <div class="flex items-center gap-4">
      <button @click="decrement">-</button>
      <span class="text-2xl font-bold">{{ count }}</span>
      <button @click="increment">+</button>
      <button @click="reset">Reset</button>
    </div>
    
    <!-- Quantity Selector -->
    <div class="flex items-center gap-4">
      <button 
        @click="quantity.decrement" 
        :disabled="quantity.isMin.value"
      >
        -
      </button>
      <span>{{ quantity.count.value }}</span>
      <button 
        @click="quantity.increment"
        :disabled="quantity.isMax.value"
      >
        +
      </button>
    </div>
    
    <!-- Price Input -->
    <div>
      <p>Narx: {{ price.count.value.toLocaleString() }} so'm</p>
      <input 
        type="range" 
        :value="price.count.value"
        @input="price.set(+($event.target as HTMLInputElement).value)"
        min="0"
        max="100000"
        step="1000"
      />
    </div>
  </div>
</template>
```

### useToggle - Boolean State

```typescript
// composables/useToggle.ts
import { ref, type Ref } from 'vue'

export interface UseToggleReturn {
  state: Ref<boolean>
  toggle: () => void
  setTrue: () => void
  setFalse: () => void
  set: (value: boolean) => void
}

export function useToggle(initialValue = false): UseToggleReturn {
  const state = ref(initialValue)
  
  function toggle() {
    state.value = !state.value
  }
  
  function setTrue() {
    state.value = true
  }
  
  function setFalse() {
    state.value = false
  }
  
  function set(value: boolean) {
    state.value = value
  }
  
  return {
    state,
    toggle,
    setTrue,
    setFalse,
    set,
  }
}
```

### useLocalStorage - Persistent State

```typescript
// composables/useLocalStorage.ts
import { ref, watch, type Ref } from 'vue'

export interface UseLocalStorageOptions<T> {
  serializer?: {
    read: (raw: string) => T
    write: (value: T) => string
  }
}

export function useLocalStorage<T>(
  key: string,
  initialValue: T,
  options: UseLocalStorageOptions<T> = {}
): Ref<T> {
  const {
    serializer = {
      read: JSON.parse,
      write: JSON.stringify,
    },
  } = options
  
  // Read from localStorage
  function read(): T {
    try {
      const raw = localStorage.getItem(key)
      if (raw === null) return initialValue
      return serializer.read(raw)
    } catch (error) {
      console.warn(`Error reading localStorage key "${key}":`, error)
      return initialValue
    }
  }
  
  // Write to localStorage
  function write(value: T) {
    try {
      if (value === null || value === undefined) {
        localStorage.removeItem(key)
      } else {
        localStorage.setItem(key, serializer.write(value))
      }
    } catch (error) {
      console.warn(`Error writing localStorage key "${key}":`, error)
    }
  }
  
  // Create reactive ref
  const state = ref(read()) as Ref<T>
  
  // Watch for changes
  watch(
    state,
    (newValue) => {
      write(newValue)
    },
    { deep: true }
  )
  
  // Listen for storage events (other tabs)
  window.addEventListener('storage', (event) => {
    if (event.key === key) {
      state.value = event.newValue ? serializer.read(event.newValue) : initialValue
    }
  })
  
  return state
}
```

### useLocalStorage Ishlatish

```vue
<script setup lang="ts">
import { useLocalStorage } from '@/composables/useLocalStorage'

// Oddiy qiymat
const username = useLocalStorage('username', '')

// Obyekt
const settings = useLocalStorage('settings', {
  theme: 'light',
  language: 'uz',
  notifications: true,
})

// Array
const favorites = useLocalStorage<string[]>('favorites', [])

function addFavorite(id: string) {
  if (!favorites.value.includes(id)) {
    favorites.value.push(id)
  }
}

function removeFavorite(id: string) {
  favorites.value = favorites.value.filter(f => f !== id)
}
</script>

<template>
  <div class="space-y-6">
    <!-- Username -->
    <div>
      <label>Username:</label>
      <input v-model="username" />
      <p>Saqlangan: {{ username }}</p>
    </div>
    
    <!-- Settings -->
    <div>
      <h3>Sozlamalar</h3>
      <select v-model="settings.theme">
        <option value="light">Yorug'</option>
        <option value="dark">Qorong'u</option>
      </select>
      <label>
        <input type="checkbox" v-model="settings.notifications" />
        Bildirishnomalar
      </label>
    </div>
    
    <!-- Favorites -->
    <div>
      <h3>Sevimlilar ({{ favorites.length }})</h3>
      <button @click="addFavorite('item-' + Date.now())">Qo'shish</button>
      <ul>
        <li v-for="fav in favorites" :key="fav">
          {{ fav }}
          <button @click="removeFavorite(fav)">O'chirish</button>
        </li>
      </ul>
    </div>
  </div>
</template>
```

---

## 🌐 4. Browser Composables

### useWindowSize - Oyna O'lchami

```typescript
// composables/useWindowSize.ts
import { ref, onMounted, onUnmounted, type Ref } from 'vue'

export interface UseWindowSizeReturn {
  width: Ref<number>
  height: Ref<number>
  isMobile: Ref<boolean>
  isTablet: Ref<boolean>
  isDesktop: Ref<boolean>
}

export function useWindowSize(): UseWindowSizeReturn {
  const width = ref(window.innerWidth)
  const height = ref(window.innerHeight)
  
  const isMobile = ref(width.value < 768)
  const isTablet = ref(width.value >= 768 && width.value < 1024)
  const isDesktop = ref(width.value >= 1024)
  
  function update() {
    width.value = window.innerWidth
    height.value = window.innerHeight
    
    isMobile.value = width.value < 768
    isTablet.value = width.value >= 768 && width.value < 1024
    isDesktop.value = width.value >= 1024
  }
  
  onMounted(() => {
    window.addEventListener('resize', update)
  })
  
  onUnmounted(() => {
    window.removeEventListener('resize', update)
  })
  
  return {
    width,
    height,
    isMobile,
    isTablet,
    isDesktop,
  }
}
```

### useMouse - Mouse Pozitsiyasi

```typescript
// composables/useMouse.ts
import { ref, onMounted, onUnmounted, type Ref } from 'vue'

export interface UseMouseReturn {
  x: Ref<number>
  y: Ref<number>
  sourceType: Ref<'mouse' | 'touch' | null>
}

export interface UseMouseOptions {
  touch?: boolean
  resetOnTouchEnds?: boolean
  initialValue?: { x: number; y: number }
}

export function useMouse(options: UseMouseOptions = {}): UseMouseReturn {
  const {
    touch = true,
    resetOnTouchEnds = false,
    initialValue = { x: 0, y: 0 },
  } = options
  
  const x = ref(initialValue.x)
  const y = ref(initialValue.y)
  const sourceType = ref<'mouse' | 'touch' | null>(null)
  
  function handleMouseMove(event: MouseEvent) {
    x.value = event.clientX
    y.value = event.clientY
    sourceType.value = 'mouse'
  }
  
  function handleTouchMove(event: TouchEvent) {
    if (event.touches.length > 0) {
      x.value = event.touches[0].clientX
      y.value = event.touches[0].clientY
      sourceType.value = 'touch'
    }
  }
  
  function handleTouchEnd() {
    if (resetOnTouchEnds) {
      x.value = initialValue.x
      y.value = initialValue.y
    }
    sourceType.value = null
  }
  
  onMounted(() => {
    window.addEventListener('mousemove', handleMouseMove)
    
    if (touch) {
      window.addEventListener('touchmove', handleTouchMove)
      window.addEventListener('touchend', handleTouchEnd)
    }
  })
  
  onUnmounted(() => {
    window.removeEventListener('mousemove', handleMouseMove)
    
    if (touch) {
      window.removeEventListener('touchmove', handleTouchMove)
      window.removeEventListener('touchend', handleTouchEnd)
    }
  })
  
  return { x, y, sourceType }
}
```

### useOnClickOutside - Tashqariga Bosish

```typescript
// composables/useOnClickOutside.ts
import { onMounted, onUnmounted, type Ref } from 'vue'

export function useOnClickOutside(
  target: Ref<HTMLElement | null>,
  handler: (event: MouseEvent | TouchEvent) => void
) {
  function listener(event: MouseEvent | TouchEvent) {
    const el = target.value
    if (!el) return
    
    // Click element ichida bo'lsa, hech narsa qilmaymiz
    if (el === event.target || el.contains(event.target as Node)) {
      return
    }
    
    handler(event)
  }
  
  onMounted(() => {
    document.addEventListener('mousedown', listener)
    document.addEventListener('touchstart', listener)
  })
  
  onUnmounted(() => {
    document.removeEventListener('mousedown', listener)
    document.removeEventListener('touchstart', listener)
  })
}
```

### useOnClickOutside Ishlatish

```vue
<script setup lang="ts">
import { ref } from 'vue'
import { useOnClickOutside } from '@/composables/useOnClickOutside'

const dropdownRef = ref<HTMLElement | null>(null)
const isOpen = ref(false)

useOnClickOutside(dropdownRef, () => {
  isOpen.value = false
})
</script>

<template>
  <div ref="dropdownRef" class="dropdown">
    <button @click="isOpen = !isOpen">
      Menu {{ isOpen ? '▲' : '▼' }}
    </button>
    
    <div v-if="isOpen" class="dropdown-menu">
      <a href="#">Link 1</a>
      <a href="#">Link 2</a>
      <a href="#">Link 3</a>
    </div>
  </div>
</template>
```

---

## ⚡ 5. Utility Composables

### useDebounce - Debounced Value

```typescript
// composables/useDebounce.ts
import { ref, watch, type Ref } from 'vue'

export function useDebounce<T>(value: Ref<T>, delay = 300): Ref<T> {
  const debouncedValue = ref(value.value) as Ref<T>
  let timeout: ReturnType<typeof setTimeout>
  
  watch(value, (newValue) => {
    clearTimeout(timeout)
    timeout = setTimeout(() => {
      debouncedValue.value = newValue
    }, delay)
  })
  
  return debouncedValue
}

// Funksiya versiyasi
export function useDebounceFn<T extends (...args: any[]) => any>(
  fn: T,
  delay = 300
): T {
  let timeout: ReturnType<typeof setTimeout>
  
  return ((...args: Parameters<T>) => {
    clearTimeout(timeout)
    timeout = setTimeout(() => {
      fn(...args)
    }, delay)
  }) as T
}
```

### useThrottle - Throttled Value

```typescript
// composables/useThrottle.ts
import { ref, watch, type Ref } from 'vue'

export function useThrottle<T>(value: Ref<T>, delay = 300): Ref<T> {
  const throttledValue = ref(value.value) as Ref<T>
  let lastRan = 0
  let timeout: ReturnType<typeof setTimeout> | null = null
  
  watch(value, (newValue) => {
    const now = Date.now()
    
    if (now - lastRan >= delay) {
      throttledValue.value = newValue
      lastRan = now
    } else {
      if (timeout) clearTimeout(timeout)
      
      timeout = setTimeout(() => {
        throttledValue.value = newValue
        lastRan = Date.now()
      }, delay - (now - lastRan))
    }
  })
  
  return throttledValue
}
```

### useClipboard - Clipboard API

```typescript
// composables/useClipboard.ts
import { ref, type Ref } from 'vue'

export interface UseClipboardReturn {
  text: Ref<string>
  copied: Ref<boolean>
  isSupported: Ref<boolean>
  copy: (text: string) => Promise<void>
}

export function useClipboard(options: { timeout?: number } = {}): UseClipboardReturn {
  const { timeout = 1500 } = options
  
  const text = ref('')
  const copied = ref(false)
  const isSupported = ref(!!navigator?.clipboard)
  
  async function copy(value: string) {
    if (!isSupported.value) {
      console.warn('Clipboard API is not supported')
      return
    }
    
    try {
      await navigator.clipboard.writeText(value)
      text.value = value
      copied.value = true
      
      setTimeout(() => {
        copied.value = false
      }, timeout)
    } catch (error) {
      console.error('Failed to copy:', error)
      throw error
    }
  }
  
  return {
    text,
    copied,
    isSupported,
    copy,
  }
}
```

### useClipboard Ishlatish

```vue
<script setup lang="ts">
import { ref } from 'vue'
import { useClipboard } from '@/composables/useClipboard'
import { Check, Copy } from 'lucide-vue-next'

const { copied, copy } = useClipboard()

const code = ref('npm install vue@latest')
const apiKey = ref('sk-1234567890abcdef')
</script>

<template>
  <div class="space-y-4">
    <!-- Code Block -->
    <div class="flex items-center gap-2 bg-muted p-4 rounded-lg">
      <code class="flex-1">{{ code }}</code>
      <button @click="copy(code)" class="p-2 hover:bg-background rounded">
        <Check v-if="copied" class="h-4 w-4 text-green-500" />
        <Copy v-else class="h-4 w-4" />
      </button>
    </div>
    
    <!-- API Key -->
    <div class="flex items-center gap-2">
      <span>API Key:</span>
      <code>{{ apiKey.slice(0, 7) }}...{{ apiKey.slice(-4) }}</code>
      <button @click="copy(apiKey)">
        {{ copied ? '✓ Nusxalandi' : 'Nusxalash' }}
      </button>
    </div>
  </div>
</template>
```

---

## 🔄 6. Async Composables

### useFetch - API Calls

```typescript
// composables/useFetch.ts
import { ref, shallowRef, computed, watch, toValue, type Ref, type MaybeRefOrGetter } from 'vue'

export interface UseFetchOptions<T> {
  immediate?: boolean
  refetch?: boolean
  initialData?: T
  timeout?: number
  onSuccess?: (data: T) => void
  onError?: (error: Error) => void
  beforeFetch?: (ctx: { url: string; options: RequestInit }) => void
  afterFetch?: (ctx: { data: T; response: Response }) => T
}

export interface UseFetchReturn<T> {
  data: Ref<T | null>
  error: Ref<Error | null>
  isLoading: Ref<boolean>
  isFinished: Ref<boolean>
  statusCode: Ref<number | null>
  response: Ref<Response | null>
  execute: () => Promise<void>
  abort: () => void
  canAbort: Ref<boolean>
}

export function useFetch<T = any>(
  url: MaybeRefOrGetter<string>,
  fetchOptions: RequestInit = {},
  options: UseFetchOptions<T> = {}
): UseFetchReturn<T> {
  const {
    immediate = true,
    refetch = false,
    initialData = null,
    timeout = 0,
    onSuccess,
    onError,
    beforeFetch,
    afterFetch,
  } = options
  
  // State
  const data = shallowRef<T | null>(initialData)
  const error = ref<Error | null>(null)
  const isLoading = ref(false)
  const isFinished = ref(false)
  const statusCode = ref<number | null>(null)
  const response = shallowRef<Response | null>(null)
  
  // Abort controller
  let abortController: AbortController | null = null
  const canAbort = computed(() => isLoading.value && abortController !== null)
  
  function abort() {
    if (abortController) {
      abortController.abort()
      abortController = null
    }
  }
  
  async function execute() {
    // Abort previous request
    abort()
    
    // Reset state
    isLoading.value = true
    isFinished.value = false
    error.value = null
    statusCode.value = null
    
    // Create new abort controller
    abortController = new AbortController()
    
    // Timeout
    let timeoutId: ReturnType<typeof setTimeout> | null = null
    if (timeout > 0) {
      timeoutId = setTimeout(() => {
        abort()
        error.value = new Error('Request timeout')
      }, timeout)
    }
    
    try {
      const resolvedUrl = toValue(url)
      const requestOptions: RequestInit = {
        ...fetchOptions,
        signal: abortController.signal,
      }
      
      // Before fetch hook
      if (beforeFetch) {
        beforeFetch({ url: resolvedUrl, options: requestOptions })
      }
      
      // Fetch
      const res = await fetch(resolvedUrl, requestOptions)
      response.value = res
      statusCode.value = res.status
      
      if (!res.ok) {
        throw new Error(`HTTP error! status: ${res.status}`)
      }
      
      // Parse response
      let responseData = await res.json()
      
      // After fetch hook
      if (afterFetch) {
        responseData = afterFetch({ data: responseData, response: res })
      }
      
      data.value = responseData
      
      // Success callback
      if (onSuccess) {
        onSuccess(responseData)
      }
    } catch (e) {
      if ((e as Error).name === 'AbortError') {
        // Request was aborted, don't set error
        return
      }
      
      error.value = e as Error
      
      // Error callback
      if (onError) {
        onError(e as Error)
      }
    } finally {
      if (timeoutId) {
        clearTimeout(timeoutId)
      }
      isLoading.value = false
      isFinished.value = true
      abortController = null
    }
  }
  
  // Watch for URL changes
  if (refetch) {
    watch(() => toValue(url), () => {
      execute()
    })
  }
  
  // Immediate fetch
  if (immediate) {
    execute()
  }
  
  return {
    data,
    error,
    isLoading,
    isFinished,
    statusCode,
    response,
    execute,
    abort,
    canAbort,
  }
}
```

### useFetch Ishlatish

```vue
<script setup lang="ts">
import { ref, computed } from 'vue'
import { useFetch } from '@/composables/useFetch'

// Oddiy fetch
const { data: users, isLoading, error } = useFetch<User[]>(
  'https://jsonplaceholder.typicode.com/users'
)

// Dinamik URL
const userId = ref(1)
const userUrl = computed(() => 
  `https://jsonplaceholder.typicode.com/users/${userId.value}`
)

const { 
  data: user, 
  isLoading: userLoading,
  execute: refetchUser 
} = useFetch<User>(userUrl, {}, { refetch: true })

// POST request
const { execute: createUser, isLoading: creating } = useFetch(
  'https://jsonplaceholder.typicode.com/users',
  {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ name: 'New User' }),
  },
  {
    immediate: false,
    onSuccess: (data) => {
      console.log('User created:', data)
    },
  }
)

interface User {
  id: number
  name: string
  email: string
}
</script>

<template>
  <div class="space-y-8">
    <!-- Users List -->
    <div>
      <h2>Foydalanuvchilar</h2>
      <div v-if="isLoading">Yuklanmoqda...</div>
      <div v-else-if="error">Xato: {{ error.message }}</div>
      <ul v-else>
        <li v-for="user in users" :key="user.id">
          {{ user.name }} - {{ user.email }}
        </li>
      </ul>
    </div>
    
    <!-- Single User -->
    <div>
      <h2>Foydalanuvchi #{{ userId }}</h2>
      <select v-model="userId">
        <option v-for="i in 10" :key="i" :value="i">User {{ i }}</option>
      </select>
      <div v-if="userLoading">Yuklanmoqda...</div>
      <div v-else-if="user">
        <p>Ism: {{ user.name }}</p>
        <p>Email: {{ user.email }}</p>
      </div>
    </div>
    
    <!-- Create User -->
    <div>
      <button @click="createUser" :disabled="creating">
        {{ creating ? 'Yaratilmoqda...' : 'Yangi foydalanuvchi' }}
      </button>
    </div>
  </div>
</template>
```

### useAsyncState - Async Operations

```typescript
// composables/useAsyncState.ts
import { ref, shallowRef, type Ref } from 'vue'

export interface UseAsyncStateOptions<T> {
  immediate?: boolean
  resetOnExecute?: boolean
  onSuccess?: (data: T) => void
  onError?: (error: Error) => void
}

export interface UseAsyncStateReturn<T, P extends any[]> {
  state: Ref<T>
  isLoading: Ref<boolean>
  isReady: Ref<boolean>
  error: Ref<Error | null>
  execute: (...args: P) => Promise<T>
}

export function useAsyncState<T, P extends any[] = []>(
  promise: (...args: P) => Promise<T>,
  initialState: T,
  options: UseAsyncStateOptions<T> = {}
): UseAsyncStateReturn<T, P> {
  const {
    immediate = true,
    resetOnExecute = false,
    onSuccess,
    onError,
  } = options
  
  const state = shallowRef(initialState) as Ref<T>
  const isLoading = ref(false)
  const isReady = ref(false)
  const error = ref<Error | null>(null)
  
  async function execute(...args: P): Promise<T> {
    if (resetOnExecute) {
      state.value = initialState
    }
    
    isLoading.value = true
    error.value = null
    
    try {
      const result = await promise(...args)
      state.value = result
      isReady.value = true
      
      if (onSuccess) {
        onSuccess(result)
      }
      
      return result
    } catch (e) {
      error.value = e as Error
      
      if (onError) {
        onError(e as Error)
      }
      
      throw e
    } finally {
      isLoading.value = false
    }
  }
  
  if (immediate) {
    execute(...([] as unknown as P))
  }
  
  return {
    state,
    isLoading,
    isReady,
    error,
    execute,
  }
}
```

---

## 📝 7. Form Composables

### useForm - Form Management

```typescript
// composables/useForm.ts
import { reactive, ref, computed, type Ref } from 'vue'

export interface UseFormOptions<T extends Record<string, any>> {
  initialValues: T
  validate?: (values: T) => Partial<Record<keyof T, string>>
  onSubmit?: (values: T) => void | Promise<void>
}

export interface UseFormReturn<T extends Record<string, any>> {
  values: T
  errors: Partial<Record<keyof T, string>>
  touched: Partial<Record<keyof T, boolean>>
  isSubmitting: Ref<boolean>
  isValid: Ref<boolean>
  isDirty: Ref<boolean>
  handleChange: (field: keyof T, value: any) => void
  handleBlur: (field: keyof T) => void
  handleSubmit: (e?: Event) => Promise<void>
  reset: () => void
  setFieldValue: (field: keyof T, value: any) => void
  setFieldError: (field: keyof T, error: string) => void
  validateField: (field: keyof T) => void
  validateForm: () => boolean
}

export function useForm<T extends Record<string, any>>(
  options: UseFormOptions<T>
): UseFormReturn<T> {
  const { initialValues, validate, onSubmit } = options
  
  // State
  const values = reactive({ ...initialValues }) as T
  const errors = reactive<Partial<Record<keyof T, string>>>({})
  const touched = reactive<Partial<Record<keyof T, boolean>>>({})
  const isSubmitting = ref(false)
  
  // Computed
  const isValid = computed(() => {
    return Object.keys(errors).length === 0
  })
  
  const isDirty = computed(() => {
    return Object.keys(initialValues).some(
      key => values[key as keyof T] !== initialValues[key as keyof T]
    )
  })
  
  // Methods
  function handleChange(field: keyof T, value: any) {
    values[field] = value
    
    // Clear error on change
    if (errors[field]) {
      delete errors[field]
    }
  }
  
  function handleBlur(field: keyof T) {
    touched[field] = true
    validateField(field)
  }
  
  function setFieldValue(field: keyof T, value: any) {
    values[field] = value
  }
  
  function setFieldError(field: keyof T, error: string) {
    errors[field] = error
  }
  
  function validateField(field: keyof T) {
    if (!validate) return
    
    const allErrors = validate(values)
    if (allErrors[field]) {
      errors[field] = allErrors[field]
    } else {
      delete errors[field]
    }
  }
  
  function validateForm(): boolean {
    if (!validate) return true
    
    const allErrors = validate(values)
    
    // Clear all errors first
    Object.keys(errors).forEach(key => {
      delete errors[key as keyof T]
    })
    
    // Set new errors
    Object.entries(allErrors).forEach(([key, value]) => {
      if (value) {
        errors[key as keyof T] = value
      }
    })
    
    return Object.keys(errors).length === 0
  }
  
  async function handleSubmit(e?: Event) {
    e?.preventDefault()
    
    // Mark all fields as touched
    Object.keys(values).forEach(key => {
      touched[key as keyof T] = true
    })
    
    // Validate
    if (!validateForm()) {
      return
    }
    
    // Submit
    if (onSubmit) {
      isSubmitting.value = true
      try {
        await onSubmit(values)
      } finally {
        isSubmitting.value = false
      }
    }
  }
  
  function reset() {
    Object.keys(initialValues).forEach(key => {
      values[key as keyof T] = initialValues[key as keyof T]
    })
    
    Object.keys(errors).forEach(key => {
      delete errors[key as keyof T]
    })
    
    Object.keys(touched).forEach(key => {
      delete touched[key as keyof T]
    })
  }
  
  return {
    values,
    errors,
    touched,
    isSubmitting,
    isValid,
    isDirty,
    handleChange,
    handleBlur,
    handleSubmit,
    reset,
    setFieldValue,
    setFieldError,
    validateField,
    validateForm,
  }
}
```

### useForm Ishlatish

```vue
<script setup lang="ts">
import { useForm } from '@/composables/useForm'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'

interface LoginForm {
  email: string
  password: string
}

const {
  values,
  errors,
  touched,
  isSubmitting,
  isValid,
  isDirty,
  handleChange,
  handleBlur,
  handleSubmit,
  reset,
} = useForm<LoginForm>({
  initialValues: {
    email: '',
    password: '',
  },
  
  validate: (values) => {
    const errors: Partial<Record<keyof LoginForm, string>> = {}
    
    // Email validation
    if (!values.email) {
      errors.email = 'Email kiritish shart'
    } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email)) {
      errors.email = 'Email formati noto\'g\'ri'
    }
    
    // Password validation
    if (!values.password) {
      errors.password = 'Parol kiritish shart'
    } else if (values.password.length < 6) {
      errors.password = 'Parol kamida 6 ta belgi bo\'lishi kerak'
    }
    
    return errors
  },
  
  onSubmit: async (values) => {
    console.log('Form submitted:', values)
    
    // Simulate API call
    await new Promise(resolve => setTimeout(resolve, 1000))
    
    alert('Muvaffaqiyatli!')
  },
})
</script>

<template>
  <form @submit="handleSubmit" class="space-y-4 max-w-md">
    <h2 class="text-2xl font-bold">Kirish</h2>
    
    <!-- Email -->
    <div class="space-y-2">
      <label class="text-sm font-medium">Email</label>
      <Input
        type="email"
        :value="values.email"
        @input="handleChange('email', ($event.target as HTMLInputElement).value)"
        @blur="handleBlur('email')"
        :class="{ 'border-destructive': touched.email && errors.email }"
        placeholder="email@example.com"
      />
      <p v-if="touched.email && errors.email" class="text-sm text-destructive">
        {{ errors.email }}
      </p>
    </div>
    
    <!-- Password -->
    <div class="space-y-2">
      <label class="text-sm font-medium">Parol</label>
      <Input
        type="password"
        :value="values.password"
        @input="handleChange('password', ($event.target as HTMLInputElement).value)"
        @blur="handleBlur('password')"
        :class="{ 'border-destructive': touched.password && errors.password }"
        placeholder="••••••••"
      />
      <p v-if="touched.password && errors.password" class="text-sm text-destructive">
        {{ errors.password }}
      </p>
    </div>
    
    <!-- Actions -->
    <div class="flex gap-4">
      <Button type="submit" :disabled="isSubmitting || !isValid">
        {{ isSubmitting ? 'Yuklanmoqda...' : 'Kirish' }}
      </Button>
      
      <Button type="button" variant="outline" @click="reset" :disabled="!isDirty">
        Tozalash
      </Button>
    </div>
    
    <!-- Debug -->
    <pre class="text-xs bg-muted p-4 rounded">
{{ JSON.stringify({ values, errors, touched, isValid, isDirty }, null, 2) }}
    </pre>
  </form>
</template>
```

---

## 🧪 8. Testing Composables

### Vitest bilan Test Yozish

```typescript
// composables/__tests__/useCounter.test.ts
import { describe, it, expect } from 'vitest'
import { useCounter } from '../useCounter'

describe('useCounter', () => {
  it('should initialize with default value', () => {
    const { count } = useCounter()
    expect(count.value).toBe(0)
  })
  
  it('should initialize with custom value', () => {
    const { count } = useCounter(10)
    expect(count.value).toBe(10)
  })
  
  it('should increment', () => {
    const { count, increment } = useCounter(0)
    increment()
    expect(count.value).toBe(1)
  })
  
  it('should decrement', () => {
    const { count, decrement } = useCounter(5)
    decrement()
    expect(count.value).toBe(4)
  })
  
  it('should reset to initial value', () => {
    const { count, increment, reset } = useCounter(5)
    increment()
    increment()
    expect(count.value).toBe(7)
    reset()
    expect(count.value).toBe(5)
  })
  
  it('should respect min option', () => {
    const { count, decrement, isMin } = useCounter(0, { min: 0 })
    expect(isMin.value).toBe(true)
    decrement()
    expect(count.value).toBe(0) // Should not go below min
  })
  
  it('should respect max option', () => {
    const { count, increment, isMax } = useCounter(10, { max: 10 })
    expect(isMax.value).toBe(true)
    increment()
    expect(count.value).toBe(10) // Should not go above max
  })
  
  it('should use custom step', () => {
    const { count, increment, decrement } = useCounter(0, { step: 5 })
    increment()
    expect(count.value).toBe(5)
    decrement()
    expect(count.value).toBe(0)
  })
})
```

---

## 🎯 9. Amaliy Loyiha

Barcha composable larni birlashtirib, **Dashboard** yaratamiz:

```vue
<!-- src/views/ComposablesDashboard.vue -->
<script setup lang="ts">
import { ref, computed } from 'vue'
import { useCounter } from '@/composables/useCounter'
import { useToggle } from '@/composables/useToggle'
import { useLocalStorage } from '@/composables/useLocalStorage'
import { useWindowSize } from '@/composables/useWindowSize'
import { useMouse } from '@/composables/useMouse'
import { useDebounce } from '@/composables/useDebounce'
import { useClipboard } from '@/composables/useClipboard'
import { useFetch } from '@/composables/useFetch'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'

// Counter
const counter = useCounter(0, { min: 0, max: 100 })

// Toggle
const { state: isDarkMode, toggle: toggleDarkMode } = useToggle(false)

// LocalStorage
const username = useLocalStorage('dashboard-username', '')

// Window Size
const { width, height, isMobile, isTablet, isDesktop } = useWindowSize()

// Mouse
const { x: mouseX, y: mouseY } = useMouse()

// Debounce
const searchInput = ref('')
const debouncedSearch = useDebounce(searchInput, 500)

// Clipboard
const { copied, copy } = useClipboard()

// Fetch
const { data: users, isLoading, error, execute: refetch } = useFetch(
  'https://jsonplaceholder.typicode.com/users?_limit=5'
)

// Device type
const deviceType = computed(() => {
  if (isMobile.value) return '📱 Mobile'
  if (isTablet.value) return '📱 Tablet'
  return '🖥️ Desktop'
})
</script>

<template>
  <div class="container py-8 space-y-8" :class="{ 'dark': isDarkMode }">
    <h1 class="text-3xl font-bold">Composables Dashboard</h1>
    
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
      <!-- Counter Card -->
      <Card>
        <CardHeader>
          <CardTitle>useCounter</CardTitle>
        </CardHeader>
        <CardContent class="space-y-4">
          <div class="text-4xl font-bold text-center">{{ counter.count.value }}</div>
          <div class="flex justify-center gap-2">
            <Button @click="counter.decrement" :disabled="counter.isMin.value">-</Button>
            <Button @click="counter.reset" variant="outline">Reset</Button>
            <Button @click="counter.increment" :disabled="counter.isMax.value">+</Button>
          </div>
        </CardContent>
      </Card>
      
      <!-- Toggle Card -->
      <Card>
        <CardHeader>
          <CardTitle>useToggle</CardTitle>
        </CardHeader>
        <CardContent class="space-y-4">
          <div class="text-center">
            <span class="text-4xl">{{ isDarkMode ? '🌙' : '☀️' }}</span>
          </div>
          <Button @click="toggleDarkMode" class="w-full">
            {{ isDarkMode ? 'Light Mode' : 'Dark Mode' }}
          </Button>
        </CardContent>
      </Card>
      
      <!-- LocalStorage Card -->
      <Card>
        <CardHeader>
          <CardTitle>useLocalStorage</CardTitle>
        </CardHeader>
        <CardContent class="space-y-4">
          <Input v-model="username" placeholder="Username kiriting" />
          <p class="text-sm text-muted-foreground">
            Saqlangan: {{ username || '(bo\'sh)' }}
          </p>
          <p class="text-xs text-muted-foreground">
            Sahifani yangilang - qiymat saqlanadi!
          </p>
        </CardContent>
      </Card>
      
      <!-- Window Size Card -->
      <Card>
        <CardHeader>
          <CardTitle>useWindowSize</CardTitle>
        </CardHeader>
        <CardContent class="space-y-2">
          <p>Kenglik: <strong>{{ width }}px</strong></p>
          <p>Balandlik: <strong>{{ height }}px</strong></p>
          <p>Qurilma: <strong>{{ deviceType }}</strong></p>
        </CardContent>
      </Card>
      
      <!-- Mouse Card -->
      <Card>
        <CardHeader>
          <CardTitle>useMouse</CardTitle>
        </CardHeader>
        <CardContent class="space-y-2">
          <p>X: <strong>{{ mouseX }}px</strong></p>
          <p>Y: <strong>{{ mouseY }}px</strong></p>
          <div 
            class="h-20 bg-muted rounded relative overflow-hidden"
          >
            <div 
              class="absolute w-4 h-4 bg-primary rounded-full -translate-x-1/2 -translate-y-1/2 transition-all"
              :style="{ left: `${(mouseX / width) * 100}%`, top: `${(mouseY / height) * 100}%` }"
            />
          </div>
        </CardContent>
      </Card>
      
      <!-- Debounce Card -->
      <Card>
        <CardHeader>
          <CardTitle>useDebounce</CardTitle>
        </CardHeader>
        <CardContent class="space-y-4">
          <Input v-model="searchInput" placeholder="Yozing..." />
          <p class="text-sm">
            Input: <strong>{{ searchInput }}</strong>
          </p>
          <p class="text-sm">
            Debounced (500ms): <strong>{{ debouncedSearch }}</strong>
          </p>
        </CardContent>
      </Card>
      
      <!-- Clipboard Card -->
      <Card>
        <CardHeader>
          <CardTitle>useClipboard</CardTitle>
        </CardHeader>
        <CardContent class="space-y-4">
          <Button @click="copy('Hello from Vue!')" class="w-full">
            {{ copied ? '✓ Nusxalandi!' : 'Nusxalash' }}
          </Button>
          <p class="text-xs text-muted-foreground text-center">
            "Hello from Vue!" ni clipboard ga nusxalaydi
          </p>
        </CardContent>
      </Card>
      
      <!-- Fetch Card -->
      <Card class="md:col-span-2">
        <CardHeader class="flex flex-row items-center justify-between">
          <CardTitle>useFetch</CardTitle>
          <Button @click="refetch" variant="outline" size="sm">
            Yangilash
          </Button>
        </CardHeader>
        <CardContent>
          <div v-if="isLoading" class="text-center py-4">Yuklanmoqda...</div>
          <div v-else-if="error" class="text-destructive">{{ error.message }}</div>
          <ul v-else class="space-y-2">
            <li v-for="user in users" :key="user.id" class="flex justify-between">
              <span>{{ user.name }}</span>
              <span class="text-muted-foreground">{{ user.email }}</span>
            </li>
          </ul>
        </CardContent>
      </Card>
    </div>
  </div>
</template>
```

---

## 📝 Xulosa

Bu darsda o'rgandik:

1. **Composable nima** - qayta ishlatilishi mumkin reactive logic
2. **State composables** - useCounter, useToggle, useLocalStorage
3. **Browser composables** - useWindowSize, useMouse, useOnClickOutside
4. **Utility composables** - useDebounce, useThrottle, useClipboard
5. **Async composables** - useFetch, useAsyncState
6. **Form composables** - useForm
7. **Testing** - Vitest bilan test yozish

### VueUse Kutubxonasi

Amalda ko'pincha [VueUse](https://vueuse.org/) kutubxonasidan foydalaniladi - 200+ tayyor composable!

```bash
npm install @vueuse/core
```

---

## 🔗 Keyingi Dars

[17-Kun: Loyiha - Weather Dashboard →](./17-project-weather.md)
