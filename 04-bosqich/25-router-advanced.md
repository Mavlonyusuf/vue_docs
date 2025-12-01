# 📘 25-Kun: Advanced Routing - Ilg'or Yo'llash

## 🎯 Bugungi Maqsad

Bugun Vue Router ning ilg'or xususiyatlarini o'rganamiz:
- Navigation Guards (himoya qatlami)
- Route Meta Fields
- Lazy Loading
- Named Views
- Scroll Behavior

Bu mavzular real loyihalarda juda muhim!

---

## 🛡️ Navigation Guards - Yo'l Qo'riqchilari

### Navigation Guard Nima?

Tasavvur qiling, siz mehmonxonaga kirdingiz. Har bir qavatda qo'riqchi bor:
- 1-qavat qo'riqchisi: "Sizda kalit bormi?" (Login tekshiruvi)
- 2-qavat qo'riqchisi: "Siz VIP mehmonmisiz?" (Role tekshiruvi)
- 3-qavat qo'riqchisi: "Sizda maxsus ruxsat bormi?" (Permission tekshiruvi)

Navigation Guards ham xuddi shunday - foydalanuvchi sahifaga o'tishdan oldin tekshiruvlar o'tkazadi.

### Guard Turlari

```
┌─────────────────────────────────────────────────────────────┐
│                    NAVIGATION FLOW                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Foydalanuvchi link bosdi                                   │
│         ↓                                                   │
│  ┌─────────────────┐                                        │
│  │ beforeRouteLeave │ ← Component ichida (eski sahifa)      │
│  └────────┬────────┘                                        │
│           ↓                                                 │
│  ┌─────────────────┐                                        │
│  │   beforeEach    │ ← Global (har bir navigatsiya)         │
│  └────────┬────────┘                                        │
│           ↓                                                 │
│  ┌─────────────────┐                                        │
│  │  beforeEnter    │ ← Route-specific (faqat shu route)     │
│  └────────┬────────┘                                        │
│           ↓                                                 │
│  ┌─────────────────┐                                        │
│  │ beforeRouteEnter│ ← Component ichida (yangi sahifa)      │
│  └────────┬────────┘                                        │
│           ↓                                                 │
│  ┌─────────────────┐                                        │
│  │  beforeResolve  │ ← Global (async guards tugagandan keyin)│
│  └────────┬────────┘                                        │
│           ↓                                                 │
│  ┌─────────────────┐                                        │
│  │    afterEach    │ ← Global (navigatsiya tugagandan keyin)│
│  └─────────────────┘                                        │
│           ↓                                                 │
│  Yangi sahifa ko'rsatiladi ✅                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🌍 Global Guards - Umumiy Qo'riqchilar

### beforeEach - Har Bir Navigatsiyadan Oldin

Bu eng ko'p ishlatiladigan guard. Har bir sahifaga o'tishdan oldin ishlaydi.


```javascript
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'

const router = createRouter({
  history: createWebHistory(),
  routes: [/* ... */]
})

// beforeEach - HAR BIR navigatsiyadan oldin ishlaydi
router.beforeEach((to, from, next) => {
  // to - qayerga ketayotganimiz (target route)
  // from - qayerdan kelayotganimiz (current route)
  // next - davom etish funksiyasi
  
  console.log(`Navigatsiya: ${from.path} → ${to.path}`)
  
  // next() - davom et
  // next(false) - to'xtat
  // next('/login') - boshqa sahifaga yo'naltir
  // next({ name: 'login' }) - route nomi bilan yo'naltir
  
  next() // Davom et
})

export default router
```

### Amaliy Misol: Authentication Guard

```javascript
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'

const routes = [
  {
    path: '/',
    name: 'home',
    component: () => import('../views/HomeView.vue'),
    meta: { requiresAuth: false }  // Auth kerak emas
  },
  {
    path: '/login',
    name: 'login',
    component: () => import('../views/LoginView.vue'),
    meta: { guestOnly: true }  // Faqat login qilmaganlar uchun
  },
  {
    path: '/dashboard',
    name: 'dashboard',
    component: () => import('../views/DashboardView.vue'),
    meta: { requiresAuth: true }  // Auth kerak
  },
  {
    path: '/admin',
    name: 'admin',
    component: () => import('../views/AdminView.vue'),
    meta: { 
      requiresAuth: true,
      requiredRole: 'admin'  // Admin bo'lishi kerak
    }
  }
]

const router = createRouter({
  history: createWebHistory(),
  routes
})

// Authentication tekshiruvi
router.beforeEach((to, from, next) => {
  // Token bormi?
  const token = localStorage.getItem('token')
  const isAuthenticated = !!token
  
  // User ma'lumotlari (real loyihada store dan olinadi)
  const user = JSON.parse(localStorage.getItem('user') || 'null')
  
  // 1. Auth kerak bo'lgan sahifa
  if (to.meta.requiresAuth && !isAuthenticated) {
    console.log('❌ Auth kerak, lekin login qilinmagan')
    
    // Login sahifasiga yo'naltir, qaytish URL ni saqla
    return next({
      name: 'login',
      query: { redirect: to.fullPath }
    })
  }
  
  // 2. Faqat mehmonlar uchun sahifa (login, register)
  if (to.meta.guestOnly && isAuthenticated) {
    console.log('❌ Allaqachon login qilingan')
    
    // Dashboard ga yo'naltir
    return next({ name: 'dashboard' })
  }
  
  // 3. Role tekshiruvi
  if (to.meta.requiredRole) {
    if (!user || user.role !== to.meta.requiredRole) {
      console.log(`❌ ${to.meta.requiredRole} roli kerak`)
      
      // Ruxsat yo'q sahifasiga yo'naltir
      return next({ name: 'forbidden' })
    }
  }
  
  // Hammasi yaxshi, davom et
  next()
})

export default router
```

### afterEach - Navigatsiyadan Keyin

```javascript
// Navigatsiya tugagandan keyin ishlaydi
// next() funksiyasi YO'Q - navigatsiya allaqachon tugagan
router.afterEach((to, from) => {
  // Page title o'zgartirish
  document.title = to.meta.title || 'Mening Saytim'
  
  // Analytics yuborish
  if (typeof gtag !== 'undefined') {
    gtag('config', 'GA_TRACKING_ID', {
      page_path: to.fullPath
    })
  }
  
  // Loading indikatorni yashirish
  // NProgress.done()
})
```

### beforeResolve - Async Guardlar Tugagandan Keyin

```javascript
// Barcha async component lar va async guardlar 
// resolve bo'lgandan keyin ishlaydi
router.beforeResolve(async (to) => {
  // Ma'lumotlarni oldindan yuklash
  if (to.meta.requiresData) {
    try {
      // Store dan ma'lumot yuklash
      await store.dispatch('fetchRequiredData', to.params.id)
    } catch (error) {
      // Xatolik bo'lsa, xatolik sahifasiga yo'naltir
      return { name: 'error', query: { message: error.message } }
    }
  }
})
```

---

## 🚪 Per-Route Guards - Route-Specific Qo'riqchilar

Ba'zan faqat bitta route uchun maxsus tekshiruv kerak bo'ladi.

```javascript
const routes = [
  {
    path: '/admin',
    name: 'admin',
    component: () => import('../views/AdminView.vue'),
    
    // Faqat shu route uchun guard
    beforeEnter: (to, from, next) => {
      const user = JSON.parse(localStorage.getItem('user') || 'null')
      
      if (!user || user.role !== 'admin') {
        // Admin emas - ruxsat yo'q
        next({ name: 'forbidden' })
      } else {
        next()
      }
    }
  },
  
  // Bir nechta guard
  {
    path: '/super-secret',
    component: () => import('../views/SecretView.vue'),
    beforeEnter: [
      // 1. Auth tekshiruvi
      (to, from, next) => {
        if (!localStorage.getItem('token')) {
          return next({ name: 'login' })
        }
        next()
      },
      // 2. Premium tekshiruvi
      (to, from, next) => {
        const user = JSON.parse(localStorage.getItem('user') || 'null')
        if (!user?.isPremium) {
          return next({ name: 'upgrade' })
        }
        next()
      },
      // 3. Vaqt tekshiruvi
      (to, from, next) => {
        const hour = new Date().getHours()
        if (hour < 9 || hour > 18) {
          return next({ name: 'closed' })
        }
        next()
      }
    ]
  }
]
```


---

## 🏠 In-Component Guards - Component Ichidagi Qo'riqchilar

Component ichida ham guardlar yozish mumkin.

```vue
<!-- src/views/EditPostView.vue -->
<script setup>
import { ref, onMounted } from 'vue'
import { onBeforeRouteLeave, onBeforeRouteUpdate, useRoute } from 'vue-router'

const route = useRoute()

const post = ref({
  title: '',
  content: ''
})
const originalPost = ref(null)
const hasUnsavedChanges = ref(false)

// Ma'lumotlarni yuklash
onMounted(async () => {
  const response = await fetch(`/api/posts/${route.params.id}`)
  post.value = await response.json()
  originalPost.value = { ...post.value }
})

// O'zgarishlarni kuzatish
function checkChanges() {
  hasUnsavedChanges.value = 
    post.value.title !== originalPost.value?.title ||
    post.value.content !== originalPost.value?.content
}

// 🚪 Sahifadan chiqishdan oldin
onBeforeRouteLeave((to, from) => {
  // Saqlanmagan o'zgarishlar bormi?
  if (hasUnsavedChanges.value) {
    const answer = window.confirm(
      '⚠️ Saqlanmagan o\'zgarishlar bor!\n\n' +
      'Sahifadan chiqsangiz, o\'zgarishlar yo\'qoladi.\n' +
      'Davom etasizmi?'
    )
    
    // false qaytarsa - navigatsiya bekor qilinadi
    if (!answer) return false
  }
  
  // true yoki undefined - davom et
})

// 🔄 Route params o'zgarganda (masalan, /posts/1 → /posts/2)
onBeforeRouteUpdate(async (to, from) => {
  // Yangi post ID
  const newId = to.params.id
  const oldId = from.params.id
  
  if (newId !== oldId) {
    console.log(`Post o'zgardi: ${oldId} → ${newId}`)
    
    // Yangi ma'lumotlarni yuklash
    const response = await fetch(`/api/posts/${newId}`)
    post.value = await response.json()
    originalPost.value = { ...post.value }
    hasUnsavedChanges.value = false
  }
})

async function savePost() {
  await fetch(`/api/posts/${route.params.id}`, {
    method: 'PUT',
    body: JSON.stringify(post.value)
  })
  
  originalPost.value = { ...post.value }
  hasUnsavedChanges.value = false
  alert('✅ Saqlandi!')
}
</script>

<template>
  <div class="edit-post">
    <h1>✏️ Postni Tahrirlash</h1>
    
    <div v-if="hasUnsavedChanges" class="unsaved-warning">
      ⚠️ Saqlanmagan o'zgarishlar bor
    </div>
    
    <form @submit.prevent="savePost">
      <div class="field">
        <label>Sarlavha:</label>
        <input 
          v-model="post.title" 
          @input="checkChanges"
          placeholder="Post sarlavhasi"
        />
      </div>
      
      <div class="field">
        <label>Matn:</label>
        <textarea 
          v-model="post.content" 
          @input="checkChanges"
          rows="10"
          placeholder="Post matni..."
        ></textarea>
      </div>
      
      <div class="actions">
        <button type="submit" class="save-btn">
          💾 Saqlash
        </button>
        <RouterLink to="/posts" class="cancel-btn">
          ❌ Bekor qilish
        </RouterLink>
      </div>
    </form>
  </div>
</template>

<style scoped>
.edit-post {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
}

.unsaved-warning {
  background: #fff3cd;
  color: #856404;
  padding: 0.75rem 1rem;
  border-radius: 8px;
  margin-bottom: 1rem;
}

.field {
  margin-bottom: 1rem;
}

.field label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
}

.field input,
.field textarea {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 1rem;
}

.field input:focus,
.field textarea:focus {
  outline: none;
  border-color: #42b883;
}

.actions {
  display: flex;
  gap: 1rem;
}

.save-btn {
  padding: 0.75rem 1.5rem;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}

.cancel-btn {
  padding: 0.75rem 1.5rem;
  background: #f5f5f5;
  color: #333;
  text-decoration: none;
  border-radius: 8px;
}
</style>
```

---

## 🏷️ Route Meta Fields - Yo'l Metadata

Meta fields - route haqida qo'shimcha ma'lumot saqlash uchun ishlatiladi.

### Meta Fields Yaratish

```javascript
const routes = [
  {
    path: '/',
    name: 'home',
    component: HomeView,
    meta: {
      title: 'Bosh Sahifa',
      description: 'Saytimizga xush kelibsiz',
      requiresAuth: false,
      showInNav: true,
      icon: '🏠'
    }
  },
  {
    path: '/dashboard',
    name: 'dashboard',
    component: DashboardView,
    meta: {
      title: 'Dashboard',
      requiresAuth: true,
      roles: ['user', 'admin'],
      layout: 'dashboard',
      breadcrumb: 'Dashboard'
    },
    children: [
      {
        path: 'profile',
        name: 'profile',
        component: ProfileView,
        meta: {
          title: 'Profil',
          requiresAuth: true,
          breadcrumb: 'Profil'
        }
      }
    ]
  },
  {
    path: '/admin',
    name: 'admin',
    component: AdminView,
    meta: {
      title: 'Admin Panel',
      requiresAuth: true,
      roles: ['admin'],
      layout: 'admin'
    }
  }
]
```

### Meta Fields Ishlatish

```javascript
// router/index.js

// 1. Page Title
router.afterEach((to) => {
  const defaultTitle = 'Mening Saytim'
  document.title = to.meta.title 
    ? `${to.meta.title} | ${defaultTitle}` 
    : defaultTitle
})

// 2. Auth va Role tekshiruvi
router.beforeEach((to, from, next) => {
  const token = localStorage.getItem('token')
  const user = JSON.parse(localStorage.getItem('user') || 'null')
  
  // Auth tekshiruvi
  if (to.meta.requiresAuth && !token) {
    return next({ name: 'login', query: { redirect: to.fullPath } })
  }
  
  // Role tekshiruvi
  if (to.meta.roles && to.meta.roles.length > 0) {
    if (!user || !to.meta.roles.includes(user.role)) {
      return next({ name: 'forbidden' })
    }
  }
  
  next()
})
```

### Breadcrumb Component

```vue
<!-- src/components/Breadcrumb.vue -->
<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()

// Breadcrumb ro'yxatini yaratish
const breadcrumbs = computed(() => {
  const crumbs = []
  
  // matched - hozirgi route va uning barcha parent lari
  route.matched.forEach((record) => {
    if (record.meta.breadcrumb) {
      crumbs.push({
        name: record.meta.breadcrumb,
        path: record.path,
        // Oxirgi element active
        active: record.path === route.path
      })
    }
  })
  
  return crumbs
})
</script>

<template>
  <nav class="breadcrumb" aria-label="Breadcrumb">
    <ol>
      <li>
        <RouterLink to="/">🏠 Bosh sahifa</RouterLink>
      </li>
      
      <li v-for="crumb in breadcrumbs" :key="crumb.path">
        <span class="separator">/</span>
        
        <RouterLink 
          v-if="!crumb.active" 
          :to="crumb.path"
        >
          {{ crumb.name }}
        </RouterLink>
        
        <span v-else class="current">
          {{ crumb.name }}
        </span>
      </li>
    </ol>
  </nav>
</template>

<style scoped>
.breadcrumb ol {
  display: flex;
  align-items: center;
  list-style: none;
  padding: 0.75rem 1rem;
  background: #f5f5f5;
  border-radius: 8px;
  margin: 0;
}

.breadcrumb li {
  display: flex;
  align-items: center;
}

.separator {
  margin: 0 0.5rem;
  color: #999;
}

.breadcrumb a {
  color: #42b883;
  text-decoration: none;
}

.breadcrumb a:hover {
  text-decoration: underline;
}

.current {
  color: #666;
  font-weight: 500;
}
</style>
```


---

## ⚡ Lazy Loading - Sahifalarni Kerak Bo'lganda Yuklash

### Muammo

Agar barcha sahifalarni bir vaqtda yuklasak:

```javascript
// ❌ YOMON - Hammasi bir vaqtda yuklanadi
import HomeView from '../views/HomeView.vue'
import AboutView from '../views/AboutView.vue'
import DashboardView from '../views/DashboardView.vue'
import AdminView from '../views/AdminView.vue'
import ProfileView from '../views/ProfileView.vue'
// ... 50 ta sahifa

const routes = [
  { path: '/', component: HomeView },
  { path: '/about', component: AboutView },
  // ...
]
```

Bu holda:
- Birinchi yuklash juda sekin bo'ladi
- Foydalanuvchi hech qachon kirmaydigan sahifalar ham yuklanadi
- Bundle hajmi katta bo'ladi

### Yechim: Dynamic Import

```javascript
// ✅ YAXSHI - Faqat kerak bo'lganda yuklanadi
const routes = [
  {
    path: '/',
    name: 'home',
    // Foydalanuvchi bu sahifaga kirgandagina yuklanadi
    component: () => import('../views/HomeView.vue')
  },
  {
    path: '/about',
    name: 'about',
    component: () => import('../views/AboutView.vue')
  },
  {
    path: '/dashboard',
    name: 'dashboard',
    component: () => import('../views/DashboardView.vue')
  }
]
```

### Chunk Nomlash (Vite/Webpack)

```javascript
const routes = [
  {
    path: '/admin',
    component: () => import(
      /* webpackChunkName: "admin" */
      '../views/AdminView.vue'
    )
  },
  {
    path: '/admin/users',
    component: () => import(
      /* webpackChunkName: "admin" */
      '../views/AdminUsersView.vue'
    )
  },
  {
    path: '/admin/settings',
    component: () => import(
      /* webpackChunkName: "admin" */
      '../views/AdminSettingsView.vue'
    )
  }
]

// Natija: admin.js chunk yaratiladi
// Foydalanuvchi /admin ga kirganda, barcha admin sahifalari bir chunk da yuklanadi
```

### Loading Komponenti

```javascript
// router/index.js
import { defineAsyncComponent } from 'vue'
import LoadingSpinner from '../components/LoadingSpinner.vue'
import ErrorComponent from '../components/ErrorComponent.vue'

const routes = [
  {
    path: '/heavy-page',
    component: defineAsyncComponent({
      // Yuklanadigan component
      loader: () => import('../views/HeavyPageView.vue'),
      
      // Yuklanayotganda ko'rsatiladi
      loadingComponent: LoadingSpinner,
      
      // Xatolik bo'lsa ko'rsatiladi
      errorComponent: ErrorComponent,
      
      // Loading ko'rsatishdan oldin kutish (ms)
      delay: 200,
      
      // Timeout (ms)
      timeout: 10000
    })
  }
]
```

### Loading Spinner Component

```vue
<!-- src/components/LoadingSpinner.vue -->
<template>
  <div class="loading-container">
    <div class="spinner"></div>
    <p>Yuklanmoqda...</p>
  </div>
</template>

<style scoped>
.loading-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 300px;
}

.spinner {
  width: 50px;
  height: 50px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #42b883;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

p {
  margin-top: 1rem;
  color: #666;
}
</style>
```

---

## 🖼️ Named Views - Nomlangan Ko'rinishlar

Ba'zan bir sahifada bir nechta `RouterView` kerak bo'ladi.

### Misol: Dashboard Layout

```
┌─────────────────────────────────────────────────┐
│                    HEADER                        │  ← RouterView name="header"
├──────────────┬──────────────────────────────────┤
│              │                                   │
│   SIDEBAR    │           MAIN CONTENT            │  ← RouterView (default)
│              │                                   │
│              │                                   │
│ RouterView   │                                   │
│ name="sidebar"                                   │
│              │                                   │
└──────────────┴──────────────────────────────────┘
```

### Router Konfiguratsiyasi

```javascript
const routes = [
  {
    path: '/dashboard',
    // component EMAS, components (ko'plik)
    components: {
      default: () => import('../views/dashboard/DashboardMain.vue'),
      header: () => import('../views/dashboard/DashboardHeader.vue'),
      sidebar: () => import('../views/dashboard/DashboardSidebar.vue')
    }
  },
  {
    path: '/dashboard/analytics',
    components: {
      default: () => import('../views/dashboard/AnalyticsView.vue'),
      header: () => import('../views/dashboard/DashboardHeader.vue'),
      sidebar: () => import('../views/dashboard/AnalyticsSidebar.vue')
    }
  }
]
```

### Layout Component

```vue
<!-- src/layouts/DashboardLayout.vue -->
<template>
  <div class="dashboard-layout">
    <!-- Header -->
    <header class="layout-header">
      <RouterView name="header" />
    </header>
    
    <div class="layout-body">
      <!-- Sidebar -->
      <aside class="layout-sidebar">
        <RouterView name="sidebar" />
      </aside>
      
      <!-- Main Content -->
      <main class="layout-main">
        <RouterView />
      </main>
    </div>
  </div>
</template>

<style scoped>
.dashboard-layout {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.layout-header {
  height: 60px;
  background: #1a1a2e;
  color: white;
}

.layout-body {
  flex: 1;
  display: flex;
}

.layout-sidebar {
  width: 250px;
  background: #16213e;
  color: white;
}

.layout-main {
  flex: 1;
  padding: 2rem;
  background: #f5f5f5;
}
</style>
```

---

## 📜 Scroll Behavior - Scroll Xatti-harakati

Sahifa o'zgarganda scroll pozitsiyasini boshqarish.

```javascript
const router = createRouter({
  history: createWebHistory(),
  routes,
  
  scrollBehavior(to, from, savedPosition) {
    // savedPosition - brauzer back/forward bosilganda
    // oldingi scroll pozitsiyasi
    
    // 1. Back/Forward bosilganda - oldingi pozitsiyaga qaytar
    if (savedPosition) {
      return savedPosition
    }
    
    // 2. Hash anchor (#section) bo'lsa - o'sha elementga scroll
    if (to.hash) {
      return {
        el: to.hash,           // #about-section
        behavior: 'smooth',    // Silliq scroll
        top: 80                // Header balandligi uchun offset
      }
    }
    
    // 3. Bir xil sahifa ichida navigatsiya (faqat query o'zgarsa)
    if (to.path === from.path) {
      return false  // Scroll qilma
    }
    
    // 4. Default - yuqoriga scroll
    return { 
      top: 0, 
      behavior: 'smooth' 
    }
  }
})
```

### Async Scroll (Ma'lumot yuklanguncha kutish)

```javascript
scrollBehavior(to, from, savedPosition) {
  return new Promise((resolve) => {
    // 500ms kutish (ma'lumot yuklanishi uchun)
    setTimeout(() => {
      if (savedPosition) {
        resolve(savedPosition)
      } else if (to.hash) {
        resolve({
          el: to.hash,
          behavior: 'smooth'
        })
      } else {
        resolve({ top: 0 })
      }
    }, 500)
  })
}
```

### Hash Anchor Misoli

```vue
<!-- src/views/AboutView.vue -->
<template>
  <div class="about-page">
    <!-- Navigation -->
    <nav class="page-nav">
      <a href="#company">Kompaniya</a>
      <a href="#team">Jamoa</a>
      <a href="#history">Tarix</a>
      <a href="#contact">Aloqa</a>
    </nav>
    
    <!-- Sections -->
    <section id="company">
      <h2>🏢 Kompaniya Haqida</h2>
      <p>Lorem ipsum dolor sit amet...</p>
    </section>
    
    <section id="team">
      <h2>👥 Bizning Jamoa</h2>
      <p>Lorem ipsum dolor sit amet...</p>
    </section>
    
    <section id="history">
      <h2>📜 Tarixmiz</h2>
      <p>Lorem ipsum dolor sit amet...</p>
    </section>
    
    <section id="contact">
      <h2>📞 Aloqa</h2>
      <p>Lorem ipsum dolor sit amet...</p>
    </section>
  </div>
</template>

<style scoped>
.page-nav {
  position: sticky;
  top: 0;
  background: white;
  padding: 1rem;
  display: flex;
  gap: 1rem;
  border-bottom: 1px solid #eee;
  z-index: 100;
}

.page-nav a {
  color: #42b883;
  text-decoration: none;
}

section {
  min-height: 100vh;
  padding: 2rem;
  scroll-margin-top: 80px; /* Header uchun offset */
}
</style>
```


---

## 🔐 To'liq Auth System Misoli

Hamma narsani birlashtirib, to'liq auth system yaratamiz:

### Router Konfiguratsiyasi

```javascript
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

const routes = [
  // Public sahifalar
  {
    path: '/',
    name: 'home',
    component: () => import('@/views/HomeView.vue'),
    meta: { 
      title: 'Bosh Sahifa',
      public: true 
    }
  },
  {
    path: '/about',
    name: 'about',
    component: () => import('@/views/AboutView.vue'),
    meta: { 
      title: 'Biz Haqimizda',
      public: true 
    }
  },
  
  // Auth sahifalari (faqat mehmonlar uchun)
  {
    path: '/login',
    name: 'login',
    component: () => import('@/views/auth/LoginView.vue'),
    meta: { 
      title: 'Kirish',
      guestOnly: true 
    }
  },
  {
    path: '/register',
    name: 'register',
    component: () => import('@/views/auth/RegisterView.vue'),
    meta: { 
      title: 'Ro\'yxatdan o\'tish',
      guestOnly: true 
    }
  },
  
  // Protected sahifalar
  {
    path: '/dashboard',
    name: 'dashboard',
    component: () => import('@/views/DashboardView.vue'),
    meta: { 
      title: 'Dashboard',
      requiresAuth: true,
      breadcrumb: 'Dashboard'
    },
    children: [
      {
        path: '',
        name: 'dashboard-home',
        component: () => import('@/views/dashboard/HomeView.vue'),
        meta: { title: 'Dashboard' }
      },
      {
        path: 'profile',
        name: 'dashboard-profile',
        component: () => import('@/views/dashboard/ProfileView.vue'),
        meta: { 
          title: 'Profil',
          breadcrumb: 'Profil'
        }
      },
      {
        path: 'settings',
        name: 'dashboard-settings',
        component: () => import('@/views/dashboard/SettingsView.vue'),
        meta: { 
          title: 'Sozlamalar',
          breadcrumb: 'Sozlamalar'
        }
      }
    ]
  },
  
  // Admin sahifalari
  {
    path: '/admin',
    name: 'admin',
    component: () => import('@/views/AdminView.vue'),
    meta: { 
      title: 'Admin Panel',
      requiresAuth: true,
      requiredRoles: ['admin', 'super-admin']
    },
    children: [
      {
        path: '',
        name: 'admin-home',
        component: () => import('@/views/admin/HomeView.vue')
      },
      {
        path: 'users',
        name: 'admin-users',
        component: () => import('@/views/admin/UsersView.vue'),
        meta: { title: 'Foydalanuvchilar' }
      },
      {
        path: 'users/:id',
        name: 'admin-user-detail',
        component: () => import('@/views/admin/UserDetailView.vue'),
        meta: { title: 'Foydalanuvchi' }
      }
    ]
  },
  
  // Error sahifalari
  {
    path: '/forbidden',
    name: 'forbidden',
    component: () => import('@/views/errors/ForbiddenView.vue'),
    meta: { title: 'Ruxsat Yo\'q' }
  },
  
  // 404
  {
    path: '/:pathMatch(.*)*',
    name: 'not-found',
    component: () => import('@/views/errors/NotFoundView.vue'),
    meta: { title: 'Sahifa Topilmadi' }
  }
]

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes,
  scrollBehavior(to, from, savedPosition) {
    if (savedPosition) return savedPosition
    if (to.hash) return { el: to.hash, behavior: 'smooth' }
    return { top: 0, behavior: 'smooth' }
  }
})

// Navigation Guards
router.beforeEach(async (to, from, next) => {
  // Pinia store (lazy initialization)
  const authStore = useAuthStore()
  
  // Token bor, lekin user yuklanmagan
  if (authStore.token && !authStore.user) {
    try {
      await authStore.fetchUser()
    } catch (error) {
      // Token yaroqsiz - logout
      authStore.logout()
    }
  }
  
  const isAuthenticated = authStore.isAuthenticated
  const userRole = authStore.user?.role
  
  // 1. Guest only sahifalar (login, register)
  if (to.meta.guestOnly && isAuthenticated) {
    return next({ name: 'dashboard' })
  }
  
  // 2. Auth kerak bo'lgan sahifalar
  if (to.meta.requiresAuth && !isAuthenticated) {
    return next({ 
      name: 'login', 
      query: { redirect: to.fullPath } 
    })
  }
  
  // 3. Role tekshiruvi
  if (to.meta.requiredRoles) {
    if (!userRole || !to.meta.requiredRoles.includes(userRole)) {
      return next({ name: 'forbidden' })
    }
  }
  
  next()
})

// Page title
router.afterEach((to) => {
  const baseTitle = 'Mening Ilovam'
  document.title = to.meta.title 
    ? `${to.meta.title} | ${baseTitle}` 
    : baseTitle
})

export default router
```

### Auth Store (Pinia)

```javascript
// src/stores/auth.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'

export const useAuthStore = defineStore('auth', () => {
  const router = useRouter()
  
  // State
  const user = ref(null)
  const token = ref(localStorage.getItem('token'))
  const isLoading = ref(false)
  const error = ref(null)
  
  // Getters
  const isAuthenticated = computed(() => !!token.value && !!user.value)
  const isAdmin = computed(() => 
    user.value?.role === 'admin' || user.value?.role === 'super-admin'
  )
  
  // Actions
  async function login(credentials) {
    isLoading.value = true
    error.value = null
    
    try {
      // API call (simulatsiya)
      const response = await fetch('/api/auth/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(credentials)
      })
      
      if (!response.ok) {
        throw new Error('Login muvaffaqiyatsiz')
      }
      
      const data = await response.json()
      
      token.value = data.token
      user.value = data.user
      localStorage.setItem('token', data.token)
      
      // Redirect
      const redirect = router.currentRoute.value.query.redirect
      router.push(redirect || '/dashboard')
      
    } catch (e) {
      error.value = e.message
      throw e
    } finally {
      isLoading.value = false
    }
  }
  
  async function fetchUser() {
    if (!token.value) return
    
    const response = await fetch('/api/auth/me', {
      headers: { 'Authorization': `Bearer ${token.value}` }
    })
    
    if (!response.ok) {
      throw new Error('User yuklanmadi')
    }
    
    user.value = await response.json()
  }
  
  function logout() {
    user.value = null
    token.value = null
    localStorage.removeItem('token')
    router.push('/login')
  }
  
  return {
    user,
    token,
    isLoading,
    error,
    isAuthenticated,
    isAdmin,
    login,
    fetchUser,
    logout
  }
})
```

---

## 🎯 Xulosa

| Tushuncha | Tavsif |
|-----------|--------|
| `beforeEach` | Har bir navigatsiyadan oldin (global) |
| `afterEach` | Har bir navigatsiyadan keyin (global) |
| `beforeEnter` | Faqat bitta route uchun |
| `onBeforeRouteLeave` | Component tark etishdan oldin |
| `onBeforeRouteUpdate` | Route params o'zgarganda |
| `meta` | Route haqida qo'shimcha ma'lumot |
| Lazy loading | Sahifalarni kerak bo'lganda yuklash |
| Named views | Bir sahifada bir nechta RouterView |
| Scroll behavior | Scroll pozitsiyasini boshqarish |

---

## 🔗 Keyingi Mavzu

[26-Kun: Pinia Basics →](./26-pinia-basics.md)

Keyingi darsda:
- Pinia nima va nima uchun kerak?
- Store yaratish
- State, Getters, Actions
- Store dan foydalanish
