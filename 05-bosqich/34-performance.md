# 📘 34-Kun: Performance Optimization - Ilovani Tezlashtirish

## 🎯 Bugungi Maqsad

Bugun Vue ilovalarni tezlashtirish usullarini o'rganamiz:
- Core Web Vitals
- Lazy Loading va Code Splitting
- Virtual Scrolling
- Memoization va Caching
- Bundle Optimization
- Image Optimization

---

## 🤔 Nima Uchun Performance Muhim?

**Statistika:**
- 53% foydalanuvchilar 3 soniyadan ko'p yuklanadigan saytni tark etadi
- Har 1 soniya kechikish = 7% konversiya yo'qotish
- Google SEO da tezlikni hisobga oladi

**Yomon Performance:**
```
Foydalanuvchi saytga kirdi
    ↓
5 soniya oq ekran
    ↓
Foydalanuvchi ketdi 😔
```

**Yaxshi Performance:**
```
Foydalanuvchi saytga kirdi
    ↓
0.5 soniyada asosiy kontent
    ↓
Foydalanuvchi qoldi va xarid qildi 🎉
```

---

## 📊 Core Web Vitals

Google ning asosiy performance metrikalari:

### LCP (Largest Contentful Paint)
Eng katta element qachon ko'rinadi?
- ✅ Yaxshi: < 2.5 soniya
- ⚠️ O'rtacha: 2.5 - 4 soniya
- ❌ Yomon: > 4 soniya

### FID (First Input Delay)
Birinchi interaksiyaga javob vaqti
- ✅ Yaxshi: < 100ms
- ⚠️ O'rtacha: 100 - 300ms
- ❌ Yomon: > 300ms

### CLS (Cumulative Layout Shift)
Sahifa qanchalik "sakraydi"?
- ✅ Yaxshi: < 0.1
- ⚠️ O'rtacha: 0.1 - 0.25
- ❌ Yomon: > 0.25

### Performance O'lchash

```javascript
// src/utils/performance.js

// Web Vitals kutubxonasi
import { onLCP, onFID, onCLS, onTTFB, onINP } from 'web-vitals'

export function measureWebVitals() {
  onLCP((metric) => {
    console.log('LCP:', metric.value, 'ms')
    sendToAnalytics('LCP', metric)
  })
  
  onFID((metric) => {
    console.log('FID:', metric.value, 'ms')
    sendToAnalytics('FID', metric)
  })
  
  onCLS((metric) => {
    console.log('CLS:', metric.value)
    sendToAnalytics('CLS', metric)
  })
  
  onTTFB((metric) => {
    console.log('TTFB:', metric.value, 'ms')
    sendToAnalytics('TTFB', metric)
  })
  
  onINP((metric) => {
    console.log('INP:', metric.value, 'ms')
    sendToAnalytics('INP', metric)
  })
}

function sendToAnalytics(name, metric) {
  // Google Analytics yoki boshqa service ga yuborish
  if (window.gtag) {
    window.gtag('event', name, {
      value: Math.round(metric.value),
      metric_id: metric.id,
      metric_delta: metric.delta
    })
  }
}
```

---

## ⚡ Lazy Loading Components

### defineAsyncComponent

```javascript
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'

const routes = [
  {
    path: '/',
    name: 'home',
    // ✅ Lazy loading - faqat kerak bo'lganda yuklanadi
    component: () => import('@/views/HomeView.vue')
  },
  {
    path: '/dashboard',
    name: 'dashboard',
    component: () => import('@/views/DashboardView.vue')
  },
  {
    path: '/settings',
    name: 'settings',
    component: () => import('@/views/SettingsView.vue')
  }
]
```

### Loading va Error States bilan

```vue
<script setup>
import { defineAsyncComponent } from 'vue'
import LoadingSpinner from '@/components/LoadingSpinner.vue'
import ErrorComponent from '@/components/ErrorComponent.vue'

// Og'ir component ni lazy load qilish
const HeavyChart = defineAsyncComponent({
  // Yuklanadigan component
  loader: () => import('@/components/HeavyChart.vue'),
  
  // Yuklanayotganda ko'rsatiladi
  loadingComponent: LoadingSpinner,
  
  // Xatolik bo'lsa ko'rsatiladi
  errorComponent: ErrorComponent,
  
  // Loading ko'rsatishdan oldin kutish (ms)
  // Tez yuklanuvchi componentlar uchun loading ko'rinmasligi uchun
  delay: 200,
  
  // Timeout - shu vaqtdan keyin error ko'rsatiladi
  timeout: 10000,
  
  // Suspensible - Suspense bilan ishlash
  suspensible: false,
  
  // Xatolikda nima qilish
  onError(error, retry, fail, attempts) {
    if (attempts <= 3) {
      // 3 marta qayta urinish
      retry()
    } else {
      fail()
    }
  }
})
</script>

<template>
  <div class="dashboard">
    <h1>Dashboard</h1>
    
    <!-- Lazy loaded component -->
    <HeavyChart :data="chartData" />
  </div>
</template>
```

### Conditional Lazy Loading

```vue
<script setup>
import { ref, defineAsyncComponent, shallowRef } from 'vue'

// Component larni oldindan import qilmaslik
const componentMap = {
  chart: () => import('@/components/ChartComponent.vue'),
  table: () => import('@/components/TableComponent.vue'),
  map: () => import('@/components/MapComponent.vue')
}

const activeComponent = shallowRef(null)
const activeType = ref('chart')

// Faqat kerak bo'lganda yuklash
async function loadComponent(type) {
  activeType.value = type
  const loader = componentMap[type]
  
  if (loader) {
    const module = await loader()
    activeComponent.value = module.default
  }
}
</script>

<template>
  <div>
    <div class="tabs">
      <button 
        v-for="type in ['chart', 'table', 'map']"
        :key="type"
        @click="loadComponent(type)"
        :class="{ active: activeType === type }"
      >
        {{ type }}
      </button>
    </div>
    
    <component :is="activeComponent" v-if="activeComponent" />
  </div>
</template>
```


---

## 📦 Code Splitting

### Vite Manual Chunks

```javascript
// vite.config.js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  
  build: {
    // Chunk size warning limit
    chunkSizeWarningLimit: 500,
    
    rollupOptions: {
      output: {
        // Manual chunk splitting
        manualChunks: {
          // Vue core - alohida chunk
          'vue-vendor': ['vue', 'vue-router', 'pinia'],
          
          // UI kutubxonalar
          'ui-vendor': ['@headlessui/vue', 'lucide-vue-next'],
          
          // Utility kutubxonalar
          'utils': ['lodash-es', 'date-fns', 'axios'],
          
          // Chart kutubxonalar (og'ir)
          'charts': ['chart.js', 'vue-chartjs']
        },
        
        // Chunk nomlash
        chunkFileNames: 'js/[name]-[hash].js',
        entryFileNames: 'js/[name]-[hash].js',
        assetFileNames: 'assets/[name]-[hash].[ext]'
      }
    }
  }
})
```

### Dynamic Import bilan Chunk Nomlash

```javascript
// Webpack magic comments (Vite da ham ishlaydi)
const AdminModule = () => import(
  /* webpackChunkName: "admin" */
  '@/views/admin/AdminView.vue'
)

const UserModule = () => import(
  /* webpackChunkName: "user" */
  '@/views/user/UserView.vue'
)

// Route-based chunking
const routes = [
  {
    path: '/admin',
    component: () => import('@/views/admin/AdminLayout.vue'),
    children: [
      {
        path: '',
        component: () => import('@/views/admin/Dashboard.vue')
      },
      {
        path: 'users',
        component: () => import('@/views/admin/Users.vue')
      },
      {
        path: 'settings',
        component: () => import('@/views/admin/Settings.vue')
      }
    ]
  }
]
```

---

## 📜 Virtual Scrolling

Katta ro'yxatlar (1000+ element) uchun virtual scrolling ishlatish kerak.

### vue-virtual-scroller

```bash
npm install vue-virtual-scroller
```

```vue
<!-- src/components/VirtualList.vue -->
<script setup>
import { ref, onMounted } from 'vue'
import { RecycleScroller } from 'vue-virtual-scroller'
import 'vue-virtual-scroller/dist/vue-virtual-scroller.css'

// 10,000 ta element
const items = ref([])

onMounted(() => {
  // Katta ma'lumot generatsiya qilish
  items.value = Array.from({ length: 10000 }, (_, index) => ({
    id: index + 1,
    name: `Item ${index + 1}`,
    description: `This is item number ${index + 1}`,
    price: Math.floor(Math.random() * 1000),
    category: ['Electronics', 'Clothing', 'Books'][index % 3]
  }))
})
</script>

<template>
  <div class="virtual-list-container">
    <h2>10,000 ta element (Virtual Scrolling)</h2>
    
    <RecycleScroller
      class="scroller"
      :items="items"
      :item-size="80"
      key-field="id"
      v-slot="{ item, index }"
    >
      <div class="item" :class="{ even: index % 2 === 0 }">
        <div class="item-id">#{{ item.id }}</div>
        <div class="item-content">
          <h3>{{ item.name }}</h3>
          <p>{{ item.description }}</p>
          <span class="category">{{ item.category }}</span>
          <span class="price">${{ item.price }}</span>
        </div>
      </div>
    </RecycleScroller>
  </div>
</template>

<style scoped>
.virtual-list-container {
  height: 100vh;
  display: flex;
  flex-direction: column;
}

.scroller {
  flex: 1;
  overflow-y: auto;
}

.item {
  height: 80px;
  display: flex;
  align-items: center;
  padding: 0 1rem;
  border-bottom: 1px solid #eee;
}

.item.even {
  background: #f9f9f9;
}

.item-id {
  width: 60px;
  font-weight: bold;
  color: #666;
}

.item-content {
  flex: 1;
}

.item-content h3 {
  margin: 0;
  font-size: 1rem;
}

.item-content p {
  margin: 0.25rem 0;
  color: #666;
  font-size: 0.9rem;
}

.category {
  display: inline-block;
  padding: 0.2rem 0.5rem;
  background: #e8f5e9;
  border-radius: 4px;
  font-size: 0.8rem;
  margin-right: 0.5rem;
}

.price {
  font-weight: bold;
  color: #42b883;
}
</style>
```

### Dynamic Size Items

```vue
<script setup>
import { DynamicScroller, DynamicScrollerItem } from 'vue-virtual-scroller'

const messages = ref([/* chat messages */])
</script>

<template>
  <DynamicScroller
    :items="messages"
    :min-item-size="50"
    key-field="id"
    class="chat-scroller"
  >
    <template #default="{ item, index, active }">
      <DynamicScrollerItem
        :item="item"
        :active="active"
        :data-index="index"
      >
        <div class="message" :class="{ own: item.isOwn }">
          <p>{{ item.text }}</p>
          <span class="time">{{ item.time }}</span>
        </div>
      </DynamicScrollerItem>
    </template>
  </DynamicScroller>
</template>
```

---

## 💾 Memoization va Caching

### computed vs method

```vue
<script setup>
import { ref, computed } from 'vue'

const items = ref([/* 1000 ta element */])
const searchQuery = ref('')

// ✅ YAXSHI - computed (cached)
// Faqat items yoki searchQuery o'zgarganda qayta hisoblanadi
const filteredItems = computed(() => {
  console.log('Computing filtered items...')
  return items.value.filter(item => 
    item.name.toLowerCase().includes(searchQuery.value.toLowerCase())
  )
})

// ❌ YOMON - method (har safar qayta hisoblanadi)
// Template da har render da chaqiriladi
function getFilteredItems() {
  console.log('Method called...')
  return items.value.filter(item => 
    item.name.toLowerCase().includes(searchQuery.value.toLowerCase())
  )
}
</script>

<template>
  <div>
    <input v-model="searchQuery" placeholder="Qidirish..." />
    
    <!-- ✅ computed - cached -->
    <div v-for="item in filteredItems" :key="item.id">
      {{ item.name }}
    </div>
    
    <!-- ❌ method - har render da qayta hisoblanadi -->
    <!-- <div v-for="item in getFilteredItems()" :key="item.id"> -->
  </div>
</template>
```

### shallowRef va shallowReactive

```vue
<script setup>
import { ref, shallowRef, shallowReactive, triggerRef } from 'vue'

// ❌ ref - deep reactivity (og'ir obyektlar uchun sekin)
const deepData = ref({
  level1: {
    level2: {
      level3: {
        // ... 100 ta nested property
      }
    }
  }
})

// ✅ shallowRef - faqat .value o'zgarishini track qiladi
const shallowData = shallowRef({
  level1: {
    level2: {
      // Ichki o'zgarishlar track qilinmaydi
    }
  }
})

// Ichki o'zgarishni majburan trigger qilish
function updateDeepProperty() {
  shallowData.value.level1.level2.value = 'new value'
  triggerRef(shallowData) // Manual trigger
}

// Yoki yangi obyekt assign qilish
function replaceData() {
  shallowData.value = { ...shallowData.value, newProp: 'value' }
}

// shallowReactive - faqat top-level properties reactive
const state = shallowReactive({
  user: { name: 'Ali' }, // Bu ichki o'zgarishlar track qilinmaydi
  count: 0 // Bu track qilinadi
})
</script>
```

### v-once va v-memo

```vue
<template>
  <div>
    <!-- v-once: Faqat bir marta render, hech qachon yangilanmaydi -->
    <header v-once>
      <h1>{{ appTitle }}</h1>
      <p>{{ appDescription }}</p>
    </header>
    
    <!-- v-memo: Dependency o'zgargandagina qayta render -->
    <div 
      v-for="item in items" 
      :key="item.id"
      v-memo="[item.id, item.selected]"
    >
      <!-- Faqat item.id yoki item.selected o'zgarganda qayta render -->
      <ExpensiveComponent :item="item" />
    </div>
    
    <!-- v-memo bilan list optimization -->
    <ul>
      <li 
        v-for="user in users" 
        :key="user.id"
        v-memo="[user.name, user.avatar, selectedId === user.id]"
      >
        <img :src="user.avatar" />
        <span>{{ user.name }}</span>
        <span v-if="selectedId === user.id">✓</span>
      </li>
    </ul>
  </div>
</template>
```


---

## 📊 Bundle Optimization

### Bundle Analyzer

```bash
npm install -D rollup-plugin-visualizer
```

```javascript
// vite.config.js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import { visualizer } from 'rollup-plugin-visualizer'

export default defineConfig({
  plugins: [
    vue(),
    
    // Bundle analyzer
    visualizer({
      open: true, // Avtomatik ochish
      filename: 'dist/stats.html',
      gzipSize: true,
      brotliSize: true
    })
  ]
})
```

### Tree Shaking

```javascript
// ❌ YOMON - Butun kutubxona import
import _ from 'lodash'
const result = _.debounce(fn, 300)

// ✅ YAXSHI - Faqat kerakli funksiya
import { debounce } from 'lodash-es'
const result = debounce(fn, 300)

// ❌ YOMON - Butun icon set
import * as Icons from 'lucide-vue-next'

// ✅ YAXSHI - Faqat kerakli iconlar
import { Home, User, Settings } from 'lucide-vue-next'

// ❌ YOMON - Butun date-fns
import * as dateFns from 'date-fns'

// ✅ YAXSHI - Faqat kerakli funksiyalar
import { format, parseISO, differenceInDays } from 'date-fns'
```

### Compression

```javascript
// vite.config.js
import viteCompression from 'vite-plugin-compression'

export default defineConfig({
  plugins: [
    vue(),
    
    // Gzip compression
    viteCompression({
      algorithm: 'gzip',
      ext: '.gz'
    }),
    
    // Brotli compression (yanada yaxshi)
    viteCompression({
      algorithm: 'brotliCompress',
      ext: '.br'
    })
  ]
})
```

---

## 🖼️ Image Optimization

### Lazy Loading Images

```vue
<template>
  <div class="image-gallery">
    <!-- Native lazy loading -->
    <img 
      v-for="image in images"
      :key="image.id"
      :src="image.url"
      :alt="image.alt"
      loading="lazy"
      decoding="async"
    />
  </div>
</template>
```

### Responsive Images

```vue
<template>
  <picture>
    <!-- WebP format (zamonaviy brauzerlar) -->
    <source 
      type="image/webp"
      srcset="
        /images/hero-320.webp 320w,
        /images/hero-640.webp 640w,
        /images/hero-1280.webp 1280w
      "
      sizes="(max-width: 320px) 280px, (max-width: 640px) 600px, 1200px"
    />
    
    <!-- Fallback (eski brauzerlar) -->
    <img 
      src="/images/hero-1280.jpg"
      srcset="
        /images/hero-320.jpg 320w,
        /images/hero-640.jpg 640w,
        /images/hero-1280.jpg 1280w
      "
      sizes="(max-width: 320px) 280px, (max-width: 640px) 600px, 1200px"
      alt="Hero image"
      loading="lazy"
    />
  </picture>
</template>
```

### Image Component

```vue
<!-- src/components/OptimizedImage.vue -->
<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  src: { type: String, required: true },
  alt: { type: String, default: '' },
  width: { type: Number },
  height: { type: Number },
  lazy: { type: Boolean, default: true }
})

const isLoaded = ref(false)
const hasError = ref(false)

// Placeholder (blur yoki skeleton)
const placeholderStyle = computed(() => ({
  backgroundColor: '#f0f0f0',
  filter: isLoaded.value ? 'none' : 'blur(10px)',
  transition: 'filter 0.3s ease'
}))

function onLoad() {
  isLoaded.value = true
}

function onError() {
  hasError.value = true
}
</script>

<template>
  <div 
    class="image-wrapper"
    :style="{ 
      width: width ? `${width}px` : '100%',
      aspectRatio: width && height ? `${width}/${height}` : 'auto'
    }"
  >
    <!-- Placeholder -->
    <div v-if="!isLoaded && !hasError" class="placeholder" />
    
    <!-- Error state -->
    <div v-if="hasError" class="error-state">
      🖼️ Rasm yuklanmadi
    </div>
    
    <!-- Actual image -->
    <img
      v-show="!hasError"
      :src="src"
      :alt="alt"
      :width="width"
      :height="height"
      :loading="lazy ? 'lazy' : 'eager'"
      decoding="async"
      :style="placeholderStyle"
      @load="onLoad"
      @error="onError"
    />
  </div>
</template>

<style scoped>
.image-wrapper {
  position: relative;
  overflow: hidden;
}

.placeholder {
  position: absolute;
  inset: 0;
  background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
}

@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

.error-state {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
  background: #f5f5f5;
  color: #999;
}

img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
</style>
```

---

## 🔧 Vue DevTools Performance

```javascript
// main.js
const app = createApp(App)

// Development da performance tracking
if (import.meta.env.DEV) {
  app.config.performance = true
}

// Component render vaqtini o'lchash
// Vue DevTools > Performance tab da ko'rinadi
```

### Performance Composable

```javascript
// src/composables/usePerformance.js
import { onMounted, onUnmounted } from 'vue'

export function usePerformance(componentName) {
  let startTime
  
  onMounted(() => {
    startTime = performance.now()
    
    // Next tick da o'lchash
    requestAnimationFrame(() => {
      const endTime = performance.now()
      const duration = endTime - startTime
      
      if (import.meta.env.DEV) {
        console.log(`[Performance] ${componentName} mounted in ${duration.toFixed(2)}ms`)
        
        // Sekin component larni ogohlantirish
        if (duration > 100) {
          console.warn(`⚠️ ${componentName} is slow to mount (${duration.toFixed(2)}ms)`)
        }
      }
    })
  })
}

// Ishlatish
// setup() {
//   usePerformance('HeavyComponent')
// }
```

---

## 🎯 Performance Checklist

```
✅ Lazy Loading
  □ Route-based code splitting
  □ Component lazy loading
  □ Image lazy loading

✅ Caching
  □ computed ishlatish (method o'rniga)
  □ shallowRef katta obyektlar uchun
  □ v-memo list optimization

✅ Bundle
  □ Tree shaking (named imports)
  □ Manual chunks
  □ Compression (gzip/brotli)

✅ Images
  □ Responsive images (srcset)
  □ WebP format
  □ Lazy loading

✅ Lists
  □ Virtual scrolling (1000+ items)
  □ :key ishlatish
  □ v-memo optimization

✅ Monitoring
  □ Core Web Vitals
  □ Bundle analyzer
  □ DevTools performance
```

---

## 🎯 Xulosa

| Texnika | Qachon Ishlatish |
|---------|------------------|
| Lazy Loading | Katta componentlar, routes |
| Code Splitting | Alohida feature lar |
| Virtual Scrolling | 1000+ elementli ro'yxatlar |
| computed | Derived state |
| shallowRef | Katta obyektlar |
| v-memo | List optimization |
| Tree Shaking | Kutubxona importlar |

---

## 🔗 Keyingi Mavzu

[35-Kun: Security Best Practices →](./35-security.md)
