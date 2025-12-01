# 📘 12-Kun: Provide/Inject va Component Lifecycle

> **Maqsad:** Chuqur component aloqasi va lifecycle hooks ni tushunish
> **Vaqt:** 2-3 soat
> **Darajasi:** O'rta

---

## 📋 Mundarija

1. [Provide/Inject Nima?](#-1-provideinject-nima)
2. [Provide](#-2-provide)
3. [Inject](#-3-inject)
4. [Component Lifecycle](#-4-component-lifecycle)
5. [Lifecycle Hooks](#-5-lifecycle-hooks)

---

## 🎯 1. Provide/Inject Nima?

### Muammo: Props Drilling

```
App
└── Parent
    └── Child
        └── GrandChild
            └── GreatGrandChild  ← Bu yerda data kerak!

Props bilan: App → Parent → Child → GrandChild → GreatGrandChild
Har bir darajada props uzatish kerak! 😰
```

### Yechim: Provide/Inject

```
App (provide)
└── Parent
    └── Child
        └── GrandChild
            └── GreatGrandChild (inject)  ← To'g'ridan-to'g'ri oladi!
```

---

## 📤 2. Provide

```vue
<!-- App.vue (Ancestor) -->
<script setup>
import { ref, provide } from 'vue'

// Oddiy qiymat
provide('appName', 'My App')

// Reactive qiymat
const theme = ref('light')
provide('theme', theme)

// Object
const user = ref({ name: 'Ali', role: 'admin' })
provide('user', user)

// Funksiya
function toggleTheme() {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
}
provide('toggleTheme', toggleTheme)
</script>
```

---

## 📥 3. Inject

```vue
<!-- DeepChild.vue (Descendant) -->
<script setup>
import { inject } from 'vue'

// Oddiy inject
const appName = inject('appName')

// Default qiymat bilan
const theme = inject('theme', 'light')

// Reactive qiymat
const user = inject('user')

// Funksiya
const toggleTheme = inject('toggleTheme')
</script>

<template>
  <div :class="theme">
    <h1>{{ appName }}</h1>
    <p>User: {{ user.name }}</p>
    <button @click="toggleTheme">Toggle Theme</button>
  </div>
</template>
```

---

## 🔄 4. Component Lifecycle

```
┌─────────────────────────────────────────────────────────────┐
│                    COMPONENT LIFECYCLE                      │
│                                                             │
│   ┌─────────────┐                                           │
│   │   CREATE    │  ← Component yaratilmoqda                 │
│   └──────┬──────┘                                           │
│          │                                                  │
│          ▼                                                  │
│   ┌─────────────┐                                           │
│   │   MOUNT     │  ← DOM ga qo'shilmoqda                    │
│   └──────┬──────┘                                           │
│          │                                                  │
│          ▼                                                  │
│   ┌─────────────┐                                           │
│   │   UPDATE    │  ← Reactive data o'zgardi                 │
│   └──────┬──────┘                                           │
│          │                                                  │
│          ▼                                                  │
│   ┌─────────────┐                                           │
│   │   UNMOUNT   │  ← DOM dan olib tashlanmoqda              │
│   └─────────────┘                                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🪝 5. Lifecycle Hooks

```vue
<script setup>
import { 
  onBeforeMount,
  onMounted,
  onBeforeUpdate,
  onUpdated,
  onBeforeUnmount,
  onUnmounted
} from 'vue'

// DOM ga qo'shilishdan OLDIN
onBeforeMount(() => {
  console.log('Component mount bo\'lishdan oldin')
  // DOM hali mavjud emas!
})

// DOM ga qo'shilgandan KEYIN
onMounted(() => {
  console.log('Component mount bo\'ldi!')
  // DOM mavjud - API call, DOM manipulation
  fetchData()
  setupEventListeners()
})

// Yangilanishdan OLDIN
onBeforeUpdate(() => {
  console.log('Component yangilanishdan oldin')
})

// Yangilangandan KEYIN
onUpdated(() => {
  console.log('Component yangilandi!')
})

// Unmount bo'lishdan OLDIN
onBeforeUnmount(() => {
  console.log('Component unmount bo\'lishdan oldin')
  // Cleanup - event listeners, timers
})

// Unmount bo'lgandan KEYIN
onUnmounted(() => {
  console.log('Component unmount bo\'ldi!')
  // Final cleanup
})
</script>
```

### Amaliy Misol

```vue
<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const data = ref(null)
const isLoading = ref(true)
const error = ref(null)

// Timer
let intervalId = null

onMounted(async () => {
  // API call
  try {
    const response = await fetch('/api/data')
    data.value = await response.json()
  } catch (e) {
    error.value = e.message
  } finally {
    isLoading.value = false
  }
  
  // Timer boshlash
  intervalId = setInterval(() => {
    console.log('Tick...')
  }, 1000)
  
  // Event listener
  window.addEventListener('resize', handleResize)
})

onUnmounted(() => {
  // Timer tozalash
  if (intervalId) {
    clearInterval(intervalId)
  }
  
  // Event listener olib tashlash
  window.removeEventListener('resize', handleResize)
})

function handleResize() {
  console.log('Window resized')
}
</script>
```

---

## 📝 Xulosa

| Hook | Qachon | Ishlatish |
|------|--------|-----------|
| `onMounted` | DOM tayyor | API call, DOM access |
| `onUnmounted` | Component o'chirildi | Cleanup |
| `onUpdated` | Re-render bo'ldi | DOM o'zgarishlarini kuzatish |

---

## 🔗 Keyingi Mavzu

[13-Kun: Composables →](./13-composables.md)
