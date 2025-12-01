# 📘 33-Kun: Error Handling - Xatolarni Professional Boshqarish

## 🎯 Bugungi Maqsad

Bugun xatolarni professional darajada boshqarishni o'rganamiz:
- Error turlari va ularni aniqlash
- Vue Error Boundaries
- Global Error Handler
- API xatolarini boshqarish
- User-friendly xato xabarlari
- Error tracking (Sentry)

---

## 🤔 Nima Uchun Error Handling Muhim?

Tasavvur qiling, siz bankomatdan pul olmoqchisiz. Xatolik yuz berdi:

**Yomon UX:**
```
Error: ECONNREFUSED 127.0.0.1:3000
Stack trace: at Object.<anonymous> (/app/server.js:15:23)
    at Module._compile (internal/modules/cjs/loader.js:1063:30)
```

**Yaxshi UX:**
```
😔 Kechirasiz, hozirda texnik nosozlik.
Iltimos, 5 daqiqadan keyin qayta urinib ko'ring.
Muammo davom etsa: 1234 ga qo'ng'iroq qiling.
```

Foydalanuvchi texnik xatolarni tushunmaydi va tushunishi ham shart emas!

---

## 📚 Error Turlari

### 1. JavaScript Errors

```javascript
// SyntaxError - kod yozishda xato
const x =  // Tugallanmagan kod

// ReferenceError - mavjud bo'lmagan o'zgaruvchi
console.log(undefinedVariable)

// TypeError - noto'g'ri tur bilan operatsiya
null.toString()
undefined.map(x => x)

// RangeError - ruxsat etilgan diapazondan tashqari
new Array(-1)

// Custom Error - o'zimiz yaratgan xato
class ValidationError extends Error {
  constructor(message, field) {
    super(message)
    this.name = 'ValidationError'
    this.field = field
  }
}

throw new ValidationError('Email noto\'g\'ri formatda', 'email')
```

### 2. Network Errors

```javascript
// Tarmoq xatolari
// - Server javob bermayapti
// - Internet yo'q
// - Timeout
// - CORS xatosi

try {
  const response = await fetch('/api/users')
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}: ${response.statusText}`)
  }
} catch (error) {
  if (error.name === 'TypeError' && error.message === 'Failed to fetch') {
    console.log('Internet aloqasi yo\'q yoki server ishlamayapti')
  }
}
```

### 3. Vue-specific Errors

```javascript
// Component render xatosi
// Lifecycle hook xatosi
// Watcher xatosi
// Event handler xatosi
```

---

## 🛡️ Vue Error Boundary Pattern

Error Boundary - bu xatoni "ushlash" va ilovaning qolgan qismini himoya qilish usuli.

### ErrorBoundary Component

```vue
<!-- src/components/ErrorBoundary.vue -->
<script setup>
import { ref, onErrorCaptured } from 'vue'

const props = defineProps({
  // Xato bo'lganda ko'rsatiladigan xabar
  fallbackMessage: {
    type: String,
    default: 'Kutilmagan xatolik yuz berdi'
  },
  // Xatoni yuqoriga uzatish kerakmi
  propagate: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['error'])

// Xato holati
const error = ref(null)
const errorInfo = ref('')

// Xatoni ushlash
onErrorCaptured((err, instance, info) => {
  // Xatoni saqlash
  error.value = err
  errorInfo.value = info
  
  // Parent ga xabar berish
  emit('error', { error: err, info })
  
  // Console ga chiqarish (development uchun)
  if (import.meta.env.DEV) {
    console.group('🔴 Error Boundary caught an error')
    console.error('Error:', err)
    console.error('Component:', instance?.$options?.name || 'Unknown')
    console.error('Info:', info)
    console.groupEnd()
  }
  
  // false qaytarsa - xato yuqoriga uzatilmaydi
  // true qaytarsa - xato yuqoriga ham uzatiladi
  return props.propagate
})

// Xatoni tozalash va qayta urinish
function retry() {
  error.value = null
  errorInfo.value = ''
}

// Sahifani qayta yuklash
function reload() {
  window.location.reload()
}
</script>

<template>
  <!-- Xato bo'lganda -->
  <div v-if="error" class="error-boundary">
    <div class="error-content">
      <div class="error-icon">😔</div>
      
      <h2>{{ fallbackMessage }}</h2>
      
      <p class="error-description">
        Iltimos, qayta urinib ko'ring yoki sahifani yangilang.
      </p>
      
      <!-- Development da texnik ma'lumot -->
      <details v-if="$env?.DEV" class="error-details">
        <summary>Texnik ma'lumot (faqat development)</summary>
        <div class="error-stack">
          <p><strong>Xato:</strong> {{ error.message }}</p>
          <p><strong>Info:</strong> {{ errorInfo }}</p>
          <pre>{{ error.stack }}</pre>
        </div>
      </details>
      
      <div class="error-actions">
        <button @click="retry" class="btn btn-primary">
          🔄 Qayta urinish
        </button>
        <button @click="reload" class="btn btn-secondary">
          🔃 Sahifani yangilash
        </button>
      </div>
    </div>
  </div>
  
  <!-- Xato yo'q - normal content -->
  <slot v-else />
</template>

<style scoped>
.error-boundary {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 300px;
  padding: 2rem;
}

.error-content {
  text-align: center;
  max-width: 500px;
}

.error-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
}

h2 {
  color: #e74c3c;
  margin-bottom: 0.5rem;
}

.error-description {
  color: #666;
  margin-bottom: 1.5rem;
}

.error-details {
  text-align: left;
  margin-bottom: 1.5rem;
  padding: 1rem;
  background: #f8f9fa;
  border-radius: 8px;
}

.error-details summary {
  cursor: pointer;
  color: #666;
  font-size: 0.9rem;
}

.error-stack {
  margin-top: 1rem;
  font-size: 0.8rem;
}

.error-stack pre {
  overflow-x: auto;
  padding: 0.5rem;
  background: #2d2d2d;
  color: #f8f8f2;
  border-radius: 4px;
}

.error-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
}

.btn {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
}

.btn-primary {
  background: #42b883;
  color: white;
}

.btn-secondary {
  background: #e0e0e0;
  color: #333;
}
</style>
```


### ErrorBoundary Ishlatish

```vue
<!-- src/views/DashboardView.vue -->
<script setup>
import ErrorBoundary from '@/components/ErrorBoundary.vue'
import UserProfile from '@/components/UserProfile.vue'
import RecentOrders from '@/components/RecentOrders.vue'
import Statistics from '@/components/Statistics.vue'

function handleError({ error, info }) {
  // Error tracking service ga yuborish
  console.log('Error reported:', error.message)
}
</script>

<template>
  <div class="dashboard">
    <h1>Dashboard</h1>
    
    <div class="dashboard-grid">
      <!-- Har bir section alohida Error Boundary bilan -->
      
      <ErrorBoundary 
        fallback-message="Profil yuklanmadi"
        @error="handleError"
      >
        <UserProfile />
      </ErrorBoundary>
      
      <ErrorBoundary 
        fallback-message="Buyurtmalar yuklanmadi"
        @error="handleError"
      >
        <RecentOrders />
      </ErrorBoundary>
      
      <ErrorBoundary 
        fallback-message="Statistika yuklanmadi"
        @error="handleError"
      >
        <Statistics />
      </ErrorBoundary>
    </div>
  </div>
</template>
```

---

## 🌍 Global Error Handler

### Vue Global Error Handler

```javascript
// src/main.js
import { createApp } from 'vue'
import App from './App.vue'
import { errorHandler } from './utils/errorHandler'

const app = createApp(App)

// Vue component xatolarini ushlash
app.config.errorHandler = (error, instance, info) => {
  // error - xato obyekti
  // instance - xato yuz bergan component
  // info - qayerda yuz berdi (render, watcher, etc.)
  
  errorHandler.handle(error, {
    component: instance?.$options?.name || 'Unknown',
    hook: info,
    type: 'vue'
  })
}

// Vue warning larni ushlash (development)
app.config.warnHandler = (msg, instance, trace) => {
  if (import.meta.env.DEV) {
    console.warn('Vue Warning:', msg)
    console.warn('Component:', instance?.$options?.name)
    console.warn('Trace:', trace)
  }
}

app.mount('#app')
```

### Unhandled Errors

```javascript
// src/main.js

// Ushlalmagan Promise rejection lar
window.addEventListener('unhandledrejection', (event) => {
  errorHandler.handle(event.reason, {
    type: 'unhandledrejection',
    promise: event.promise
  })
  
  // Default xatti-harakatni to'xtatish (console error)
  event.preventDefault()
})

// Ushlalmagan JavaScript xatolar
window.addEventListener('error', (event) => {
  errorHandler.handle(event.error, {
    type: 'uncaught',
    filename: event.filename,
    lineno: event.lineno,
    colno: event.colno
  })
})
```

### Error Handler Utility

```javascript
// src/utils/errorHandler.js
import { useToast } from '@/composables/useToast'

class ErrorHandler {
  constructor() {
    this.isDev = import.meta.env.DEV
    this.errors = []
    this.maxErrors = 50
  }
  
  // Asosiy xatoni qayta ishlash
  handle(error, context = {}) {
    // 1. Log qilish
    this.log(error, context)
    
    // 2. Saqlash
    this.store(error, context)
    
    // 3. Foydalanuvchiga xabar berish
    this.notify(error)
    
    // 4. Tracking service ga yuborish
    this.report(error, context)
  }
  
  // Console ga chiqarish
  log(error, context) {
    if (this.isDev) {
      console.group('🔴 Error Handler')
      console.error('Error:', error)
      console.error('Message:', error.message)
      console.error('Context:', context)
      console.error('Stack:', error.stack)
      console.groupEnd()
    }
  }
  
  // Xatolarni saqlash (debugging uchun)
  store(error, context) {
    this.errors.push({
      error: {
        name: error.name,
        message: error.message,
        stack: error.stack
      },
      context,
      timestamp: new Date().toISOString()
    })
    
    // Limitdan oshsa, eskisini o'chirish
    if (this.errors.length > this.maxErrors) {
      this.errors.shift()
    }
  }
  
  // Foydalanuvchiga xabar berish
  notify(error) {
    const toast = useToast()
    const message = this.getUserFriendlyMessage(error)
    
    toast.error('Xatolik', message)
  }
  
  // Foydalanuvchi uchun tushunarli xabar
  getUserFriendlyMessage(error) {
    // Network xatolar
    if (error.message?.includes('Network Error') || 
        error.message?.includes('Failed to fetch')) {
      return 'Internet aloqasi yo\'q. Iltimos, ulanishni tekshiring.'
    }
    
    // Timeout
    if (error.message?.includes('timeout') || 
        error.code === 'ECONNABORTED') {
      return 'So\'rov vaqti tugadi. Iltimos, qayta urinib ko\'ring.'
    }
    
    // Server xatolar
    if (error.response?.status >= 500) {
      return 'Server bilan bog\'lanishda xatolik. Iltimos, keyinroq urinib ko\'ring.'
    }
    
    // 404
    if (error.response?.status === 404) {
      return 'So\'ralgan ma\'lumot topilmadi.'
    }
    
    // 403
    if (error.response?.status === 403) {
      return 'Bu amalni bajarishga ruxsatingiz yo\'q.'
    }
    
    // Validation xatolar
    if (error.name === 'ValidationError') {
      return error.message
    }
    
    // Default
    return 'Kutilmagan xatolik yuz berdi. Iltimos, qayta urinib ko\'ring.'
  }
  
  // Error tracking service ga yuborish
  report(error, context) {
    // Production da Sentry ga yuborish
    if (!this.isDev && window.Sentry) {
      window.Sentry.captureException(error, {
        extra: context
      })
    }
  }
  
  // Saqlangan xatolarni olish
  getErrors() {
    return [...this.errors]
  }
  
  // Xatolarni tozalash
  clearErrors() {
    this.errors = []
  }
}

export const errorHandler = new ErrorHandler()
```

---

## 🌐 API Error Handling

### Axios Interceptor

```javascript
// src/lib/axios.js
import axios from 'axios'
import { errorHandler } from '@/utils/errorHandler'
import { useAuthStore } from '@/stores/auth'
import router from '@/router'

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: 15000
})

// Response Interceptor
api.interceptors.response.use(
  // Muvaffaqiyatli javob
  (response) => response,
  
  // Xato javob
  async (error) => {
    const originalRequest = error.config
    
    // Network error (server javob bermadi)
    if (!error.response) {
      errorHandler.handle(error, {
        type: 'network',
        url: originalRequest?.url
      })
      return Promise.reject(error)
    }
    
    const { status, data } = error.response
    
    // 401 - Unauthorized
    if (status === 401) {
      const authStore = useAuthStore()
      
      // Refresh token bilan qayta urinish
      if (!originalRequest._retry && authStore.refreshToken) {
        originalRequest._retry = true
        
        try {
          await authStore.refreshAccessToken()
          return api(originalRequest)
        } catch (refreshError) {
          // Refresh ham ishlamadi - logout
          authStore.logout()
          router.push('/login')
          return Promise.reject(refreshError)
        }
      }
      
      // Refresh token yo'q - logout
      authStore.logout()
      router.push('/login')
    }
    
    // 403 - Forbidden
    if (status === 403) {
      router.push('/forbidden')
    }
    
    // 404 - Not Found
    if (status === 404) {
      // Specific handling if needed
    }
    
    // 422 - Validation Error
    if (status === 422) {
      // Validation xatolarini qaytarish
      const validationError = new Error(data.message || 'Validation xatosi')
      validationError.name = 'ValidationError'
      validationError.errors = data.errors
      return Promise.reject(validationError)
    }
    
    // 429 - Too Many Requests
    if (status === 429) {
      const retryAfter = error.response.headers['retry-after']
      errorHandler.handle(error, {
        type: 'rate-limit',
        retryAfter
      })
    }
    
    // 500+ - Server Error
    if (status >= 500) {
      errorHandler.handle(error, {
        type: 'server',
        status
      })
    }
    
    return Promise.reject(error)
  }
)

export default api
```


### API Error Handling Composable

```javascript
// src/composables/useApi.js
import { ref } from 'vue'
import api from '@/lib/axios'

export function useApi() {
  const isLoading = ref(false)
  const error = ref(null)
  
  // Wrapper funksiya
  async function execute(apiCall) {
    isLoading.value = true
    error.value = null
    
    try {
      const result = await apiCall()
      return { data: result, error: null }
    } catch (e) {
      error.value = e
      return { data: null, error: e }
    } finally {
      isLoading.value = false
    }
  }
  
  // GET request
  async function get(url, config = {}) {
    return execute(() => api.get(url, config).then(r => r.data))
  }
  
  // POST request
  async function post(url, data, config = {}) {
    return execute(() => api.post(url, data, config).then(r => r.data))
  }
  
  // PUT request
  async function put(url, data, config = {}) {
    return execute(() => api.put(url, data, config).then(r => r.data))
  }
  
  // DELETE request
  async function del(url, config = {}) {
    return execute(() => api.delete(url, config).then(r => r.data))
  }
  
  return {
    isLoading,
    error,
    get,
    post,
    put,
    delete: del
  }
}
```

### Component da Ishlatish

```vue
<!-- src/views/UsersView.vue -->
<script setup>
import { ref, onMounted } from 'vue'
import { useApi } from '@/composables/useApi'

const { isLoading, error, get, post, delete: del } = useApi()

const users = ref([])
const newUser = ref({ name: '', email: '' })

// Foydalanuvchilarni yuklash
async function loadUsers() {
  const { data, error: err } = await get('/users')
  
  if (err) {
    // Xato allaqachon useApi da handle qilingan
    // Qo'shimcha logic kerak bo'lsa:
    if (err.name === 'ValidationError') {
      console.log('Validation errors:', err.errors)
    }
    return
  }
  
  users.value = data
}

// Yangi foydalanuvchi yaratish
async function createUser() {
  const { data, error: err } = await post('/users', newUser.value)
  
  if (err) {
    // Validation xatolarini ko'rsatish
    if (err.name === 'ValidationError') {
      // Form validation errors
      return
    }
    return
  }
  
  // Muvaffaqiyatli
  users.value.push(data)
  newUser.value = { name: '', email: '' }
}

// Foydalanuvchini o'chirish
async function deleteUser(id) {
  const { error: err } = await del(`/users/${id}`)
  
  if (!err) {
    users.value = users.value.filter(u => u.id !== id)
  }
}

onMounted(loadUsers)
</script>

<template>
  <div class="users-page">
    <!-- Loading -->
    <div v-if="isLoading" class="loading">
      ⏳ Yuklanmoqda...
    </div>
    
    <!-- Error -->
    <div v-else-if="error" class="error-message">
      <p>😔 Xatolik yuz berdi</p>
      <button @click="loadUsers">Qayta urinish</button>
    </div>
    
    <!-- Content -->
    <div v-else>
      <!-- Form -->
      <form @submit.prevent="createUser" class="user-form">
        <input v-model="newUser.name" placeholder="Ism" required />
        <input v-model="newUser.email" type="email" placeholder="Email" required />
        <button type="submit" :disabled="isLoading">
          {{ isLoading ? 'Saqlanmoqda...' : 'Qo\'shish' }}
        </button>
      </form>
      
      <!-- Users list -->
      <ul class="users-list">
        <li v-for="user in users" :key="user.id">
          {{ user.name }} - {{ user.email }}
          <button @click="deleteUser(user.id)">🗑️</button>
        </li>
      </ul>
    </div>
  </div>
</template>
```

---

## 🔔 Toast Notification System

```javascript
// src/composables/useToast.js
import { ref } from 'vue'

const toasts = ref([])
let toastId = 0

export function useToast() {
  function show(type, title, message, duration = 5000) {
    const id = ++toastId
    
    toasts.value.push({
      id,
      type,
      title,
      message,
      duration
    })
    
    // Auto remove
    if (duration > 0) {
      setTimeout(() => {
        remove(id)
      }, duration)
    }
    
    return id
  }
  
  function remove(id) {
    const index = toasts.value.findIndex(t => t.id === id)
    if (index > -1) {
      toasts.value.splice(index, 1)
    }
  }
  
  function success(title, message) {
    return show('success', title, message)
  }
  
  function error(title, message) {
    return show('error', title, message, 8000) // Error longer
  }
  
  function warning(title, message) {
    return show('warning', title, message)
  }
  
  function info(title, message) {
    return show('info', title, message)
  }
  
  return {
    toasts,
    show,
    remove,
    success,
    error,
    warning,
    info
  }
}
```

### Toast Container Component

```vue
<!-- src/components/ToastContainer.vue -->
<script setup>
import { useToast } from '@/composables/useToast'

const { toasts, remove } = useToast()

const icons = {
  success: '✅',
  error: '❌',
  warning: '⚠️',
  info: 'ℹ️'
}
</script>

<template>
  <Teleport to="body">
    <div class="toast-container">
      <TransitionGroup name="toast">
        <div 
          v-for="toast in toasts" 
          :key="toast.id"
          class="toast"
          :class="toast.type"
        >
          <span class="toast-icon">{{ icons[toast.type] }}</span>
          
          <div class="toast-content">
            <strong class="toast-title">{{ toast.title }}</strong>
            <p class="toast-message">{{ toast.message }}</p>
          </div>
          
          <button @click="remove(toast.id)" class="toast-close">
            ✕
          </button>
        </div>
      </TransitionGroup>
    </div>
  </Teleport>
</template>

<style scoped>
.toast-container {
  position: fixed;
  top: 1rem;
  right: 1rem;
  z-index: 9999;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.toast {
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
  padding: 1rem;
  background: white;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  min-width: 300px;
  max-width: 400px;
}

.toast.success {
  border-left: 4px solid #27ae60;
}

.toast.error {
  border-left: 4px solid #e74c3c;
}

.toast.warning {
  border-left: 4px solid #f39c12;
}

.toast.info {
  border-left: 4px solid #3498db;
}

.toast-icon {
  font-size: 1.25rem;
}

.toast-content {
  flex: 1;
}

.toast-title {
  display: block;
  margin-bottom: 0.25rem;
}

.toast-message {
  color: #666;
  font-size: 0.9rem;
  margin: 0;
}

.toast-close {
  background: none;
  border: none;
  color: #999;
  cursor: pointer;
  font-size: 1rem;
}

/* Animations */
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

---

## 📊 Error Tracking (Sentry)

### Sentry O'rnatish

```bash
npm install @sentry/vue
```

### Sentry Konfiguratsiya

```javascript
// src/main.js
import { createApp } from 'vue'
import * as Sentry from '@sentry/vue'
import App from './App.vue'
import router from './router'

const app = createApp(App)

// Faqat production da
if (import.meta.env.PROD) {
  Sentry.init({
    app,
    dsn: import.meta.env.VITE_SENTRY_DSN,
    
    integrations: [
      // Router integration
      Sentry.browserTracingIntegration({ router }),
      
      // Session replay
      Sentry.replayIntegration({
        maskAllText: false,
        blockAllMedia: false
      })
    ],
    
    // Performance monitoring
    tracesSampleRate: 0.1, // 10% of transactions
    
    // Session replay
    replaysSessionSampleRate: 0.1,
    replaysOnErrorSampleRate: 1.0, // 100% on error
    
    // Environment
    environment: import.meta.env.MODE,
    
    // Release version
    release: import.meta.env.VITE_APP_VERSION,
    
    // Filter errors
    beforeSend(event, hint) {
      // Ignore certain errors
      const error = hint.originalException
      
      if (error?.message?.includes('ResizeObserver')) {
        return null // Don't send
      }
      
      return event
    }
  })
}

app.use(router)
app.mount('#app')
```

### Manual Error Reporting

```javascript
import * as Sentry from '@sentry/vue'

// Xatoni yuborish
try {
  riskyOperation()
} catch (error) {
  Sentry.captureException(error, {
    tags: {
      section: 'checkout'
    },
    extra: {
      userId: user.id,
      cartItems: cart.items.length
    }
  })
}

// Custom message
Sentry.captureMessage('User completed checkout', 'info')

// User context
Sentry.setUser({
  id: user.id,
  email: user.email,
  username: user.name
})

// Breadcrumb (debug trail)
Sentry.addBreadcrumb({
  category: 'auth',
  message: 'User logged in',
  level: 'info'
})
```

---

## 🎯 Xulosa

| Tushuncha | Tavsif |
|-----------|--------|
| Error Boundary | Component darajasida xatolarni ushlash |
| Global Handler | App darajasida xatolarni boshqarish |
| Axios Interceptor | API xatolarini markazlashtirilgan boshqarish |
| Toast Notifications | Foydalanuvchiga xabar berish |
| Sentry | Production error tracking |
| User-friendly messages | Texnik xatolarni oddiy tilga o'girish |

---

## 🔗 Keyingi Mavzu

[34-Kun: Performance Optimization →](./34-performance.md)
