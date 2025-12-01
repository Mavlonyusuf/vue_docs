# 📘 30-Kun: API Integration

> **Maqsad:** Vue.js da API bilan ishlashni to'liq o'rganish
> **Vaqt:** 2-3 soat
> **Darajasi:** O'rta-Yuqori

---

## 📋 Mundarija

1. [Fetch API](#-1-fetch-api)
2. [Axios](#-2-axios)
3. [Error Handling](#-3-error-handling)
4. [Loading States](#-4-loading-states)
5. [Composable Pattern](#-5-composable-pattern)

---

## 🎯 1. Fetch API

### Asosiy Fetch

```vue
<script setup>
import { ref, onMounted } from 'vue'

const users = ref([])
const isLoading = ref(false)
const error = ref(null)

async function fetchUsers() {
  isLoading.value = true
  error.value = null
  
  try {
    const response = await fetch('https://jsonplaceholder.typicode.com/users')
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`)
    }
    
    users.value = await response.json()
  } catch (e) {
    error.value = e.message
  } finally {
    isLoading.value = false
  }
}

onMounted(() => {
  fetchUsers()
})
</script>

<template>
  <div>
    <div v-if="isLoading">Yuklanmoqda...</div>
    <div v-else-if="error">Xato: {{ error }}</div>
    <ul v-else>
      <li v-for="user in users" :key="user.id">
        {{ user.name }}
      </li>
    </ul>
  </div>
</template>
```

### POST Request

```javascript
async function createUser(userData) {
  const response = await fetch('https://api.example.com/users', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${token}`
    },
    body: JSON.stringify(userData)
  })
  
  if (!response.ok) {
    throw new Error('Failed to create user')
  }
  
  return response.json()
}
```

---

## 📦 2. Axios

### O'rnatish

```bash
npm install axios
```

### Axios Instance

```javascript
// src/api/axios.js
import axios from 'axios'

const api = axios.create({
  baseURL: 'https://api.example.com',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json'
  }
})

// Request interceptor
api.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('token')
    if (token) {
      config.headers.Authorization = `Bearer ${token}`
    }
    return config
  },
  (error) => Promise.reject(error)
)

// Response interceptor
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Logout yoki refresh token
      localStorage.removeItem('token')
      window.location.href = '/login'
    }
    return Promise.reject(error)
  }
)

export default api
```

### Ishlatish

```javascript
import api from '@/api/axios'

// GET
const { data } = await api.get('/users')

// POST
const { data } = await api.post('/users', { name: 'Ali' })

// PUT
const { data } = await api.put('/users/1', { name: 'Vali' })

// DELETE
await api.delete('/users/1')
```

---

## 🔄 5. Composable Pattern

### useFetch Composable

```javascript
// composables/useFetch.js
import { ref, watchEffect, toValue } from 'vue'

export function useFetch(url) {
  const data = ref(null)
  const error = ref(null)
  const isLoading = ref(false)
  
  async function fetchData() {
    isLoading.value = true
    error.value = null
    
    try {
      const response = await fetch(toValue(url))
      if (!response.ok) throw new Error('Network error')
      data.value = await response.json()
    } catch (e) {
      error.value = e.message
    } finally {
      isLoading.value = false
    }
  }
  
  watchEffect(() => {
    fetchData()
  })
  
  return { data, error, isLoading, refetch: fetchData }
}
```

### Ishlatish

```vue
<script setup>
import { useFetch } from '@/composables/useFetch'

const { data: users, error, isLoading } = useFetch('/api/users')
</script>

<template>
  <div v-if="isLoading">Yuklanmoqda...</div>
  <div v-else-if="error">{{ error }}</div>
  <ul v-else>
    <li v-for="user in users" :key="user.id">{{ user.name }}</li>
  </ul>
</template>
```

---

## 📝 Xulosa

| Usul | Qachon |
|------|--------|
| Fetch | Oddiy so'rovlar |
| Axios | Murakkab loyihalar |
| Composable | Qayta ishlatish |

---

## 🔗 Keyingi Mavzu

[31-Kun: Error Handling va Loading States →](./31-error-loading.md)
