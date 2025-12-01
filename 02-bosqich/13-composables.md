# 📘 13-Kun: Composables Pattern

> **Maqsad:** Vue.js Composables - qayta ishlatilishi mumkin logika
> **Vaqt:** 2-3 soat
> **Darajasi:** O'rta-Yuqori

---

## 📋 Mundarija

1. [Composable Nima?](#-1-composable-nima)
2. [Composable Yaratish](#-2-composable-yaratish)
3. [Amaliy Composables](#-3-amaliy-composables)
4. [Best Practices](#-4-best-practices)

---

## 🎯 1. Composable Nima?

### Hayotiy Misol

Tasavvur qiling, siz **oshxonada** ishlaysiz:
- Har safar salat tayyorlaganingizda sabzavotlarni yuvish kerak
- Har safar go'sht tayyorlaganingizda go'shtni yuvish kerak
- **"Yuvish"** - bu qayta ishlatiladigan jarayon!

Composable - bu **qayta ishlatiladigan logika**.

### Composable = Reusable Logic

```javascript
// composables/useCounter.js
import { ref } from 'vue'

export function useCounter(initialValue = 0) {
  const count = ref(initialValue)
  
  function increment() {
    count.value++
  }
  
  function decrement() {
    count.value--
  }
  
  function reset() {
    count.value = initialValue
  }
  
  return {
    count,
    increment,
    decrement,
    reset
  }
}
```

```vue
<!-- Ishlatish -->
<script setup>
import { useCounter } from './composables/useCounter'

const { count, increment, decrement, reset } = useCounter(10)
</script>

<template>
  <div>
    <p>Count: {{ count }}</p>
    <button @click="increment">+</button>
    <button @click="decrement">-</button>
    <button @click="reset">Reset</button>
  </div>
</template>
```

---

## 🔧 2. Composable Yaratish

### Naming Convention

```javascript
// ✅ TO'G'RI - "use" bilan boshlanadi
useCounter()
useFetch()
useLocalStorage()
useMouse()

// ❌ XATO
counter()
fetchData()
localStorage()
```

### Asosiy Struktura

```javascript
// composables/useExample.js
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'

export function useExample(options = {}) {
  // 1. State
  const state = ref(null)
  const isLoading = ref(false)
  const error = ref(null)
  
  // 2. Computed
  const isEmpty = computed(() => !state.value)
  
  // 3. Methods
  function doSomething() {
    // ...
  }
  
  // 4. Watchers
  watch(state, (newVal) => {
    console.log('State changed:', newVal)
  })
  
  // 5. Lifecycle
  onMounted(() => {
    // Setup
  })
  
  onUnmounted(() => {
    // Cleanup
  })
  
  // 6. Return
  return {
    // State
    state,
    isLoading,
    error,
    // Computed
    isEmpty,
    // Methods
    doSomething
  }
}
```

---

## 💡 3. Amaliy Composables

### useFetch - API Calls

```javascript
// composables/useFetch.js
import { ref, watchEffect } from 'vue'

export function useFetch(url) {
  const data = ref(null)
  const error = ref(null)
  const isLoading = ref(false)
  
  async function fetchData() {
    isLoading.value = true
    error.value = null
    
    try {
      const response = await fetch(url.value || url)
      if (!response.ok) throw new Error('Network error')
      data.value = await response.json()
    } catch (e) {
      error.value = e.message
    } finally {
      isLoading.value = false
    }
  }
  
  // Agar url ref bo'lsa, o'zgarishlarni kuzatish
  if (typeof url === 'object' && url.value !== undefined) {
    watchEffect(() => {
      if (url.value) fetchData()
    })
  } else {
    fetchData()
  }
  
  return { data, error, isLoading, refetch: fetchData }
}
```

### useLocalStorage - Persistence

```javascript
// composables/useLocalStorage.js
import { ref, watch } from 'vue'

export function useLocalStorage(key, defaultValue) {
  // LocalStorage dan o'qish
  const stored = localStorage.getItem(key)
  const value = ref(stored ? JSON.parse(stored) : defaultValue)
  
  // O'zgarishlarni saqlash
  watch(value, (newValue) => {
    localStorage.setItem(key, JSON.stringify(newValue))
  }, { deep: true })
  
  // Tozalash funksiyasi
  function remove() {
    localStorage.removeItem(key)
    value.value = defaultValue
  }
  
  return { value, remove }
}
```

### useMouse - Mouse Tracking

```javascript
// composables/useMouse.js
import { ref, onMounted, onUnmounted } from 'vue'

export function useMouse() {
  const x = ref(0)
  const y = ref(0)
  
  function update(event) {
    x.value = event.clientX
    y.value = event.clientY
  }
  
  onMounted(() => {
    window.addEventListener('mousemove', update)
  })
  
  onUnmounted(() => {
    window.removeEventListener('mousemove', update)
  })
  
  return { x, y }
}
```

### useDebounce - Performance

```javascript
// composables/useDebounce.js
import { ref, watch } from 'vue'

export function useDebounce(value, delay = 300) {
  const debouncedValue = ref(value.value)
  let timeout = null
  
  watch(value, (newValue) => {
    if (timeout) clearTimeout(timeout)
    
    timeout = setTimeout(() => {
      debouncedValue.value = newValue
    }, delay)
  })
  
  return debouncedValue
}
```

### Ishlatish

```vue
<script setup>
import { ref, computed } from 'vue'
import { useFetch } from './composables/useFetch'
import { useLocalStorage } from './composables/useLocalStorage'
import { useMouse } from './composables/useMouse'
import { useDebounce } from './composables/useDebounce'

// useFetch
const { data: users, isLoading, error } = useFetch('/api/users')

// useLocalStorage
const { value: theme } = useLocalStorage('theme', 'light')

// useMouse
const { x, y } = useMouse()

// useDebounce
const searchQuery = ref('')
const debouncedSearch = useDebounce(searchQuery, 500)
</script>

<template>
  <div :class="theme">
    <p>Mouse: {{ x }}, {{ y }}</p>
    
    <input v-model="searchQuery" placeholder="Qidirish...">
    <p>Debounced: {{ debouncedSearch }}</p>
    
    <div v-if="isLoading">Yuklanmoqda...</div>
    <div v-else-if="error">Xato: {{ error }}</div>
    <ul v-else>
      <li v-for="user in users" :key="user.id">{{ user.name }}</li>
    </ul>
  </div>
</template>
```

---

## ✅ 4. Best Practices

### 1. Naming

```javascript
// ✅ "use" bilan boshlang
export function useCounter() {}
export function useFetch() {}

// ✅ Aniq nom bering
export function useUserAuthentication() {}
export function useShoppingCart() {}
```

### 2. Return Object

```javascript
// ✅ Object qaytaring (destructuring uchun)
return { count, increment, decrement }

// ❌ Array qaytarmang (Vue convention emas)
return [count, increment, decrement]
```

### 3. Cleanup

```javascript
// ✅ Har doim cleanup qiling
onUnmounted(() => {
  clearInterval(intervalId)
  window.removeEventListener('resize', handler)
})
```

---

## 📝 Xulosa

| Xususiyat | Composable |
|-----------|------------|
| Maqsad | Qayta ishlatiladigan logika |
| Naming | `use` bilan boshlanadi |
| Return | Object (state, methods) |
| Lifecycle | Hooks ishlatish mumkin |

---

## 🔗 Keyingi Mavzu

[14-Kun: Loyiha - UI Component Library →](./14-project-ui-library.md)
