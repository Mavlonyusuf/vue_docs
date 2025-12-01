# 📘 20-Kun: Built-in Components

> **Maqsad:** Vue.js ning o'rnatilgan componentlarini o'rganish
> **Vaqt:** 2-3 soat
> **Darajasi:** O'rta

---

## 📋 Built-in Components

1. `<Transition>` - Animatsiyalar
2. `<TransitionGroup>` - List animatsiyalar
3. `<KeepAlive>` - Component caching
4. `<Teleport>` - DOM portal
5. `<Suspense>` - Async components

---

## 💾 1. KeepAlive

Component ni cache qilish - state saqlanadi:

```vue
<script setup>
import { ref, shallowRef } from 'vue'
import TabA from './TabA.vue'
import TabB from './TabB.vue'
import TabC from './TabC.vue'

const tabs = { TabA, TabB, TabC }
const currentTab = ref('TabA')
</script>

<template>
  <div class="tabs">
    <button 
      v-for="(_, name) in tabs" 
      :key="name"
      @click="currentTab = name"
      :class="{ active: currentTab === name }"
    >
      {{ name }}
    </button>
  </div>
  
  <!-- KeepAlive - component state saqlanadi -->
  <KeepAlive>
    <component :is="tabs[currentTab]" />
  </KeepAlive>
</template>
```

### include/exclude

```vue
<template>
  <!-- Faqat belgilangan componentlarni cache qilish -->
  <KeepAlive include="TabA,TabB">
    <component :is="currentTab" />
  </KeepAlive>
  
  <!-- Regex bilan -->
  <KeepAlive :include="/Tab[AB]/">
    <component :is="currentTab" />
  </KeepAlive>
  
  <!-- Array bilan -->
  <KeepAlive :include="['TabA', 'TabB']">
    <component :is="currentTab" />
  </KeepAlive>
  
  <!-- exclude - cache qilmaslik -->
  <KeepAlive exclude="TabC">
    <component :is="currentTab" />
  </KeepAlive>
  
  <!-- max - maksimum cache soni -->
  <KeepAlive :max="5">
    <component :is="currentTab" />
  </KeepAlive>
</template>
```

### Lifecycle Hooks

```vue
<script setup>
import { onActivated, onDeactivated } from 'vue'

// KeepAlive component faollashganda
onActivated(() => {
  console.log('Component activated!')
  // Ma'lumotlarni yangilash
})

// KeepAlive component deaktivlashganda
onDeactivated(() => {
  console.log('Component deactivated!')
  // Cleanup
})
</script>
```

---

## 🚀 2. Teleport

DOM ning boshqa joyiga render qilish:

```vue
<script setup>
import { ref } from 'vue'

const showModal = ref(false)
</script>

<template>
  <button @click="showModal = true">Modal ochish</button>
  
  <!-- body ga teleport qilish -->
  <Teleport to="body">
    <div v-if="showModal" class="modal-overlay">
      <div class="modal">
        <h2>Modal Title</h2>
        <p>Modal content...</p>
        <button @click="showModal = false">Yopish</button>
      </div>
    </div>
  </Teleport>
</template>

<style>
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal {
  background: white;
  padding: 24px;
  border-radius: 12px;
  min-width: 300px;
}
</style>
```

### Teleport to Different Targets

```vue
<template>
  <!-- ID bo'yicha -->
  <Teleport to="#modals">
    <Modal />
  </Teleport>
  
  <!-- Class bo'yicha -->
  <Teleport to=".notifications">
    <Notification />
  </Teleport>
  
  <!-- body ga -->
  <Teleport to="body">
    <Tooltip />
  </Teleport>
  
  <!-- Disabled -->
  <Teleport to="body" :disabled="isMobile">
    <Sidebar />
  </Teleport>
</template>
```

---

## ⏳ 3. Suspense

Async componentlar uchun loading state:

```vue
<script setup>
import { defineAsyncComponent } from 'vue'

// Async component
const AsyncComponent = defineAsyncComponent(() => 
  import('./HeavyComponent.vue')
)
</script>

<template>
  <Suspense>
    <!-- Default slot - async content -->
    <template #default>
      <AsyncComponent />
    </template>
    
    <!-- Fallback slot - loading state -->
    <template #fallback>
      <div class="loading">
        ⏳ Yuklanmoqda...
      </div>
    </template>
  </Suspense>
</template>
```

### Async Setup

```vue
<!-- AsyncUserProfile.vue -->
<script setup>
// Top-level await - Suspense kerak!
const response = await fetch('/api/user')
const user = await response.json()
</script>

<template>
  <div class="profile">
    <h1>{{ user.name }}</h1>
    <p>{{ user.email }}</p>
  </div>
</template>
```

```vue
<!-- Parent.vue -->
<template>
  <Suspense>
    <AsyncUserProfile />
    
    <template #fallback>
      <ProfileSkeleton />
    </template>
  </Suspense>
</template>
```

### Error Handling

```vue
<script setup>
import { onErrorCaptured, ref } from 'vue'

const error = ref(null)

onErrorCaptured((e) => {
  error.value = e
  return false // Propagation to'xtatish
})
</script>

<template>
  <div v-if="error" class="error">
    ❌ Xato: {{ error.message }}
  </div>
  
  <Suspense v-else>
    <AsyncComponent />
    <template #fallback>Loading...</template>
  </Suspense>
</template>
```

---

## 🔄 4. Async Components

```javascript
import { defineAsyncComponent } from 'vue'

// Oddiy
const AsyncComp = defineAsyncComponent(() =>
  import('./components/MyComponent.vue')
)

// Options bilan
const AsyncCompWithOptions = defineAsyncComponent({
  loader: () => import('./components/MyComponent.vue'),
  loadingComponent: LoadingSpinner,
  errorComponent: ErrorDisplay,
  delay: 200, // Loading ko'rsatishdan oldin kutish
  timeout: 3000 // Timeout
})
```

---

## 💡 Amaliy Misol: Dashboard

```vue
<script setup>
import { ref, defineAsyncComponent } from 'vue'

const currentView = ref('overview')

// Lazy load components
const views = {
  overview: defineAsyncComponent(() => import('./views/Overview.vue')),
  analytics: defineAsyncComponent(() => import('./views/Analytics.vue')),
  settings: defineAsyncComponent(() => import('./views/Settings.vue'))
}
</script>

<template>
  <div class="dashboard">
    <nav>
      <button @click="currentView = 'overview'">Overview</button>
      <button @click="currentView = 'analytics'">Analytics</button>
      <button @click="currentView = 'settings'">Settings</button>
    </nav>
    
    <main>
      <KeepAlive :max="3">
        <Suspense>
          <component :is="views[currentView]" />
          
          <template #fallback>
            <div class="skeleton">Loading...</div>
          </template>
        </Suspense>
      </KeepAlive>
    </main>
    
    <!-- Notifications - Teleport -->
    <Teleport to="body">
      <div class="notifications">
        <Notification v-for="n in notifications" :key="n.id" :data="n" />
      </div>
    </Teleport>
  </div>
</template>
```

---

## 📝 Xulosa

| Component | Maqsad |
|-----------|--------|
| `<KeepAlive>` | Component caching |
| `<Teleport>` | DOM portal |
| `<Suspense>` | Async loading |
| `defineAsyncComponent` | Lazy loading |

---

## 🔗 Keyingi Mavzu

[21-Kun: Async Components va Suspense (Chuqur) →](./21-async-suspense.md)
