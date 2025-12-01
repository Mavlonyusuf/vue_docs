# 📘 31-Kun: Axios va TanStack Query - Professional API Management

## 🎯 Bugungi Maqsad

Bugun professional darajada API bilan ishlashni o'rganamiz:
- Axios ni to'liq sozlash
- TanStack Query (Vue Query) - server state management
- Caching, refetching, mutations
- Optimistic updates

---

## 🤔 Nima Uchun TanStack Query?

### Muammo: Oddiy Fetch bilan

```javascript
// Har bir componentda takrorlanadigan kod
const users = ref([])
const isLoading = ref(false)
const error = ref(null)

async function fetchUsers() {
  isLoading.value = true
  try {
    const response = await fetch('/api/users')
    users.value = await response.json()
  } catch (e) {
    error.value = e
  } finally {
    isLoading.value = false
  }
}

// Muammolar:
// ❌ Caching yo'q - har safar qayta so'rov
// ❌ Background refetch yo'q
// ❌ Stale data bilan ishlash yo'q
// ❌ Pagination murakkab
// ❌ Optimistic updates qiyin
```

### Yechim: TanStack Query

```javascript
// ✅ Bir qator kod
const { data: users, isLoading, error } = useQuery({
  queryKey: ['users'],
  queryFn: () => api.get('/users').then(r => r.data)
})

// Avtomatik:
// ✅ Caching
// ✅ Background refetch
// ✅ Stale-while-revalidate
// ✅ Retry on error
// ✅ DevTools
```

---

## 🛠️ O'rnatish

```bash
# Axios
npm install axios

# TanStack Query for Vue
npm install @tanstack/vue-query
```

---

## 📦 Axios Sozlash

### Axios Instance

```javascript
// src/lib/axios.js
import axios from 'axios'

// Base instance yaratish
const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:3000/api',
  timeout: 15000,
  headers: {
    'Content-Type': 'application/json'
  }
})

// Request Interceptor - har bir so'rovdan oldin
api.interceptors.request.use(
  (config) => {
    // Token qo'shish
    const token = localStorage.getItem('token')
    if (token) {
      config.headers.Authorization = `Bearer ${token}`
    }
    
    // Request logging (development)
    if (import.meta.env.DEV) {
      console.log(`🚀 ${config.method?.toUpperCase()} ${config.url}`)
    }
    
    return config
  },
  (error) => {
    return Promise.reject(error)
  }
)

// Response Interceptor - har bir javobdan keyin
api.interceptors.response.use(
  (response) => {
    // Success logging
    if (import.meta.env.DEV) {
      console.log(`✅ ${response.config.method?.toUpperCase()} ${response.config.url}`)
    }
    return response
  },
  (error) => {
    // Error handling
    const status = error.response?.status
    const message = error.response?.data?.message || error.message
    
    if (import.meta.env.DEV) {
      console.error(`❌ Error ${status}: ${message}`)
    }
    
    // 401 - Unauthorized
    if (status === 401) {
      localStorage.removeItem('token')
      window.location.href = '/login'
    }
    
    // 403 - Forbidden
    if (status === 403) {
      window.location.href = '/forbidden'
    }
    
    // 500 - Server Error
    if (status >= 500) {
      // Toast notification ko'rsatish
      console.error('Server xatosi. Iltimos keyinroq urinib ko\'ring.')
    }
    
    return Promise.reject(error)
  }
)

export default api
```


### API Services

```javascript
// src/services/userService.js
import api from '@/lib/axios'

export const userService = {
  // GET all users
  getAll: (params) => api.get('/users', { params }),
  
  // GET single user
  getById: (id) => api.get(`/users/${id}`),
  
  // POST create user
  create: (data) => api.post('/users', data),
  
  // PUT update user
  update: (id, data) => api.put(`/users/${id}`, data),
  
  // PATCH partial update
  patch: (id, data) => api.patch(`/users/${id}`, data),
  
  // DELETE user
  delete: (id) => api.delete(`/users/${id}`),
  
  // Custom endpoints
  getProfile: () => api.get('/users/me'),
  updateProfile: (data) => api.put('/users/me', data),
  changePassword: (data) => api.post('/users/me/password', data)
}

// src/services/productService.js
import api from '@/lib/axios'

export const productService = {
  getAll: (params) => api.get('/products', { params }),
  getById: (id) => api.get(`/products/${id}`),
  getByCategory: (category) => api.get(`/products/category/${category}`),
  search: (query) => api.get('/products/search', { params: { q: query } }),
  create: (data) => api.post('/products', data),
  update: (id, data) => api.put(`/products/${id}`, data),
  delete: (id) => api.delete(`/products/${id}`)
}

// src/services/index.js
export { userService } from './userService'
export { productService } from './productService'
```

---

## 🔄 TanStack Query Sozlash

### Query Client

```javascript
// src/lib/queryClient.js
import { QueryClient } from '@tanstack/vue-query'

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      // Ma'lumot qancha vaqt "fresh" hisoblanadi
      staleTime: 1000 * 60 * 5, // 5 daqiqa
      
      // Cache qancha vaqt saqlanadi
      gcTime: 1000 * 60 * 30, // 30 daqiqa (eski nomi: cacheTime)
      
      // Xatolikda qayta urinish
      retry: 3,
      retryDelay: (attemptIndex) => Math.min(1000 * 2 ** attemptIndex, 30000),
      
      // Window focus da refetch
      refetchOnWindowFocus: true,
      
      // Network reconnect da refetch
      refetchOnReconnect: true,
      
      // Mount da refetch (agar stale bo'lsa)
      refetchOnMount: true
    },
    mutations: {
      // Mutation xatolikda qayta urinish
      retry: 1
    }
  }
})
```

### Main.js da Ulash

```javascript
// src/main.js
import { createApp } from 'vue'
import { VueQueryPlugin } from '@tanstack/vue-query'
import { queryClient } from './lib/queryClient'
import App from './App.vue'

const app = createApp(App)

// Vue Query plugin
app.use(VueQueryPlugin, {
  queryClient
})

app.mount('#app')
```

---

## 📖 useQuery - Ma'lumot Olish

### Asosiy Ishlatish

```vue
<script setup>
import { useQuery } from '@tanstack/vue-query'
import { userService } from '@/services'

// Oddiy query
const { 
  data,           // Ma'lumot
  isLoading,      // Birinchi yuklash
  isFetching,     // Har qanday yuklash (background ham)
  isError,        // Xatolik bormi
  error,          // Xatolik ma'lumoti
  isSuccess,      // Muvaffaqiyatli
  refetch,        // Qayta yuklash funksiyasi
  isStale         // Ma'lumot eskirganmi
} = useQuery({
  // Noyob kalit - caching uchun
  queryKey: ['users'],
  
  // Ma'lumot olish funksiyasi
  queryFn: async () => {
    const response = await userService.getAll()
    return response.data
  }
})
</script>

<template>
  <div>
    <!-- Loading state -->
    <div v-if="isLoading" class="loading">
      ⏳ Yuklanmoqda...
    </div>
    
    <!-- Error state -->
    <div v-else-if="isError" class="error">
      ❌ Xatolik: {{ error.message }}
      <button @click="refetch()">Qayta urinish</button>
    </div>
    
    <!-- Success state -->
    <div v-else>
      <!-- Background fetching indicator -->
      <span v-if="isFetching" class="refetching">🔄</span>
      
      <ul>
        <li v-for="user in data" :key="user.id">
          {{ user.name }}
        </li>
      </ul>
    </div>
  </div>
</template>
```

### Parametrli Query

```vue
<script setup>
import { ref, computed } from 'vue'
import { useQuery } from '@tanstack/vue-query'
import { productService } from '@/services'

const category = ref('electronics')
const page = ref(1)
const limit = ref(10)

// Query key parametrlarni o'z ichiga oladi
// Parametr o'zgarganda avtomatik refetch
const { data: products, isLoading } = useQuery({
  // Array key - har bir element o'zgarganda refetch
  queryKey: ['products', category, page, limit],
  
  queryFn: async () => {
    const response = await productService.getAll({
      category: category.value,
      page: page.value,
      limit: limit.value
    })
    return response.data
  },
  
  // Oldingi ma'lumotni saqlab turish (pagination uchun)
  placeholderData: (previousData) => previousData
})

// Kategoriya o'zgartirish
function changeCategory(newCategory) {
  category.value = newCategory
  page.value = 1 // Sahifani reset qilish
}
</script>

<template>
  <div>
    <div class="filters">
      <button 
        v-for="cat in ['electronics', 'clothing', 'books']"
        :key="cat"
        @click="changeCategory(cat)"
        :class="{ active: category === cat }"
      >
        {{ cat }}
      </button>
    </div>
    
    <div v-if="isLoading">Yuklanmoqda...</div>
    
    <div v-else class="products">
      <div v-for="product in products" :key="product.id">
        {{ product.name }} - ${{ product.price }}
      </div>
    </div>
    
    <div class="pagination">
      <button @click="page--" :disabled="page <= 1">Oldingi</button>
      <span>Sahifa {{ page }}</span>
      <button @click="page++">Keyingi</button>
    </div>
  </div>
</template>
```

### Dependent Queries

```vue
<script setup>
import { useQuery } from '@tanstack/vue-query'
import { userService, orderService } from '@/services'

// 1. Avval user ni olish
const { data: user } = useQuery({
  queryKey: ['user', 'me'],
  queryFn: () => userService.getProfile().then(r => r.data)
})

// 2. User bo'lganda orders ni olish
const { data: orders, isLoading: ordersLoading } = useQuery({
  queryKey: ['orders', user.value?.id],
  queryFn: () => orderService.getByUser(user.value.id).then(r => r.data),
  
  // Faqat user mavjud bo'lganda ishga tushadi
  enabled: !!user.value?.id
})
</script>
```


---

## ✏️ useMutation - Ma'lumot O'zgartirish

### Asosiy Mutation

```vue
<script setup>
import { ref } from 'vue'
import { useMutation, useQueryClient } from '@tanstack/vue-query'
import { userService } from '@/services'

const queryClient = useQueryClient()

const form = ref({
  name: '',
  email: ''
})

// Mutation yaratish
const createUserMutation = useMutation({
  // Mutation funksiyasi
  mutationFn: (newUser) => userService.create(newUser).then(r => r.data),
  
  // Muvaffaqiyatli bo'lganda
  onSuccess: (data) => {
    console.log('User yaratildi:', data)
    
    // Cache ni yangilash - users ro'yxatini qayta yuklash
    queryClient.invalidateQueries({ queryKey: ['users'] })
    
    // Formani tozalash
    form.value = { name: '', email: '' }
  },
  
  // Xatolik bo'lganda
  onError: (error) => {
    console.error('Xatolik:', error.message)
    alert('User yaratishda xatolik: ' + error.message)
  },
  
  // Har doim (success yoki error)
  onSettled: () => {
    console.log('Mutation tugadi')
  }
})

function handleSubmit() {
  createUserMutation.mutate(form.value)
}
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <div class="form-group">
      <label>Ism:</label>
      <input v-model="form.name" required />
    </div>
    
    <div class="form-group">
      <label>Email:</label>
      <input v-model="form.email" type="email" required />
    </div>
    
    <button 
      type="submit" 
      :disabled="createUserMutation.isPending.value"
    >
      {{ createUserMutation.isPending.value ? 'Saqlanmoqda...' : 'Saqlash' }}
    </button>
    
    <div v-if="createUserMutation.isError.value" class="error">
      {{ createUserMutation.error.value.message }}
    </div>
  </form>
</template>
```

### Update va Delete Mutations

```vue
<script setup>
import { useMutation, useQueryClient } from '@tanstack/vue-query'
import { userService } from '@/services'

const props = defineProps({
  user: Object
})

const emit = defineEmits(['updated', 'deleted'])

const queryClient = useQueryClient()

// Update mutation
const updateMutation = useMutation({
  mutationFn: ({ id, data }) => userService.update(id, data).then(r => r.data),
  
  onSuccess: (updatedUser) => {
    // Specific user cache ni yangilash
    queryClient.setQueryData(['users', updatedUser.id], updatedUser)
    
    // Users list ni invalidate qilish
    queryClient.invalidateQueries({ queryKey: ['users'] })
    
    emit('updated', updatedUser)
  }
})

// Delete mutation
const deleteMutation = useMutation({
  mutationFn: (id) => userService.delete(id),
  
  onSuccess: (_, deletedId) => {
    // Cache dan o'chirish
    queryClient.removeQueries({ queryKey: ['users', deletedId] })
    
    // List ni yangilash
    queryClient.invalidateQueries({ queryKey: ['users'] })
    
    emit('deleted', deletedId)
  }
})

function handleUpdate(newData) {
  updateMutation.mutate({ id: props.user.id, data: newData })
}

function handleDelete() {
  if (confirm('O\'chirishni tasdiqlaysizmi?')) {
    deleteMutation.mutate(props.user.id)
  }
}
</script>
```

### Optimistic Updates

Optimistic update - server javobini kutmasdan UI ni darhol yangilash.

```vue
<script setup>
import { useMutation, useQueryClient } from '@tanstack/vue-query'
import { todoService } from '@/services'

const queryClient = useQueryClient()

const toggleTodoMutation = useMutation({
  mutationFn: ({ id, completed }) => 
    todoService.update(id, { completed }).then(r => r.data),
  
  // Mutation boshlanishidan OLDIN
  onMutate: async ({ id, completed }) => {
    // Davom etayotgan query larni bekor qilish
    await queryClient.cancelQueries({ queryKey: ['todos'] })
    
    // Oldingi qiymatni saqlash (rollback uchun)
    const previousTodos = queryClient.getQueryData(['todos'])
    
    // Cache ni optimistic yangilash
    queryClient.setQueryData(['todos'], (old) => 
      old.map(todo => 
        todo.id === id ? { ...todo, completed } : todo
      )
    )
    
    // Context qaytarish (onError da ishlatiladi)
    return { previousTodos }
  },
  
  // Xatolik bo'lsa - rollback
  onError: (err, variables, context) => {
    // Oldingi qiymatga qaytarish
    queryClient.setQueryData(['todos'], context.previousTodos)
    
    alert('Xatolik yuz berdi. O\'zgarishlar bekor qilindi.')
  },
  
  // Har doim - server bilan sync
  onSettled: () => {
    queryClient.invalidateQueries({ queryKey: ['todos'] })
  }
})

function toggleTodo(todo) {
  toggleTodoMutation.mutate({ 
    id: todo.id, 
    completed: !todo.completed 
  })
}
</script>

<template>
  <ul class="todo-list">
    <li 
      v-for="todo in todos" 
      :key="todo.id"
      :class="{ completed: todo.completed }"
    >
      <input 
        type="checkbox"
        :checked="todo.completed"
        @change="toggleTodo(todo)"
      />
      <span>{{ todo.title }}</span>
    </li>
  </ul>
</template>
```

---

## 🔄 Infinite Queries - Cheksiz Scroll

```vue
<script setup>
import { useInfiniteQuery } from '@tanstack/vue-query'
import { productService } from '@/services'

const {
  data,
  fetchNextPage,
  hasNextPage,
  isFetchingNextPage,
  isLoading
} = useInfiniteQuery({
  queryKey: ['products', 'infinite'],
  
  queryFn: async ({ pageParam = 1 }) => {
    const response = await productService.getAll({
      page: pageParam,
      limit: 20
    })
    return response.data
  },
  
  // Keyingi sahifa parametrini aniqlash
  getNextPageParam: (lastPage, allPages) => {
    // Agar oxirgi sahifada 20 ta element bo'lsa, keyingi sahifa bor
    if (lastPage.length === 20) {
      return allPages.length + 1
    }
    return undefined // Boshqa sahifa yo'q
  },
  
  // Oldingi sahifa (agar kerak bo'lsa)
  getPreviousPageParam: (firstPage, allPages) => {
    if (allPages.length > 1) {
      return allPages.length - 1
    }
    return undefined
  }
})

// Barcha sahifalarni bitta array ga birlashtirish
const allProducts = computed(() => 
  data.value?.pages.flatMap(page => page) ?? []
)

// Intersection Observer bilan auto-load
const loadMoreRef = ref(null)

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      if (entries[0].isIntersecting && hasNextPage.value) {
        fetchNextPage()
      }
    },
    { threshold: 0.1 }
  )
  
  if (loadMoreRef.value) {
    observer.observe(loadMoreRef.value)
  }
  
  onUnmounted(() => observer.disconnect())
})
</script>

<template>
  <div class="products-infinite">
    <div v-if="isLoading" class="loading">
      Yuklanmoqda...
    </div>
    
    <div v-else class="products-grid">
      <div 
        v-for="product in allProducts" 
        :key="product.id"
        class="product-card"
      >
        <img :src="product.image" :alt="product.name" />
        <h3>{{ product.name }}</h3>
        <p>${{ product.price }}</p>
      </div>
    </div>
    
    <!-- Load more trigger -->
    <div ref="loadMoreRef" class="load-more">
      <span v-if="isFetchingNextPage">⏳ Yuklanmoqda...</span>
      <span v-else-if="!hasNextPage">Barchasi yuklandi ✅</span>
    </div>
  </div>
</template>
```

---

## 🎯 Xulosa

| Tushuncha | Tavsif |
|-----------|--------|
| `useQuery` | Ma'lumot olish (GET) |
| `useMutation` | Ma'lumot o'zgartirish (POST, PUT, DELETE) |
| `useInfiniteQuery` | Pagination / Infinite scroll |
| `queryKey` | Cache kaliti |
| `staleTime` | Ma'lumot qancha vaqt fresh |
| `gcTime` | Cache qancha vaqt saqlanadi |
| `invalidateQueries` | Cache ni yangilash |
| `setQueryData` | Cache ni to'g'ridan-to'g'ri o'zgartirish |
| Optimistic updates | Server javobini kutmasdan UI yangilash |

---

## 🔗 Keyingi Mavzu

[32-Kun: WebSocket va Real-time →](./32-websocket-realtime.md)
