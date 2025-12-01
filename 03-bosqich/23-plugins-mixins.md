# 📘 23-Kun: Plugins va Mixins

> **Maqsad:** Vue plugins yaratish va ishlatish, mixins tushunchasi va zamonaviy alternativalar
> **Vaqt:** 3-4 soat
> **Darajasi:** O'rta-Yuqori

---

## 📋 Mundarija

1. [Plugin Nima?](#-1-plugin-nima)
2. [Plugin Yaratish](#-2-plugin-yaratish)
3. [Amaliy Plugin Misollar](#-3-amaliy-plugin-misollar)
4. [Mixins (Eskirgan)](#-4-mixins-eskirgan)
5. [Composables vs Mixins](#-5-composables-vs-mixins)

---

## 🔌 1. Plugin Nima?

### Hayotiy Misol

Tasavvur qiling, siz telefon sotib oldingiz. Telefon o'zi yaxshi ishlaydi, lekin qo'shimcha imkoniyatlar uchun **ilovalar** o'rnatasiz:
- 📷 Kamera ilovasi
- 🎵 Musiqa ilovasi
- 💬 Messenger

**Vue Plugin** - bu Vue ilovasiga qo'shimcha funksionallik qo'shuvchi "ilova".

### Plugin Qanday Ishlaydi?

```typescript
// Plugin - bu install metodi bo'lgan obyekt
const myPlugin = {
  install(app, options) {
    // Bu yerda Vue app ga qo'shimchalar qo'shamiz
  }
}

// Ishlatish
import { createApp } from 'vue'
import App from './App.vue'

const app = createApp(App)
app.use(myPlugin, { /* options */ })
app.mount('#app')
```

### Plugin Nima Qila Oladi?

```typescript
const myPlugin = {
  install(app, options) {
    // 1. Global component qo'shish
    app.component('MyComponent', MyComponent)
    
    // 2. Global directive qo'shish
    app.directive('focus', vFocus)
    
    // 3. Global property qo'shish
    app.config.globalProperties.$myMethod = () => {}
    
    // 4. Provide/Inject
    app.provide('myKey', myValue)
    
    // 5. Mixin qo'shish (eskirgan)
    app.mixin(myMixin)
  }
}
```

---

## 🛠️ 2. Plugin Yaratish

### Oddiy Plugin

```typescript
// plugins/logger.ts
import type { App, Plugin } from 'vue'

export interface LoggerOptions {
  prefix?: string
  showTimestamp?: boolean
}

export const LoggerPlugin: Plugin = {
  install(app: App, options: LoggerOptions = {}) {
    const { prefix = '[App]', showTimestamp = true } = options
    
    const formatMessage = (message: string) => {
      const timestamp = showTimestamp 
        ? `[${new Date().toISOString()}]` 
        : ''
      return `${timestamp} ${prefix} ${message}`
    }
    
    // Global method qo'shish
    app.config.globalProperties.$log = {
      info: (msg: string) => console.log(formatMessage(msg)),
      warn: (msg: string) => console.warn(formatMessage(msg)),
      error: (msg: string) => console.error(formatMessage(msg)),
    }
    
    // Provide orqali ham berish (Composition API uchun)
    app.provide('logger', {
      info: (msg: string) => console.log(formatMessage(msg)),
      warn: (msg: string) => console.warn(formatMessage(msg)),
      error: (msg: string) => console.error(formatMessage(msg)),
    })
  }
}

// Type declaration
declare module 'vue' {
  interface ComponentCustomProperties {
    $log: {
      info: (msg: string) => void
      warn: (msg: string) => void
      error: (msg: string) => void
    }
  }
}
```

### Plugin Ishlatish

```typescript
// main.ts
import { createApp } from 'vue'
import App from './App.vue'
import { LoggerPlugin } from './plugins/logger'

const app = createApp(App)

app.use(LoggerPlugin, {
  prefix: '[MyApp]',
  showTimestamp: true
})

app.mount('#app')
```

```vue
<!-- Options API da -->
<script>
export default {
  mounted() {
    this.$log.info('Component mounted!')
    this.$log.warn('Warning message')
    this.$log.error('Error occurred')
  }
}
</script>

<!-- Composition API da -->
<script setup>
import { inject } from 'vue'

const logger = inject('logger')

logger.info('Component setup!')
</script>
```

---

## 🎯 3. Amaliy Plugin Misollar

### Toast/Notification Plugin

```typescript
// plugins/toast.ts
import { ref, createApp, h, type App, type Plugin } from 'vue'
import ToastContainer from '@/components/ToastContainer.vue'

export interface Toast {
  id: number
  message: string
  type: 'success' | 'error' | 'warning' | 'info'
  duration: number
}

export interface ToastOptions {
  position?: 'top-right' | 'top-left' | 'bottom-right' | 'bottom-left'
  duration?: number
}

const toasts = ref<Toast[]>([])
let toastId = 0

function addToast(message: string, type: Toast['type'], duration: number) {
  const id = ++toastId
  
  toasts.value.push({ id, message, type, duration })
  
  if (duration > 0) {
    setTimeout(() => removeToast(id), duration)
  }
  
  return id
}

function removeToast(id: number) {
  const index = toasts.value.findIndex(t => t.id === id)
  if (index > -1) {
    toasts.value.splice(index, 1)
  }
}

export const toast = {
  success: (message: string, duration = 3000) => addToast(message, 'success', duration),
  error: (message: string, duration = 5000) => addToast(message, 'error', duration),
  warning: (message: string, duration = 4000) => addToast(message, 'warning', duration),
  info: (message: string, duration = 3000) => addToast(message, 'info', duration),
  remove: removeToast,
}

export const ToastPlugin: Plugin = {
  install(app: App, options: ToastOptions = {}) {
    const { position = 'top-right' } = options
    
    // Global property
    app.config.globalProperties.$toast = toast
    
    // Provide
    app.provide('toast', toast)
    app.provide('toasts', toasts)
    
    // Mount toast container
    const container = document.createElement('div')
    container.id = 'toast-container'
    document.body.appendChild(container)
    
    const toastApp = createApp({
      setup() {
        return () => h(ToastContainer, { 
          toasts: toasts.value,
          position,
          onRemove: removeToast
        })
      }
    })
    
    toastApp.mount(container)
  }
}

// Type declaration
declare module 'vue' {
  interface ComponentCustomProperties {
    $toast: typeof toast
  }
}
```

```vue
<!-- components/ToastContainer.vue -->
<script setup lang="ts">
import type { Toast } from '@/plugins/toast'
import { X, CheckCircle, AlertCircle, AlertTriangle, Info } from 'lucide-vue-next'

defineProps<{
  toasts: Toast[]
  position: string
}>()

const emit = defineEmits<{
  remove: [id: number]
}>()

const icons = {
  success: CheckCircle,
  error: AlertCircle,
  warning: AlertTriangle,
  info: Info,
}

const colors = {
  success: 'bg-green-500',
  error: 'bg-red-500',
  warning: 'bg-yellow-500',
  info: 'bg-blue-500',
}
</script>

<template>
  <div 
    class="fixed z-50 flex flex-col gap-2 p-4"
    :class="{
      'top-0 right-0': position === 'top-right',
      'top-0 left-0': position === 'top-left',
      'bottom-0 right-0': position === 'bottom-right',
      'bottom-0 left-0': position === 'bottom-left',
    }"
  >
    <TransitionGroup name="toast">
      <div
        v-for="toast in toasts"
        :key="toast.id"
        :class="[
          'flex items-center gap-3 px-4 py-3 rounded-lg shadow-lg text-white min-w-[300px]',
          colors[toast.type]
        ]"
      >
        <component :is="icons[toast.type]" class="h-5 w-5 shrink-0" />
        <span class="flex-1">{{ toast.message }}</span>
        <button @click="emit('remove', toast.id)" class="hover:opacity-80">
          <X class="h-4 w-4" />
        </button>
      </div>
    </TransitionGroup>
  </div>
</template>

<style scoped>
.toast-enter-active,
.toast-leave-active {
  transition: all 0.3s ease;
}

.toast-enter-from {
  opacity: 0;
  transform: translateX(100%);
}

.toast-leave-to {
  opacity: 0;
  transform: translateX(100%);
}
</style>
```

### i18n Plugin (Soddalashtirilgan)

```typescript
// plugins/i18n.ts
import { ref, computed, type App, type Plugin, type Ref } from 'vue'

export interface Messages {
  [locale: string]: {
    [key: string]: string
  }
}

export interface I18nOptions {
  locale?: string
  fallbackLocale?: string
  messages: Messages
}

export function createI18n(options: I18nOptions) {
  const { 
    locale: initialLocale = 'uz', 
    fallbackLocale = 'uz',
    messages 
  } = options
  
  const currentLocale = ref(initialLocale)
  
  function t(key: string, params?: Record<string, string | number>): string {
    const localeMessages = messages[currentLocale.value] || messages[fallbackLocale]
    let message = localeMessages?.[key] || key
    
    // Replace params
    if (params) {
      Object.entries(params).forEach(([k, v]) => {
        message = message.replace(`{${k}}`, String(v))
      })
    }
    
    return message
  }
  
  function setLocale(locale: string) {
    if (messages[locale]) {
      currentLocale.value = locale
      localStorage.setItem('locale', locale)
    }
  }
  
  const availableLocales = computed(() => Object.keys(messages))
  
  const i18n = {
    locale: currentLocale,
    t,
    setLocale,
    availableLocales,
  }
  
  const plugin: Plugin = {
    install(app: App) {
      app.config.globalProperties.$t = t
      app.config.globalProperties.$i18n = i18n
      
      app.provide('i18n', i18n)
      
      // Load saved locale
      const savedLocale = localStorage.getItem('locale')
      if (savedLocale && messages[savedLocale]) {
        currentLocale.value = savedLocale
      }
    }
  }
  
  return { ...i18n, install: plugin.install }
}

// Type declarations
declare module 'vue' {
  interface ComponentCustomProperties {
    $t: (key: string, params?: Record<string, string | number>) => string
    $i18n: {
      locale: Ref<string>
      t: (key: string, params?: Record<string, string | number>) => string
      setLocale: (locale: string) => void
      availableLocales: Ref<string[]>
    }
  }
}
```

```typescript
// main.ts
import { createApp } from 'vue'
import App from './App.vue'
import { createI18n } from './plugins/i18n'

const i18n = createI18n({
  locale: 'uz',
  fallbackLocale: 'uz',
  messages: {
    uz: {
      hello: 'Salom',
      welcome: 'Xush kelibsiz, {name}!',
      items: '{count} ta element',
    },
    en: {
      hello: 'Hello',
      welcome: 'Welcome, {name}!',
      items: '{count} items',
    },
    ru: {
      hello: 'Привет',
      welcome: 'Добро пожаловать, {name}!',
      items: '{count} элементов',
    },
  },
})

const app = createApp(App)
app.use(i18n)
app.mount('#app')
```

```vue
<!-- Ishlatish -->
<script setup>
import { inject } from 'vue'

const i18n = inject('i18n')
</script>

<template>
  <div>
    <p>{{ $t('hello') }}</p>
    <p>{{ $t('welcome', { name: 'Ali' }) }}</p>
    <p>{{ $t('items', { count: 5 }) }}</p>
    
    <select v-model="i18n.locale.value" @change="i18n.setLocale(i18n.locale.value)">
      <option v-for="locale in i18n.availableLocales.value" :key="locale" :value="locale">
        {{ locale.toUpperCase() }}
      </option>
    </select>
  </div>
</template>
```

---

## ⚠️ 4. Mixins (Eskirgan)

### Mixin Nima?

Mixin - bu component logikasini qayta ishlatish usuli. **Vue 3 da eskirgan** va composables bilan almashtirilgan.

```javascript
// ❌ Eskirgan usul - Mixin
const myMixin = {
  data() {
    return {
      count: 0
    }
  },
  methods: {
    increment() {
      this.count++
    }
  },
  mounted() {
    console.log('Mixin mounted')
  }
}

export default {
  mixins: [myMixin],
  // ...
}
```

### Mixin Muammolari

```
1. ❌ Nom konfliktlari - bir xil nomli property/method
2. ❌ Implicit dependencies - qayerdan kelgani noma'lum
3. ❌ TypeScript support yo'q
4. ❌ Debug qilish qiyin
```

---

## ✅ 5. Composables vs Mixins

### Taqqoslash

```typescript
// ❌ Mixin (eskirgan)
const counterMixin = {
  data() {
    return { count: 0 }
  },
  methods: {
    increment() { this.count++ }
  }
}

// ✅ Composable (zamonaviy)
function useCounter(initial = 0) {
  const count = ref(initial)
  const increment = () => count.value++
  return { count, increment }
}
```

| Xususiyat | Mixin | Composable |
|-----------|-------|------------|
| Nom konfliktlari | ❌ Bor | ✅ Yo'q |
| TypeScript | ❌ Qiyin | ✅ To'liq |
| Debug | ❌ Qiyin | ✅ Oson |
| Explicit | ❌ Yo'q | ✅ Ha |
| Reusability | ⚠️ Cheklangan | ✅ To'liq |

---

## 📝 Xulosa

1. **Plugin** - Vue app ga global funksionallik qo'shish
2. **Plugin yaratish** - install metodi bilan obyekt
3. **Mixin** - eskirgan, composables ishlatish kerak
4. **Composables** - zamonaviy va tavsiya etilgan usul

---

## 🔗 Keyingi Dars

[24-Kun: Vue Router Asoslari →](../04-bosqich/24-router-basics.md)
