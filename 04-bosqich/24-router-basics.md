# 📘 24-Kun: Vue Router - Sahifalar O'rtasida Sayohat

## 🎯 Bugungi Maqsad

Bugun biz Vue Router ni o'rganamiz. Bu juda muhim mavzu, chunki haqiqiy web ilovalar bir nechta sahifalardan iborat bo'ladi. Vue Router bizga sahifalar o'rtasida "sayohat" qilish imkonini beradi.

---

## 🤔 Vue Router Nima? Oddiy Tilda Tushuntirish

Tasavvur qiling, siz katta bir binoga kirdingiz. Bu binoda ko'p xonalar bor:
- 1-xona: Bosh sahifa (Home)
- 2-xona: Haqida (About)
- 3-xona: Mahsulotlar (Products)
- 4-xona: Aloqa (Contact)

**Vue Router** - bu binodagi "yo'l ko'rsatuvchi" yoki "navigator". U sizga qaysi xonaga borishni aytadi.

### Oddiy Web Sayt vs SPA (Single Page Application)

**Oddiy web sayt:**
```
Siz "About" tugmasini bosdingiz
    ↓
Brauzer serverga so'rov yuboradi
    ↓
Server yangi HTML sahifa yuboradi
    ↓
Butun sahifa qayta yuklanadi (oq ekran ko'rinadi)
    ↓
Yangi sahifa ko'rinadi
```

**SPA (Vue Router bilan):**
```
Siz "About" tugmasini bosdingiz
    ↓
Vue Router URL ni o'zgartiradi
    ↓
Faqat kerakli component almashadi
    ↓
Sahifa QAYTA YUKLANMAYDI!
    ↓
Juda tez va silliq ko'rinadi
```

Bu xuddi shunday: oddiy saytda har safar yangi xonaga kirish uchun binoning eshigidan chiqib, qayta kirasiz. SPA da esa bino ichida bir xonadan ikkinchisiga o'tasiz - tezroq va qulayroq!

---

## �️ V.ue Router O'rnatish

### 1-Qadam: Yangi Loyiha Yaratish (agar yo'q bo'lsa)

```bash
npm create vue@latest my-router-app
```

Savollar chiqadi:
```
✔ Add Vue Router? › Yes    # ← Bu yerda "Yes" tanlang!
✔ Add Pinia? › No
✔ Add TypeScript? › No
✔ Add Vitest? › No
✔ Add ESLint? › Yes
```


### 2-Qadam: Mavjud Loyihaga Qo'shish

Agar loyihangiz allaqachon bor bo'lsa:

```bash
npm install vue-router@4
```

### 3-Qadam: Router Faylini Yaratish

`src/router/index.js` faylini yarating:

```javascript
// src/router/index.js

// 1. Vue Router dan kerakli funksiyalarni import qilamiz
import { createRouter, createWebHistory } from 'vue-router'

// 2. Sahifalarimizni import qilamiz
import HomeView from '../views/HomeView.vue'
import AboutView from '../views/AboutView.vue'

// 3. Yo'llar (routes) ro'yxatini yaratamiz
// Bu xuddi "xarita" - qaysi URL qaysi sahifaga olib boradi
const routes = [
  {
    path: '/',           // URL manzili (bosh sahifa)
    name: 'home',        // Yo'lning nomi (keyinroq ishlatamiz)
    component: HomeView  // Ko'rsatiladigan component
  },
  {
    path: '/about',      // /about URL ga borganda
    name: 'about',
    component: AboutView // AboutView ko'rsatiladi
  }
]

// 4. Router ni yaratamiz
const router = createRouter({
  // history - brauzer tarixini boshqarish usuli
  history: createWebHistory(),
  // routes - yuqorida yaratgan yo'llarimiz
  routes
})

// 5. Router ni eksport qilamiz
export default router
```

### 4-Qadam: Router ni Ilovaga Ulash

```javascript
// src/main.js
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'  // Router ni import qilamiz

const app = createApp(App)

app.use(router)  // Router ni ilovaga ulaymiz

app.mount('#app')
```

---

## 📁 Loyiha Tuzilishi

Router bilan ishlashda loyiha shunday ko'rinadi:

```
src/
├── router/
│   └── index.js        # Router sozlamalari
├── views/              # Sahifalar (katta componentlar)
│   ├── HomeView.vue
│   ├── AboutView.vue
│   └── ContactView.vue
├── components/         # Kichik componentlar
│   ├── Header.vue
│   └── Footer.vue
├── App.vue
└── main.js
```

**Muhim farq:**
- `views/` - to'liq sahifalar (router ko'rsatadi)
- `components/` - qayta ishlatiladigan kichik qismlar

---

## 🎨 Asosiy Componentlar: RouterLink va RouterView

Vue Router ikki muhim component beradi:

### RouterView - "Ekran" yoki "Oyna"

`RouterView` - bu sahifalar ko'rsatiladigan joy. Xuddi televizor ekrani kabi - kanal almashtirsangiz, ekrandagi rasm o'zgaradi, lekin televizorning o'zi joyida turadi.

```vue
<!-- src/App.vue -->
<template>
  <div id="app">
    <!-- Bu qism DOIM ko'rinadi -->
    <header>
      <h1>Mening Saytim</h1>
      <nav>
        <!-- Navigatsiya -->
      </nav>
    </header>

    <!-- Bu qism ALMASHADI - sahifaga qarab -->
    <main>
      <RouterView />
    </main>

    <!-- Bu qism ham DOIM ko'rinadi -->
    <footer>
      <p>© 2025 Mening Saytim</p>
    </footer>
  </div>
</template>
```


### RouterLink - "Havola" yoki "Tugma"

`RouterLink` - bu sahifalar o'rtasida o'tish uchun havola. Oddiy `<a>` tegidan farqi - sahifani qayta yuklamaydi!

```vue
<!-- src/App.vue -->
<template>
  <div id="app">
    <header>
      <h1>Mening Saytim</h1>
      
      <nav>
        <!-- RouterLink - sahifalar o'rtasida o'tish -->
        <RouterLink to="/">Bosh sahifa</RouterLink>
        <RouterLink to="/about">Haqida</RouterLink>
        <RouterLink to="/contact">Aloqa</RouterLink>
      </nav>
    </header>

    <main>
      <RouterView />
    </main>
  </div>
</template>

<style scoped>
nav {
  display: flex;
  gap: 1rem;
}

/* RouterLink avtomatik ravishda .router-link-active klassini qo'shadi */
nav a {
  text-decoration: none;
  color: #333;
  padding: 0.5rem 1rem;
}

/* Hozirgi sahifa havolasi */
nav a.router-link-active {
  color: #42b883;
  font-weight: bold;
  border-bottom: 2px solid #42b883;
}
</style>
```

### RouterLink vs Oddiy `<a>` Tegi

```vue
<!-- ❌ YOMON - sahifa qayta yuklanadi -->
<a href="/about">Haqida</a>

<!-- ✅ YAXSHI - sahifa qayta yuklanmaydi, tez ishlaydi -->
<RouterLink to="/about">Haqida</RouterLink>
```

---

## 📄 Sahifalar Yaratish

### HomeView.vue

```vue
<!-- src/views/HomeView.vue -->
<script setup>
// Bu yerda hech narsa shart emas hozircha
</script>

<template>
  <div class="home">
    <h1>🏠 Bosh Sahifa</h1>
    <p>Saytimizga xush kelibsiz!</p>
    
    <div class="features">
      <div class="feature">
        <h3>⚡ Tez</h3>
        <p>Vue Router tufayli sahifalar tez yuklanadi</p>
      </div>
      <div class="feature">
        <h3>🎯 Oson</h3>
        <p>O'rganish va ishlatish juda oson</p>
      </div>
      <div class="feature">
        <h3>💪 Kuchli</h3>
        <p>Murakkab ilovalar uchun ham mos</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.home {
  text-align: center;
  padding: 2rem;
}

.features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
  margin-top: 2rem;
}

.feature {
  padding: 1.5rem;
  background: #f5f5f5;
  border-radius: 8px;
}
</style>
```

### AboutView.vue

```vue
<!-- src/views/AboutView.vue -->
<script setup>
import { ref } from 'vue'

const teamMembers = ref([
  { id: 1, name: 'Ali', role: 'Frontend Developer' },
  { id: 2, name: 'Vali', role: 'Backend Developer' },
  { id: 3, name: 'Guli', role: 'Designer' }
])
</script>

<template>
  <div class="about">
    <h1>📖 Biz Haqimizda</h1>
    <p>Biz zamonaviy web ilovalar yaratamiz.</p>
    
    <h2>Jamoamiz</h2>
    <div class="team">
      <div v-for="member in teamMembers" :key="member.id" class="member">
        <h3>{{ member.name }}</h3>
        <p>{{ member.role }}</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.about {
  padding: 2rem;
}

.team {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.member {
  padding: 1rem;
  background: #e8f5e9;
  border-radius: 8px;
  min-width: 150px;
}
</style>
```


---

## 🔄 Dynamic Routes - O'zgaruvchan Yo'llar

Ba'zan bizga bir xil tuzilishga ega, lekin turli ma'lumotli sahifalar kerak bo'ladi. Masalan:
- `/users/1` - 1-foydalanuvchi
- `/users/2` - 2-foydalanuvchi
- `/users/100` - 100-foydalanuvchi

Har bir foydalanuvchi uchun alohida route yozish aqlsizlik! Buning o'rniga **dynamic route** ishlatamiz.

### Dynamic Route Yaratish

```javascript
// src/router/index.js
const routes = [
  {
    path: '/',
    name: 'home',
    component: HomeView
  },
  {
    // :id - bu "parameter" (o'zgaruvchi qism)
    // Bu yerga har qanday qiymat kelishi mumkin
    path: '/users/:id',
    name: 'user-detail',
    component: () => import('../views/UserDetailView.vue')
  },
  {
    // Bir nechta parameter ham bo'lishi mumkin
    path: '/products/:category/:id',
    name: 'product-detail',
    component: () => import('../views/ProductDetailView.vue')
  }
]
```

### Parametrlarni Olish

```vue
<!-- src/views/UserDetailView.vue -->
<script setup>
import { ref, onMounted, watch } from 'vue'
import { useRoute } from 'vue-router'

// useRoute - hozirgi route haqida ma'lumot beradi
const route = useRoute()

const user = ref(null)
const loading = ref(true)

// Foydalanuvchi ma'lumotlarini yuklash
async function loadUser(userId) {
  loading.value = true
  
  // Haqiqiy loyihada API dan olinadi
  // Hozir simulatsiya qilamiz
  await new Promise(resolve => setTimeout(resolve, 500))
  
  user.value = {
    id: userId,
    name: `Foydalanuvchi ${userId}`,
    email: `user${userId}@example.com`,
    joinDate: '2024-01-15'
  }
  
  loading.value = false
}

// Component yuklanganda
onMounted(() => {
  // route.params.id - URL dagi :id qiymati
  loadUser(route.params.id)
})

// Agar foydalanuvchi /users/1 dan /users/2 ga o'tsa
// Component qayta yuklanmaydi, faqat params o'zgaradi
// Shuning uchun watch qilamiz
watch(
  () => route.params.id,
  (newId) => {
    if (newId) {
      loadUser(newId)
    }
  }
)
</script>

<template>
  <div class="user-detail">
    <div v-if="loading" class="loading">
      ⏳ Yuklanmoqda...
    </div>
    
    <div v-else-if="user" class="user-card">
      <h1>👤 {{ user.name }}</h1>
      <p><strong>ID:</strong> {{ user.id }}</p>
      <p><strong>Email:</strong> {{ user.email }}</p>
      <p><strong>Qo'shilgan:</strong> {{ user.joinDate }}</p>
      
      <!-- Boshqa foydalanuvchilarga o'tish -->
      <div class="navigation">
        <RouterLink 
          v-if="Number(user.id) > 1" 
          :to="`/users/${Number(user.id) - 1}`"
        >
          ← Oldingi
        </RouterLink>
        
        <RouterLink :to="`/users/${Number(user.id) + 1}`">
          Keyingi →
        </RouterLink>
      </div>
    </div>
  </div>
</template>

<style scoped>
.user-detail {
  padding: 2rem;
  max-width: 500px;
  margin: 0 auto;
}

.loading {
  text-align: center;
  font-size: 1.5rem;
}

.user-card {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.navigation {
  display: flex;
  justify-content: space-between;
  margin-top: 2rem;
  padding-top: 1rem;
  border-top: 1px solid #eee;
}

.navigation a {
  color: #42b883;
  text-decoration: none;
}
</style>
```

### Foydalanuvchilar Ro'yxati

```vue
<!-- src/views/UsersView.vue -->
<script setup>
import { ref } from 'vue'

const users = ref([
  { id: 1, name: 'Ali Valiyev', role: 'Admin' },
  { id: 2, name: 'Vali Aliyev', role: 'User' },
  { id: 3, name: 'Guli Karimova', role: 'Moderator' },
  { id: 4, name: 'Jasur Toshmatov', role: 'User' },
  { id: 5, name: 'Nilufar Saidova', role: 'User' }
])
</script>

<template>
  <div class="users">
    <h1>👥 Foydalanuvchilar</h1>
    
    <div class="users-grid">
      <RouterLink 
        v-for="user in users" 
        :key="user.id"
        :to="`/users/${user.id}`"
        class="user-card"
      >
        <h3>{{ user.name }}</h3>
        <span class="role">{{ user.role }}</span>
      </RouterLink>
    </div>
  </div>
</template>

<style scoped>
.users {
  padding: 2rem;
}

.users-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 1rem;
  margin-top: 1rem;
}

.user-card {
  display: block;
  padding: 1rem;
  background: white;
  border-radius: 8px;
  text-decoration: none;
  color: inherit;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
  transition: transform 0.2s, box-shadow 0.2s;
}

.user-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0,0,0,0.15);
}

.role {
  display: inline-block;
  padding: 0.25rem 0.5rem;
  background: #e8f5e9;
  border-radius: 4px;
  font-size: 0.8rem;
  color: #2e7d32;
}
</style>
```


---

## 🏠 Nested Routes - Ichma-ich Yo'llar

Ba'zan sahifa ichida yana sahifalar bo'lishi kerak. Masalan, Dashboard:
- `/dashboard` - Dashboard bosh sahifasi
- `/dashboard/profile` - Profil
- `/dashboard/settings` - Sozlamalar
- `/dashboard/orders` - Buyurtmalar

Bu "ichma-ich" (nested) yo'llar deyiladi.

### Nested Routes Yaratish

```javascript
// src/router/index.js
const routes = [
  {
    path: '/',
    name: 'home',
    component: HomeView
  },
  {
    path: '/dashboard',
    name: 'dashboard',
    component: () => import('../views/DashboardView.vue'),
    // children - ichki yo'llar
    children: [
      {
        // path: '' - /dashboard ga to'g'ri keladi
        path: '',
        name: 'dashboard-home',
        component: () => import('../views/dashboard/DashboardHome.vue')
      },
      {
        // path: 'profile' - /dashboard/profile ga to'g'ri keladi
        path: 'profile',
        name: 'dashboard-profile',
        component: () => import('../views/dashboard/DashboardProfile.vue')
      },
      {
        path: 'settings',
        name: 'dashboard-settings',
        component: () => import('../views/dashboard/DashboardSettings.vue')
      },
      {
        path: 'orders',
        name: 'dashboard-orders',
        component: () => import('../views/dashboard/DashboardOrders.vue')
      }
    ]
  }
]
```

### Dashboard Layout

```vue
<!-- src/views/DashboardView.vue -->
<script setup>
import { useRoute } from 'vue-router'

const route = useRoute()

const menuItems = [
  { path: '/dashboard', name: 'Bosh sahifa', icon: '🏠' },
  { path: '/dashboard/profile', name: 'Profil', icon: '👤' },
  { path: '/dashboard/orders', name: 'Buyurtmalar', icon: '📦' },
  { path: '/dashboard/settings', name: 'Sozlamalar', icon: '⚙️' }
]
</script>

<template>
  <div class="dashboard">
    <!-- Chap menyu - DOIM ko'rinadi -->
    <aside class="sidebar">
      <h2>📊 Dashboard</h2>
      
      <nav>
        <RouterLink 
          v-for="item in menuItems" 
          :key="item.path"
          :to="item.path"
          class="menu-item"
          :class="{ active: route.path === item.path }"
        >
          <span class="icon">{{ item.icon }}</span>
          <span class="text">{{ item.name }}</span>
        </RouterLink>
      </nav>
    </aside>
    
    <!-- Asosiy kontent - ALMASHADI -->
    <main class="content">
      <!-- Bu yerda ichki sahifalar ko'rsatiladi -->
      <RouterView />
    </main>
  </div>
</template>

<style scoped>
.dashboard {
  display: flex;
  min-height: 100vh;
}

.sidebar {
  width: 250px;
  background: #1a1a2e;
  color: white;
  padding: 1rem;
}

.sidebar h2 {
  margin-bottom: 2rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid #333;
}

.menu-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem 1rem;
  color: #aaa;
  text-decoration: none;
  border-radius: 8px;
  margin-bottom: 0.5rem;
  transition: all 0.2s;
}

.menu-item:hover {
  background: #16213e;
  color: white;
}

.menu-item.active {
  background: #0f3460;
  color: #42b883;
}

.icon {
  font-size: 1.2rem;
}

.content {
  flex: 1;
  padding: 2rem;
  background: #f5f5f5;
}
</style>
```

### Ichki Sahifalar

```vue
<!-- src/views/dashboard/DashboardHome.vue -->
<script setup>
import { ref } from 'vue'

const stats = ref([
  { label: 'Jami buyurtmalar', value: 156, icon: '📦', color: '#42b883' },
  { label: 'Daromad', value: '$12,450', icon: '💰', color: '#3498db' },
  { label: 'Foydalanuvchilar', value: 1234, icon: '👥', color: '#9b59b6' },
  { label: 'Mahsulotlar', value: 89, icon: '🛍️', color: '#e74c3c' }
])
</script>

<template>
  <div class="dashboard-home">
    <h1>Xush kelibsiz! 👋</h1>
    <p>Bu sizning dashboard bosh sahifangiz.</p>
    
    <div class="stats-grid">
      <div 
        v-for="stat in stats" 
        :key="stat.label" 
        class="stat-card"
        :style="{ borderLeftColor: stat.color }"
      >
        <span class="stat-icon">{{ stat.icon }}</span>
        <div class="stat-info">
          <span class="stat-value">{{ stat.value }}</span>
          <span class="stat-label">{{ stat.label }}</span>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.dashboard-home h1 {
  margin-bottom: 0.5rem;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
  margin-top: 2rem;
}

.stat-card {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1.5rem;
  background: white;
  border-radius: 8px;
  border-left: 4px solid;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

.stat-icon {
  font-size: 2rem;
}

.stat-value {
  display: block;
  font-size: 1.5rem;
  font-weight: bold;
}

.stat-label {
  color: #666;
  font-size: 0.9rem;
}
</style>
```

```vue
<!-- src/views/dashboard/DashboardProfile.vue -->
<script setup>
import { ref } from 'vue'

const user = ref({
  name: 'Ali Valiyev',
  email: 'ali@example.com',
  phone: '+998 90 123 45 67',
  avatar: '👨‍💻'
})

const isEditing = ref(false)
</script>

<template>
  <div class="profile">
    <h1>👤 Profil</h1>
    
    <div class="profile-card">
      <div class="avatar">{{ user.avatar }}</div>
      
      <div class="profile-info">
        <div class="field">
          <label>Ism:</label>
          <input v-if="isEditing" v-model="user.name" />
          <span v-else>{{ user.name }}</span>
        </div>
        
        <div class="field">
          <label>Email:</label>
          <input v-if="isEditing" v-model="user.email" type="email" />
          <span v-else>{{ user.email }}</span>
        </div>
        
        <div class="field">
          <label>Telefon:</label>
          <input v-if="isEditing" v-model="user.phone" />
          <span v-else>{{ user.phone }}</span>
        </div>
        
        <button @click="isEditing = !isEditing" class="edit-btn">
          {{ isEditing ? '💾 Saqlash' : '✏️ Tahrirlash' }}
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.profile-card {
  display: flex;
  gap: 2rem;
  padding: 2rem;
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  margin-top: 1rem;
}

.avatar {
  font-size: 5rem;
  width: 120px;
  height: 120px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f0f0f0;
  border-radius: 50%;
}

.field {
  margin-bottom: 1rem;
}

.field label {
  display: block;
  font-weight: bold;
  margin-bottom: 0.25rem;
  color: #666;
}

.field input {
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 1rem;
}

.field span {
  font-size: 1.1rem;
}

.edit-btn {
  padding: 0.75rem 1.5rem;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
}

.edit-btn:hover {
  background: #3aa876;
}
</style>
```


---

## 🧭 Programmatic Navigation - Kod Orqali Navigatsiya

Ba'zan foydalanuvchi tugma bosmasdan, kod orqali boshqa sahifaga o'tkazish kerak bo'ladi. Masalan:
- Login muvaffaqiyatli bo'lganda → Dashboard ga o'tkazish
- Forma yuborilganda → Rahmat sahifasiga o'tkazish
- Xatolik bo'lganda → Xatolik sahifasiga o'tkazish

### useRouter Hook

```vue
<script setup>
import { ref } from 'vue'
import { useRouter, useRoute } from 'vue-router'

// useRouter - navigatsiya qilish uchun
const router = useRouter()

// useRoute - hozirgi route haqida ma'lumot
const route = useRoute()

const email = ref('')
const password = ref('')
const isLoading = ref(false)
const error = ref('')

async function handleLogin() {
  isLoading.value = true
  error.value = ''
  
  try {
    // API ga so'rov (simulatsiya)
    await new Promise(resolve => setTimeout(resolve, 1000))
    
    // Muvaffaqiyatli login
    if (email.value === 'admin@test.com' && password.value === '123456') {
      // Token saqlash
      localStorage.setItem('token', 'fake-jwt-token')
      
      // Dashboard ga o'tkazish
      // 1-usul: path bilan
      router.push('/dashboard')
      
      // 2-usul: name bilan (tavsiya etiladi)
      // router.push({ name: 'dashboard' })
      
      // 3-usul: query parametrlari bilan
      // router.push({ 
      //   name: 'dashboard', 
      //   query: { welcome: 'true' } 
      // })
    } else {
      error.value = 'Email yoki parol noto\'g\'ri'
    }
  } catch (e) {
    error.value = 'Xatolik yuz berdi'
  } finally {
    isLoading.value = false
  }
}

// Orqaga qaytish
function goBack() {
  router.back()
  // yoki router.go(-1)
}

// Oldinga o'tish
function goForward() {
  router.forward()
  // yoki router.go(1)
}

// URL ni almashtirish (tarixga qo'shmasdan)
function replaceRoute() {
  // push - tarixga qo'shadi (orqaga qaytish mumkin)
  // replace - tarixga qo'shmaydi (orqaga qaytib bo'lmaydi)
  router.replace('/dashboard')
}
</script>

<template>
  <div class="login-page">
    <form @submit.prevent="handleLogin" class="login-form">
      <h1>🔐 Kirish</h1>
      
      <div v-if="error" class="error">
        {{ error }}
      </div>
      
      <div class="field">
        <label>Email:</label>
        <input 
          v-model="email" 
          type="email" 
          placeholder="admin@test.com"
          required
        />
      </div>
      
      <div class="field">
        <label>Parol:</label>
        <input 
          v-model="password" 
          type="password" 
          placeholder="123456"
          required
        />
      </div>
      
      <button type="submit" :disabled="isLoading">
        {{ isLoading ? '⏳ Kutilmoqda...' : '🚀 Kirish' }}
      </button>
      
      <p class="hint">
        Test uchun: admin@test.com / 123456
      </p>
    </form>
  </div>
</template>

<style scoped>
.login-page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.login-form {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  box-shadow: 0 10px 40px rgba(0,0,0,0.2);
  width: 100%;
  max-width: 400px;
}

.login-form h1 {
  text-align: center;
  margin-bottom: 1.5rem;
}

.error {
  background: #fee;
  color: #c00;
  padding: 0.75rem;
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

.field input {
  width: 100%;
  padding: 0.75rem;
  border: 2px solid #e0e0e0;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.2s;
}

.field input:focus {
  outline: none;
  border-color: #667eea;
}

button[type="submit"] {
  width: 100%;
  padding: 0.75rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  transition: transform 0.2s;
}

button[type="submit"]:hover:not(:disabled) {
  transform: translateY(-2px);
}

button[type="submit"]:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.hint {
  text-align: center;
  color: #888;
  font-size: 0.85rem;
  margin-top: 1rem;
}
</style>
```

### router.push vs router.replace

```javascript
// push - tarixga qo'shadi
// Home → About → Contact
// Orqaga bosilsa: Contact → About → Home

router.push('/about')
router.push('/contact')

// replace - tarixga qo'shmaydi
// Home → About (replace Contact)
// Orqaga bosilsa: About → Home (Contact yo'q)

router.replace('/contact')
```

**Qachon replace ishlatiladi?**
- Login sahifasidan keyin (orqaga qaytib login ko'rinmasligi uchun)
- Redirect qilganda
- 404 sahifasiga o'tkazganda

---

## 🔍 Query Parameters - So'rov Parametrlari

URL da qo'shimcha ma'lumot uzatish uchun query parametrlar ishlatiladi:

```
/products?category=electronics&sort=price&page=2
```

### Query Parametrlar Bilan Ishlash

```vue
<script setup>
import { ref, computed, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

// Barcha mahsulotlar
const allProducts = ref([
  { id: 1, name: 'iPhone 15', category: 'electronics', price: 999 },
  { id: 2, name: 'MacBook Pro', category: 'electronics', price: 1999 },
  { id: 3, name: 'Nike Air Max', category: 'shoes', price: 150 },
  { id: 4, name: 'Adidas Ultraboost', category: 'shoes', price: 180 },
  { id: 5, name: 'Levi\'s Jeans', category: 'clothing', price: 80 },
  { id: 6, name: 'Samsung TV', category: 'electronics', price: 799 }
])

// Kategoriyalar
const categories = ['all', 'electronics', 'shoes', 'clothing']

// Hozirgi filter (URL dan olinadi)
const currentCategory = computed(() => route.query.category || 'all')
const currentSort = computed(() => route.query.sort || 'name')

// Filterlangan mahsulotlar
const filteredProducts = computed(() => {
  let result = [...allProducts.value]
  
  // Kategoriya bo'yicha filter
  if (currentCategory.value !== 'all') {
    result = result.filter(p => p.category === currentCategory.value)
  }
  
  // Saralash
  if (currentSort.value === 'price') {
    result.sort((a, b) => a.price - b.price)
  } else if (currentSort.value === 'price-desc') {
    result.sort((a, b) => b.price - a.price)
  } else {
    result.sort((a, b) => a.name.localeCompare(b.name))
  }
  
  return result
})

// Filter o'zgartirish
function setFilter(category) {
  router.push({
    query: {
      ...route.query,  // Mavjud query larni saqlab qolish
      category: category === 'all' ? undefined : category
    }
  })
}

// Saralashni o'zgartirish
function setSort(sort) {
  router.push({
    query: {
      ...route.query,
      sort
    }
  })
}

// Barcha filterlarni tozalash
function clearFilters() {
  router.push({ query: {} })
}
</script>

<template>
  <div class="products-page">
    <h1>🛍️ Mahsulotlar</h1>
    
    <!-- Filterlar -->
    <div class="filters">
      <div class="filter-group">
        <label>Kategoriya:</label>
        <div class="filter-buttons">
          <button 
            v-for="cat in categories" 
            :key="cat"
            @click="setFilter(cat)"
            :class="{ active: currentCategory === cat }"
          >
            {{ cat === 'all' ? 'Barchasi' : cat }}
          </button>
        </div>
      </div>
      
      <div class="filter-group">
        <label>Saralash:</label>
        <select :value="currentSort" @change="setSort($event.target.value)">
          <option value="name">Nomi bo'yicha</option>
          <option value="price">Narxi (arzon → qimmat)</option>
          <option value="price-desc">Narxi (qimmat → arzon)</option>
        </select>
      </div>
      
      <button @click="clearFilters" class="clear-btn">
        🗑️ Tozalash
      </button>
    </div>
    
    <!-- Mahsulotlar -->
    <div class="products-grid">
      <div v-for="product in filteredProducts" :key="product.id" class="product-card">
        <h3>{{ product.name }}</h3>
        <span class="category">{{ product.category }}</span>
        <span class="price">${{ product.price }}</span>
      </div>
    </div>
    
    <p v-if="filteredProducts.length === 0" class="no-results">
      Mahsulot topilmadi 😔
    </p>
  </div>
</template>

<style scoped>
.products-page {
  padding: 2rem;
}

.filters {
  display: flex;
  gap: 2rem;
  align-items: flex-end;
  flex-wrap: wrap;
  margin-bottom: 2rem;
  padding: 1rem;
  background: #f5f5f5;
  border-radius: 8px;
}

.filter-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
}

.filter-buttons {
  display: flex;
  gap: 0.5rem;
}

.filter-buttons button {
  padding: 0.5rem 1rem;
  border: 2px solid #ddd;
  background: white;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.2s;
}

.filter-buttons button.active {
  border-color: #42b883;
  background: #42b883;
  color: white;
}

select {
  padding: 0.5rem 1rem;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 1rem;
}

.clear-btn {
  padding: 0.5rem 1rem;
  background: #ff6b6b;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 1rem;
}

.product-card {
  padding: 1rem;
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

.product-card h3 {
  margin-bottom: 0.5rem;
}

.category {
  display: inline-block;
  padding: 0.25rem 0.5rem;
  background: #e8f5e9;
  border-radius: 4px;
  font-size: 0.8rem;
  color: #2e7d32;
}

.price {
  display: block;
  margin-top: 0.5rem;
  font-size: 1.25rem;
  font-weight: bold;
  color: #42b883;
}

.no-results {
  text-align: center;
  font-size: 1.2rem;
  color: #888;
}
</style>
```


---

## 🚫 404 Sahifa - Topilmagan Sahifa

Foydalanuvchi mavjud bo'lmagan URL ga kirsa, 404 sahifa ko'rsatish kerak.

### 404 Route Qo'shish

```javascript
// src/router/index.js
const routes = [
  {
    path: '/',
    name: 'home',
    component: HomeView
  },
  {
    path: '/about',
    name: 'about',
    component: AboutView
  },
  // ... boshqa route lar
  
  // 404 - ENG OXIRIDA bo'lishi kerak!
  {
    // :pathMatch(.*) - har qanday path ga mos keladi
    // * - bir yoki ko'p segment
    path: '/:pathMatch(.*)*',
    name: 'not-found',
    component: () => import('../views/NotFoundView.vue')
  }
]
```

### 404 Sahifa Componenti

```vue
<!-- src/views/NotFoundView.vue -->
<script setup>
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

// Qaysi URL topilmadi
const requestedPath = route.fullPath

function goHome() {
  router.push('/')
}

function goBack() {
  router.back()
}
</script>

<template>
  <div class="not-found">
    <div class="content">
      <h1>404</h1>
      <h2>Sahifa Topilmadi 😔</h2>
      
      <p>
        Kechirasiz, <code>{{ requestedPath }}</code> sahifasi mavjud emas.
      </p>
      
      <div class="actions">
        <button @click="goHome" class="primary">
          🏠 Bosh sahifaga
        </button>
        <button @click="goBack" class="secondary">
          ← Orqaga
        </button>
      </div>
      
      <div class="suggestions">
        <h3>Balki siz quyidagilarni qidiryapsiz:</h3>
        <ul>
          <li><RouterLink to="/">Bosh sahifa</RouterLink></li>
          <li><RouterLink to="/about">Biz haqimizda</RouterLink></li>
          <li><RouterLink to="/products">Mahsulotlar</RouterLink></li>
          <li><RouterLink to="/contact">Aloqa</RouterLink></li>
        </ul>
      </div>
    </div>
  </div>
</template>

<style scoped>
.not-found {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  padding: 2rem;
}

.content {
  text-align: center;
  max-width: 500px;
}

h1 {
  font-size: 8rem;
  margin: 0;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

h2 {
  margin-bottom: 1rem;
  color: #333;
}

p {
  color: #666;
  margin-bottom: 2rem;
}

code {
  background: #f0f0f0;
  padding: 0.25rem 0.5rem;
  border-radius: 4px;
  font-family: monospace;
}

.actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-bottom: 2rem;
}

button {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  transition: transform 0.2s;
}

button:hover {
  transform: translateY(-2px);
}

.primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.secondary {
  background: white;
  border: 2px solid #ddd;
}

.suggestions {
  text-align: left;
  background: white;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.suggestions h3 {
  margin-bottom: 1rem;
  font-size: 1rem;
}

.suggestions ul {
  list-style: none;
  padding: 0;
}

.suggestions li {
  margin-bottom: 0.5rem;
}

.suggestions a {
  color: #667eea;
  text-decoration: none;
}

.suggestions a:hover {
  text-decoration: underline;
}
</style>
```

---

## 📝 To'liq Router Konfiguratsiyasi

Hamma narsani birlashtiramiz:

```javascript
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'

// Views
import HomeView from '../views/HomeView.vue'

const routes = [
  // Bosh sahifa
  {
    path: '/',
    name: 'home',
    component: HomeView
  },
  
  // Oddiy sahifalar (lazy loading)
  {
    path: '/about',
    name: 'about',
    component: () => import('../views/AboutView.vue')
  },
  
  // Foydalanuvchilar
  {
    path: '/users',
    name: 'users',
    component: () => import('../views/UsersView.vue')
  },
  {
    path: '/users/:id',
    name: 'user-detail',
    component: () => import('../views/UserDetailView.vue')
  },
  
  // Mahsulotlar
  {
    path: '/products',
    name: 'products',
    component: () => import('../views/ProductsView.vue')
  },
  {
    path: '/products/:category/:id',
    name: 'product-detail',
    component: () => import('../views/ProductDetailView.vue')
  },
  
  // Auth
  {
    path: '/login',
    name: 'login',
    component: () => import('../views/LoginView.vue')
  },
  
  // Dashboard (nested routes)
  {
    path: '/dashboard',
    name: 'dashboard',
    component: () => import('../views/DashboardView.vue'),
    children: [
      {
        path: '',
        name: 'dashboard-home',
        component: () => import('../views/dashboard/DashboardHome.vue')
      },
      {
        path: 'profile',
        name: 'dashboard-profile',
        component: () => import('../views/dashboard/DashboardProfile.vue')
      },
      {
        path: 'settings',
        name: 'dashboard-settings',
        component: () => import('../views/dashboard/DashboardSettings.vue')
      },
      {
        path: 'orders',
        name: 'dashboard-orders',
        component: () => import('../views/dashboard/DashboardOrders.vue')
      }
    ]
  },
  
  // 404 - ENG OXIRIDA!
  {
    path: '/:pathMatch(.*)*',
    name: 'not-found',
    component: () => import('../views/NotFoundView.vue')
  }
]

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes,
  
  // Sahifa o'zgarganda yuqoriga scroll
  scrollBehavior(to, from, savedPosition) {
    if (savedPosition) {
      return savedPosition
    }
    return { top: 0, behavior: 'smooth' }
  }
})

export default router
```

---

## 🎯 Xulosa

| Tushuncha | Tavsif |
|-----------|--------|
| `RouterView` | Sahifalar ko'rsatiladigan joy |
| `RouterLink` | Sahifalar o'rtasida havola |
| `useRoute()` | Hozirgi route haqida ma'lumot |
| `useRouter()` | Navigatsiya qilish uchun |
| Dynamic routes | `/users/:id` - o'zgaruvchan qism |
| Nested routes | Ichma-ich sahifalar |
| Query params | `?category=shoes&sort=price` |
| `router.push()` | Yangi sahifaga o'tish |
| `router.replace()` | Tarixsiz o'tish |
| `router.back()` | Orqaga qaytish |

---

## 🔗 Keyingi Mavzu

[25-Kun: Advanced Routing →](./25-router-advanced.md)

Keyingi darsda:
- Navigation Guards (himoya)
- Route Meta Fields
- Lazy Loading optimizatsiya
- Named Views
- va boshqalar...
