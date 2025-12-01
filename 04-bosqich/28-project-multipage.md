# 📘 28-Kun: Loyiha - Multi-page Application

## 🎯 Bugungi Maqsad

Bugun o'rgangan barcha bilimlarimizni birlashtirib, to'liq multi-page application yaratamiz:
- Vue Router (navigatsiya)
- Pinia (state management)
- Authentication
- Protected routes
- CRUD operatsiyalar

---

## 🏗️ Loyiha: Task Manager

Biz "Task Manager" ilovasi yaratamiz:
- 👤 Foydalanuvchi ro'yxatdan o'tishi va kirishi
- 📋 Vazifalar yaratish, o'qish, yangilash, o'chirish (CRUD)
- 🏷️ Vazifalarni kategoriyalash
- ✅ Vazifalarni bajarilgan deb belgilash
- 🔍 Qidirish va filtrlash

---

## 📁 Loyiha Tuzilishi

```
src/
├── assets/
│   └── styles/
│       └── main.css
├── components/
│   ├── common/
│   │   ├── AppHeader.vue
│   │   ├── AppFooter.vue
│   │   ├── LoadingSpinner.vue
│   │   └── EmptyState.vue
│   ├── tasks/
│   │   ├── TaskCard.vue
│   │   ├── TaskForm.vue
│   │   ├── TaskList.vue
│   │   └── TaskFilters.vue
│   └── auth/
│       ├── LoginForm.vue
│       └── RegisterForm.vue
├── composables/
│   └── useApi.js
├── layouts/
│   ├── DefaultLayout.vue
│   └── AuthLayout.vue
├── router/
│   └── index.js
├── stores/
│   ├── auth.js
│   ├── tasks.js
│   └── index.js
├── views/
│   ├── HomeView.vue
│   ├── auth/
│   │   ├── LoginView.vue
│   │   └── RegisterView.vue
│   ├── tasks/
│   │   ├── TasksView.vue
│   │   ├── TaskDetailView.vue
│   │   └── TaskCreateView.vue
│   └── errors/
│       ├── NotFoundView.vue
│       └── ForbiddenView.vue
├── App.vue
└── main.js
```

---

## 🛠️ 1-Qadam: Loyihani Sozlash

### main.js

```javascript
// src/main.js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate'
import App from './App.vue'
import router from './router'
import './assets/styles/main.css'

const app = createApp(App)

// Pinia
const pinia = createPinia()
pinia.use(piniaPluginPersistedstate)
app.use(pinia)

// Router
app.use(router)

app.mount('#app')
```

### Global Styles

```css
/* src/assets/styles/main.css */
:root {
  --primary: #42b883;
  --primary-dark: #3aa876;
  --secondary: #35495e;
  --danger: #e74c3c;
  --warning: #f39c12;
  --success: #27ae60;
  --gray-100: #f8f9fa;
  --gray-200: #e9ecef;
  --gray-300: #dee2e6;
  --gray-500: #adb5bd;
  --gray-700: #495057;
  --gray-900: #212529;
  --shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  --radius: 8px;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  background: var(--gray-100);
  color: var(--gray-900);
  line-height: 1.6;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

/* Buttons */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: var(--radius);
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-primary {
  background: var(--primary);
  color: white;
}

.btn-primary:hover {
  background: var(--primary-dark);
}

.btn-secondary {
  background: var(--gray-200);
  color: var(--gray-700);
}

.btn-danger {
  background: var(--danger);
  color: white;
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* Forms */
.form-group {
  margin-bottom: 1rem;
}

.form-label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
  color: var(--gray-700);
}

.form-input {
  width: 100%;
  padding: 0.75rem 1rem;
  border: 2px solid var(--gray-300);
  border-radius: var(--radius);
  font-size: 1rem;
  transition: border-color 0.2s;
}

.form-input:focus {
  outline: none;
  border-color: var(--primary);
}

.form-error {
  color: var(--danger);
  font-size: 0.875rem;
  margin-top: 0.25rem;
}

/* Cards */
.card {
  background: white;
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  overflow: hidden;
}

.card-header {
  padding: 1rem 1.5rem;
  border-bottom: 1px solid var(--gray-200);
}

.card-body {
  padding: 1.5rem;
}

/* Alerts */
.alert {
  padding: 1rem;
  border-radius: var(--radius);
  margin-bottom: 1rem;
}

.alert-error {
  background: #fee;
  color: var(--danger);
  border: 1px solid #fcc;
}

.alert-success {
  background: #efe;
  color: var(--success);
  border: 1px solid #cfc;
}
```


---

## 🔐 2-Qadam: Auth Store

```javascript
// src/stores/auth.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import { useRouter } from 'vue-router'

// Fake API (real loyihada backend ishlatiladi)
const fakeUsers = [
  { id: 1, email: 'admin@test.com', password: '123456', name: 'Admin', role: 'admin' },
  { id: 2, email: 'user@test.com', password: '123456', name: 'User', role: 'user' }
]

export const useAuthStore = defineStore('auth', () => {
  const router = useRouter()
  
  // State
  const user = ref(null)
  const token = ref(null)
  const isLoading = ref(false)
  const error = ref(null)
  
  // Getters
  const isAuthenticated = computed(() => !!token.value && !!user.value)
  const isAdmin = computed(() => user.value?.role === 'admin')
  const userName = computed(() => user.value?.name || 'Mehmon')
  
  // Actions
  async function login(credentials) {
    isLoading.value = true
    error.value = null
    
    try {
      // Fake API delay
      await new Promise(resolve => setTimeout(resolve, 1000))
      
      // Foydalanuvchini topish
      const foundUser = fakeUsers.find(
        u => u.email === credentials.email && u.password === credentials.password
      )
      
      if (!foundUser) {
        throw new Error('Email yoki parol noto\'g\'ri')
      }
      
      // Token yaratish (fake)
      const fakeToken = btoa(JSON.stringify({ userId: foundUser.id, exp: Date.now() + 86400000 }))
      
      // State yangilash
      user.value = { id: foundUser.id, email: foundUser.email, name: foundUser.name, role: foundUser.role }
      token.value = fakeToken
      
      // Redirect
      const redirect = router.currentRoute.value.query.redirect || '/tasks'
      router.push(redirect)
      
      return { success: true }
    } catch (e) {
      error.value = e.message
      throw e
    } finally {
      isLoading.value = false
    }
  }
  
  async function register(userData) {
    isLoading.value = true
    error.value = null
    
    try {
      await new Promise(resolve => setTimeout(resolve, 1000))
      
      // Email tekshirish
      if (fakeUsers.some(u => u.email === userData.email)) {
        throw new Error('Bu email allaqachon ro\'yxatdan o\'tgan')
      }
      
      // Yangi foydalanuvchi (fake)
      const newUser = {
        id: fakeUsers.length + 1,
        email: userData.email,
        password: userData.password,
        name: userData.name,
        role: 'user'
      }
      
      fakeUsers.push(newUser)
      
      // Auto login
      const fakeToken = btoa(JSON.stringify({ userId: newUser.id, exp: Date.now() + 86400000 }))
      user.value = { id: newUser.id, email: newUser.email, name: newUser.name, role: newUser.role }
      token.value = fakeToken
      
      router.push('/tasks')
      
      return { success: true }
    } catch (e) {
      error.value = e.message
      throw e
    } finally {
      isLoading.value = false
    }
  }
  
  function logout() {
    user.value = null
    token.value = null
    router.push('/login')
  }
  
  function clearError() {
    error.value = null
  }
  
  return {
    user,
    token,
    isLoading,
    error,
    isAuthenticated,
    isAdmin,
    userName,
    login,
    register,
    logout,
    clearError
  }
}, {
  persist: {
    paths: ['user', 'token']
  }
})
```

---

## 📋 3-Qadam: Tasks Store

```javascript
// src/stores/tasks.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import { useAuthStore } from './auth'

// Fake tasks
const fakeTasks = [
  { id: 1, userId: 1, title: 'Vue Router o\'rganish', description: 'Navigation guards va lazy loading', category: 'learning', priority: 'high', completed: true, createdAt: '2025-11-01' },
  { id: 2, userId: 1, title: 'Pinia o\'rganish', description: 'State management asoslari', category: 'learning', priority: 'high', completed: true, createdAt: '2025-11-05' },
  { id: 3, userId: 1, title: 'Loyiha yaratish', description: 'Task Manager ilovasi', category: 'project', priority: 'medium', completed: false, createdAt: '2025-11-10' },
  { id: 4, userId: 2, title: 'Kitob o\'qish', description: 'Clean Code kitobi', category: 'personal', priority: 'low', completed: false, createdAt: '2025-11-15' }
]

export const useTasksStore = defineStore('tasks', () => {
  const authStore = useAuthStore()
  
  // State
  const tasks = ref([])
  const isLoading = ref(false)
  const error = ref(null)
  const filter = ref({
    search: '',
    category: 'all',
    status: 'all',
    priority: 'all'
  })
  
  // Getters
  const userTasks = computed(() => {
    if (!authStore.user) return []
    return tasks.value.filter(t => t.userId === authStore.user.id)
  })
  
  const filteredTasks = computed(() => {
    let result = [...userTasks.value]
    
    // Search
    if (filter.value.search) {
      const search = filter.value.search.toLowerCase()
      result = result.filter(t => 
        t.title.toLowerCase().includes(search) ||
        t.description.toLowerCase().includes(search)
      )
    }
    
    // Category
    if (filter.value.category !== 'all') {
      result = result.filter(t => t.category === filter.value.category)
    }
    
    // Status
    if (filter.value.status !== 'all') {
      const isCompleted = filter.value.status === 'completed'
      result = result.filter(t => t.completed === isCompleted)
    }
    
    // Priority
    if (filter.value.priority !== 'all') {
      result = result.filter(t => t.priority === filter.value.priority)
    }
    
    return result
  })
  
  const stats = computed(() => ({
    total: userTasks.value.length,
    completed: userTasks.value.filter(t => t.completed).length,
    pending: userTasks.value.filter(t => !t.completed).length,
    highPriority: userTasks.value.filter(t => t.priority === 'high' && !t.completed).length
  }))
  
  const categories = computed(() => {
    const cats = [...new Set(userTasks.value.map(t => t.category))]
    return ['all', ...cats]
  })
  
  // Actions
  async function fetchTasks() {
    if (!authStore.user) return
    
    isLoading.value = true
    error.value = null
    
    try {
      await new Promise(resolve => setTimeout(resolve, 500))
      tasks.value = [...fakeTasks]
    } catch (e) {
      error.value = e.message
    } finally {
      isLoading.value = false
    }
  }
  
  async function createTask(taskData) {
    if (!authStore.user) throw new Error('Login qiling')
    
    isLoading.value = true
    
    try {
      await new Promise(resolve => setTimeout(resolve, 500))
      
      const newTask = {
        id: Date.now(),
        userId: authStore.user.id,
        ...taskData,
        completed: false,
        createdAt: new Date().toISOString().split('T')[0]
      }
      
      tasks.value.push(newTask)
      fakeTasks.push(newTask)
      
      return newTask
    } finally {
      isLoading.value = false
    }
  }
  
  async function updateTask(taskId, updates) {
    isLoading.value = true
    
    try {
      await new Promise(resolve => setTimeout(resolve, 300))
      
      const index = tasks.value.findIndex(t => t.id === taskId)
      if (index > -1) {
        tasks.value[index] = { ...tasks.value[index], ...updates }
      }
      
      // Fake DB update
      const fakeIndex = fakeTasks.findIndex(t => t.id === taskId)
      if (fakeIndex > -1) {
        fakeTasks[fakeIndex] = { ...fakeTasks[fakeIndex], ...updates }
      }
    } finally {
      isLoading.value = false
    }
  }
  
  async function deleteTask(taskId) {
    isLoading.value = true
    
    try {
      await new Promise(resolve => setTimeout(resolve, 300))
      
      tasks.value = tasks.value.filter(t => t.id !== taskId)
      
      // Fake DB delete
      const index = fakeTasks.findIndex(t => t.id === taskId)
      if (index > -1) {
        fakeTasks.splice(index, 1)
      }
    } finally {
      isLoading.value = false
    }
  }
  
  async function toggleComplete(taskId) {
    const task = tasks.value.find(t => t.id === taskId)
    if (task) {
      await updateTask(taskId, { completed: !task.completed })
    }
  }
  
  function setFilter(key, value) {
    filter.value[key] = value
  }
  
  function resetFilters() {
    filter.value = {
      search: '',
      category: 'all',
      status: 'all',
      priority: 'all'
    }
  }
  
  function getTaskById(id) {
    return tasks.value.find(t => t.id === Number(id))
  }
  
  return {
    tasks,
    isLoading,
    error,
    filter,
    userTasks,
    filteredTasks,
    stats,
    categories,
    fetchTasks,
    createTask,
    updateTask,
    deleteTask,
    toggleComplete,
    setFilter,
    resetFilters,
    getTaskById
  }
})
```


---

## 🛤️ 4-Qadam: Router

```javascript
// src/router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import { useAuthStore } from '@/stores/auth'

const routes = [
  // Public
  {
    path: '/',
    name: 'home',
    component: () => import('@/views/HomeView.vue'),
    meta: { title: 'Bosh Sahifa' }
  },
  
  // Auth (faqat mehmonlar)
  {
    path: '/login',
    name: 'login',
    component: () => import('@/views/auth/LoginView.vue'),
    meta: { title: 'Kirish', guestOnly: true }
  },
  {
    path: '/register',
    name: 'register',
    component: () => import('@/views/auth/RegisterView.vue'),
    meta: { title: 'Ro\'yxatdan o\'tish', guestOnly: true }
  },
  
  // Protected (faqat login qilganlar)
  {
    path: '/tasks',
    name: 'tasks',
    component: () => import('@/views/tasks/TasksView.vue'),
    meta: { title: 'Vazifalar', requiresAuth: true }
  },
  {
    path: '/tasks/create',
    name: 'task-create',
    component: () => import('@/views/tasks/TaskCreateView.vue'),
    meta: { title: 'Yangi Vazifa', requiresAuth: true }
  },
  {
    path: '/tasks/:id',
    name: 'task-detail',
    component: () => import('@/views/tasks/TaskDetailView.vue'),
    meta: { title: 'Vazifa', requiresAuth: true }
  },
  {
    path: '/tasks/:id/edit',
    name: 'task-edit',
    component: () => import('@/views/tasks/TaskEditView.vue'),
    meta: { title: 'Vazifani Tahrirlash', requiresAuth: true }
  },
  
  // Errors
  {
    path: '/forbidden',
    name: 'forbidden',
    component: () => import('@/views/errors/ForbiddenView.vue'),
    meta: { title: 'Ruxsat Yo\'q' }
  },
  {
    path: '/:pathMatch(.*)*',
    name: 'not-found',
    component: () => import('@/views/errors/NotFoundView.vue'),
    meta: { title: 'Topilmadi' }
  }
]

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes,
  scrollBehavior(to, from, savedPosition) {
    if (savedPosition) return savedPosition
    return { top: 0, behavior: 'smooth' }
  }
})

// Navigation Guards
router.beforeEach((to, from, next) => {
  const authStore = useAuthStore()
  
  // Guest only (login, register)
  if (to.meta.guestOnly && authStore.isAuthenticated) {
    return next({ name: 'tasks' })
  }
  
  // Requires auth
  if (to.meta.requiresAuth && !authStore.isAuthenticated) {
    return next({ name: 'login', query: { redirect: to.fullPath } })
  }
  
  next()
})

// Page title
router.afterEach((to) => {
  document.title = to.meta.title 
    ? `${to.meta.title} | Task Manager` 
    : 'Task Manager'
})

export default router
```

---

## 🎨 5-Qadam: Components

### AppHeader

```vue
<!-- src/components/common/AppHeader.vue -->
<script setup>
import { storeToRefs } from 'pinia'
import { useAuthStore } from '@/stores/auth'

const authStore = useAuthStore()
const { isAuthenticated, userName } = storeToRefs(authStore)
</script>

<template>
  <header class="app-header">
    <div class="container header-content">
      <RouterLink to="/" class="logo">
        📋 Task Manager
      </RouterLink>
      
      <nav class="nav">
        <template v-if="isAuthenticated">
          <RouterLink to="/tasks" class="nav-link">
            Vazifalar
          </RouterLink>
          <RouterLink to="/tasks/create" class="nav-link">
            + Yangi
          </RouterLink>
          
          <div class="user-menu">
            <span class="user-name">👤 {{ userName }}</span>
            <button @click="authStore.logout()" class="btn-logout">
              Chiqish
            </button>
          </div>
        </template>
        
        <template v-else>
          <RouterLink to="/login" class="nav-link">
            Kirish
          </RouterLink>
          <RouterLink to="/register" class="btn btn-primary btn-sm">
            Ro'yxatdan o'tish
          </RouterLink>
        </template>
      </nav>
    </div>
  </header>
</template>

<style scoped>
.app-header {
  background: white;
  box-shadow: var(--shadow);
  position: sticky;
  top: 0;
  z-index: 100;
}

.header-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 60px;
}

.logo {
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--primary);
  text-decoration: none;
}

.nav {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.nav-link {
  color: var(--gray-700);
  text-decoration: none;
  padding: 0.5rem;
  transition: color 0.2s;
}

.nav-link:hover,
.nav-link.router-link-active {
  color: var(--primary);
}

.user-menu {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-left: 1rem;
  padding-left: 1rem;
  border-left: 1px solid var(--gray-300);
}

.user-name {
  color: var(--gray-700);
}

.btn-logout {
  background: none;
  border: none;
  color: var(--danger);
  cursor: pointer;
  font-size: 0.9rem;
}

.btn-sm {
  padding: 0.5rem 1rem;
  font-size: 0.9rem;
}
</style>
```

### TaskCard

```vue
<!-- src/components/tasks/TaskCard.vue -->
<script setup>
import { computed } from 'vue'
import { useTasksStore } from '@/stores/tasks'

const props = defineProps({
  task: {
    type: Object,
    required: true
  }
})

const tasksStore = useTasksStore()

const priorityColors = {
  high: '#e74c3c',
  medium: '#f39c12',
  low: '#27ae60'
}

const priorityLabels = {
  high: 'Yuqori',
  medium: 'O\'rta',
  low: 'Past'
}

const categoryIcons = {
  learning: '📚',
  project: '💼',
  personal: '🏠',
  work: '🏢'
}

const priorityColor = computed(() => priorityColors[props.task.priority])
const priorityLabel = computed(() => priorityLabels[props.task.priority])
const categoryIcon = computed(() => categoryIcons[props.task.category] || '📌')

async function handleToggle() {
  await tasksStore.toggleComplete(props.task.id)
}

async function handleDelete() {
  if (confirm('Bu vazifani o\'chirmoqchimisiz?')) {
    await tasksStore.deleteTask(props.task.id)
  }
}
</script>

<template>
  <div class="task-card" :class="{ completed: task.completed }">
    <div class="task-checkbox">
      <input 
        type="checkbox" 
        :checked="task.completed"
        @change="handleToggle"
      />
    </div>
    
    <div class="task-content">
      <div class="task-header">
        <span class="category">{{ categoryIcon }} {{ task.category }}</span>
        <span 
          class="priority" 
          :style="{ backgroundColor: priorityColor }"
        >
          {{ priorityLabel }}
        </span>
      </div>
      
      <h3 class="task-title">
        <RouterLink :to="`/tasks/${task.id}`">
          {{ task.title }}
        </RouterLink>
      </h3>
      
      <p class="task-description">{{ task.description }}</p>
      
      <div class="task-footer">
        <span class="task-date">📅 {{ task.createdAt }}</span>
        
        <div class="task-actions">
          <RouterLink :to="`/tasks/${task.id}/edit`" class="action-btn edit">
            ✏️
          </RouterLink>
          <button @click="handleDelete" class="action-btn delete">
            🗑️
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.task-card {
  display: flex;
  gap: 1rem;
  padding: 1rem;
  background: white;
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  transition: all 0.2s;
}

.task-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.15);
}

.task-card.completed {
  opacity: 0.7;
}

.task-card.completed .task-title {
  text-decoration: line-through;
  color: var(--gray-500);
}

.task-checkbox {
  padding-top: 0.25rem;
}

.task-checkbox input {
  width: 20px;
  height: 20px;
  cursor: pointer;
}

.task-content {
  flex: 1;
}

.task-header {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
}

.category {
  font-size: 0.8rem;
  color: var(--gray-500);
}

.priority {
  font-size: 0.7rem;
  color: white;
  padding: 0.15rem 0.5rem;
  border-radius: 20px;
}

.task-title {
  margin-bottom: 0.5rem;
}

.task-title a {
  color: var(--gray-900);
  text-decoration: none;
}

.task-title a:hover {
  color: var(--primary);
}

.task-description {
  color: var(--gray-500);
  font-size: 0.9rem;
  margin-bottom: 0.75rem;
}

.task-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.task-date {
  font-size: 0.8rem;
  color: var(--gray-500);
}

.task-actions {
  display: flex;
  gap: 0.5rem;
}

.action-btn {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 1rem;
  opacity: 0.5;
  transition: opacity 0.2s;
}

.action-btn:hover {
  opacity: 1;
}

.action-btn.edit:hover {
  color: var(--primary);
}

.action-btn.delete:hover {
  color: var(--danger);
}
</style>
```


### TaskFilters

```vue
<!-- src/components/tasks/TaskFilters.vue -->
<script setup>
import { storeToRefs } from 'pinia'
import { useTasksStore } from '@/stores/tasks'

const tasksStore = useTasksStore()
const { filter, categories, stats } = storeToRefs(tasksStore)
</script>

<template>
  <div class="task-filters">
    <!-- Stats -->
    <div class="stats">
      <div class="stat">
        <span class="stat-value">{{ stats.total }}</span>
        <span class="stat-label">Jami</span>
      </div>
      <div class="stat completed">
        <span class="stat-value">{{ stats.completed }}</span>
        <span class="stat-label">Bajarilgan</span>
      </div>
      <div class="stat pending">
        <span class="stat-value">{{ stats.pending }}</span>
        <span class="stat-label">Kutilmoqda</span>
      </div>
      <div class="stat high" v-if="stats.highPriority > 0">
        <span class="stat-value">{{ stats.highPriority }}</span>
        <span class="stat-label">Muhim</span>
      </div>
    </div>
    
    <!-- Filters -->
    <div class="filters">
      <!-- Search -->
      <div class="filter-group search">
        <input 
          type="text"
          :value="filter.search"
          @input="tasksStore.setFilter('search', $event.target.value)"
          placeholder="🔍 Qidirish..."
          class="form-input"
        />
      </div>
      
      <!-- Category -->
      <div class="filter-group">
        <select 
          :value="filter.category"
          @change="tasksStore.setFilter('category', $event.target.value)"
          class="form-input"
        >
          <option value="all">Barcha kategoriyalar</option>
          <option v-for="cat in categories.filter(c => c !== 'all')" :key="cat" :value="cat">
            {{ cat }}
          </option>
        </select>
      </div>
      
      <!-- Status -->
      <div class="filter-group">
        <select 
          :value="filter.status"
          @change="tasksStore.setFilter('status', $event.target.value)"
          class="form-input"
        >
          <option value="all">Barcha status</option>
          <option value="pending">Kutilmoqda</option>
          <option value="completed">Bajarilgan</option>
        </select>
      </div>
      
      <!-- Priority -->
      <div class="filter-group">
        <select 
          :value="filter.priority"
          @change="tasksStore.setFilter('priority', $event.target.value)"
          class="form-input"
        >
          <option value="all">Barcha muhimlik</option>
          <option value="high">Yuqori</option>
          <option value="medium">O'rta</option>
          <option value="low">Past</option>
        </select>
      </div>
      
      <!-- Reset -->
      <button @click="tasksStore.resetFilters()" class="btn btn-secondary">
        🔄 Tozalash
      </button>
    </div>
  </div>
</template>

<style scoped>
.task-filters {
  background: white;
  border-radius: var(--radius);
  padding: 1.5rem;
  margin-bottom: 1.5rem;
  box-shadow: var(--shadow);
}

.stats {
  display: flex;
  gap: 1.5rem;
  margin-bottom: 1.5rem;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid var(--gray-200);
}

.stat {
  text-align: center;
}

.stat-value {
  display: block;
  font-size: 1.5rem;
  font-weight: bold;
  color: var(--gray-700);
}

.stat.completed .stat-value {
  color: var(--success);
}

.stat.pending .stat-value {
  color: var(--warning);
}

.stat.high .stat-value {
  color: var(--danger);
}

.stat-label {
  font-size: 0.8rem;
  color: var(--gray-500);
}

.filters {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  align-items: center;
}

.filter-group {
  flex: 1;
  min-width: 150px;
}

.filter-group.search {
  flex: 2;
}

.filter-group .form-input {
  width: 100%;
}
</style>
```

---

## 📄 6-Qadam: Views

### LoginView

```vue
<!-- src/views/auth/LoginView.vue -->
<script setup>
import { ref } from 'vue'
import { storeToRefs } from 'pinia'
import { useAuthStore } from '@/stores/auth'

const authStore = useAuthStore()
const { isLoading, error } = storeToRefs(authStore)

const form = ref({
  email: '',
  password: ''
})

async function handleSubmit() {
  try {
    await authStore.login(form.value)
  } catch (e) {
    // Error already in store
  }
}
</script>

<template>
  <div class="auth-page">
    <div class="auth-card">
      <h1>🔐 Kirish</h1>
      <p class="subtitle">Hisobingizga kiring</p>
      
      <div v-if="error" class="alert alert-error">
        {{ error }}
      </div>
      
      <form @submit.prevent="handleSubmit">
        <div class="form-group">
          <label class="form-label">Email</label>
          <input 
            v-model="form.email"
            type="email"
            class="form-input"
            placeholder="email@example.com"
            required
          />
        </div>
        
        <div class="form-group">
          <label class="form-label">Parol</label>
          <input 
            v-model="form.password"
            type="password"
            class="form-input"
            placeholder="••••••"
            required
          />
        </div>
        
        <button type="submit" class="btn btn-primary btn-block" :disabled="isLoading">
          {{ isLoading ? '⏳ Kutilmoqda...' : '🚀 Kirish' }}
        </button>
      </form>
      
      <p class="auth-footer">
        Hisobingiz yo'qmi? 
        <RouterLink to="/register">Ro'yxatdan o'ting</RouterLink>
      </p>
      
      <div class="test-credentials">
        <p><strong>Test uchun:</strong></p>
        <p>admin@test.com / 123456</p>
        <p>user@test.com / 123456</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
.auth-page {
  min-height: calc(100vh - 60px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
}

.auth-card {
  background: white;
  padding: 2rem;
  border-radius: var(--radius);
  box-shadow: var(--shadow);
  width: 100%;
  max-width: 400px;
}

.auth-card h1 {
  text-align: center;
  margin-bottom: 0.5rem;
}

.subtitle {
  text-align: center;
  color: var(--gray-500);
  margin-bottom: 1.5rem;
}

.btn-block {
  width: 100%;
}

.auth-footer {
  text-align: center;
  margin-top: 1.5rem;
  color: var(--gray-500);
}

.auth-footer a {
  color: var(--primary);
}

.test-credentials {
  margin-top: 1.5rem;
  padding: 1rem;
  background: var(--gray-100);
  border-radius: var(--radius);
  font-size: 0.85rem;
  color: var(--gray-500);
}

.test-credentials p {
  margin: 0.25rem 0;
}
</style>
```

### TasksView

```vue
<!-- src/views/tasks/TasksView.vue -->
<script setup>
import { onMounted } from 'vue'
import { storeToRefs } from 'pinia'
import { useTasksStore } from '@/stores/tasks'
import TaskCard from '@/components/tasks/TaskCard.vue'
import TaskFilters from '@/components/tasks/TaskFilters.vue'

const tasksStore = useTasksStore()
const { filteredTasks, isLoading } = storeToRefs(tasksStore)

onMounted(() => {
  tasksStore.fetchTasks()
})
</script>

<template>
  <div class="tasks-page">
    <div class="container">
      <div class="page-header">
        <h1>📋 Vazifalar</h1>
        <RouterLink to="/tasks/create" class="btn btn-primary">
          ➕ Yangi Vazifa
        </RouterLink>
      </div>
      
      <TaskFilters />
      
      <div v-if="isLoading" class="loading">
        ⏳ Yuklanmoqda...
      </div>
      
      <div v-else-if="filteredTasks.length === 0" class="empty">
        <p>😔 Vazifalar topilmadi</p>
        <RouterLink to="/tasks/create" class="btn btn-primary">
          Birinchi vazifani yarating
        </RouterLink>
      </div>
      
      <div v-else class="tasks-grid">
        <TaskCard 
          v-for="task in filteredTasks" 
          :key="task.id" 
          :task="task" 
        />
      </div>
    </div>
  </div>
</template>

<style scoped>
.tasks-page {
  padding: 2rem 0;
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1.5rem;
}

.loading,
.empty {
  text-align: center;
  padding: 3rem;
  background: white;
  border-radius: var(--radius);
}

.empty p {
  font-size: 1.2rem;
  margin-bottom: 1rem;
}

.tasks-grid {
  display: grid;
  gap: 1rem;
}
</style>
```

### TaskCreateView

```vue
<!-- src/views/tasks/TaskCreateView.vue -->
<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { useTasksStore } from '@/stores/tasks'

const router = useRouter()
const tasksStore = useTasksStore()

const form = ref({
  title: '',
  description: '',
  category: 'personal',
  priority: 'medium'
})

const isSubmitting = ref(false)
const error = ref(null)

async function handleSubmit() {
  if (!form.value.title.trim()) {
    error.value = 'Sarlavha kiritilishi shart'
    return
  }
  
  isSubmitting.value = true
  error.value = null
  
  try {
    await tasksStore.createTask(form.value)
    router.push('/tasks')
  } catch (e) {
    error.value = e.message
  } finally {
    isSubmitting.value = false
  }
}
</script>

<template>
  <div class="task-create-page">
    <div class="container">
      <div class="page-header">
        <RouterLink to="/tasks" class="back-link">
          ← Orqaga
        </RouterLink>
        <h1>➕ Yangi Vazifa</h1>
      </div>
      
      <div class="card">
        <div class="card-body">
          <div v-if="error" class="alert alert-error">
            {{ error }}
          </div>
          
          <form @submit.prevent="handleSubmit">
            <div class="form-group">
              <label class="form-label">Sarlavha *</label>
              <input 
                v-model="form.title"
                type="text"
                class="form-input"
                placeholder="Vazifa sarlavhasi"
                required
              />
            </div>
            
            <div class="form-group">
              <label class="form-label">Tavsif</label>
              <textarea 
                v-model="form.description"
                class="form-input"
                rows="4"
                placeholder="Vazifa haqida batafsil..."
              ></textarea>
            </div>
            
            <div class="form-row">
              <div class="form-group">
                <label class="form-label">Kategoriya</label>
                <select v-model="form.category" class="form-input">
                  <option value="personal">🏠 Shaxsiy</option>
                  <option value="work">🏢 Ish</option>
                  <option value="learning">📚 O'rganish</option>
                  <option value="project">💼 Loyiha</option>
                </select>
              </div>
              
              <div class="form-group">
                <label class="form-label">Muhimlik</label>
                <select v-model="form.priority" class="form-input">
                  <option value="low">🟢 Past</option>
                  <option value="medium">🟡 O'rta</option>
                  <option value="high">🔴 Yuqori</option>
                </select>
              </div>
            </div>
            
            <div class="form-actions">
              <RouterLink to="/tasks" class="btn btn-secondary">
                Bekor qilish
              </RouterLink>
              <button type="submit" class="btn btn-primary" :disabled="isSubmitting">
                {{ isSubmitting ? '⏳ Saqlanmoqda...' : '💾 Saqlash' }}
              </button>
            </div>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.task-create-page {
  padding: 2rem 0;
}

.page-header {
  margin-bottom: 1.5rem;
}

.back-link {
  color: var(--gray-500);
  text-decoration: none;
  font-size: 0.9rem;
}

.back-link:hover {
  color: var(--primary);
}

.page-header h1 {
  margin-top: 0.5rem;
}

.card {
  max-width: 600px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.form-actions {
  display: flex;
  gap: 1rem;
  justify-content: flex-end;
  margin-top: 1.5rem;
  padding-top: 1.5rem;
  border-top: 1px solid var(--gray-200);
}

textarea.form-input {
  resize: vertical;
}
</style>
```


### App.vue

```vue
<!-- src/App.vue -->
<script setup>
import AppHeader from '@/components/common/AppHeader.vue'
</script>

<template>
  <div id="app">
    <AppHeader />
    <RouterView />
  </div>
</template>

<style>
#app {
  min-height: 100vh;
}
</style>
```

---

## 🎯 Xulosa

Bu loyihada biz quyidagilarni qo'lladik:

| Texnologiya | Ishlatilgan Joy |
|-------------|-----------------|
| Vue Router | Sahifalar navigatsiyasi |
| Navigation Guards | Auth himoyasi |
| Pinia | State management |
| Store Composition | Auth + Tasks integratsiyasi |
| Persistence | Token saqlash |
| Computed | Filtrlash, statistika |
| Async Actions | API calls |

### Loyihani Ishga Tushirish

```bash
# Dependencies o'rnatish
npm install

# Development server
npm run dev

# Build
npm run build
```

---

## 🔗 Keyingi Mavzu

[29-Kun: E-commerce Loyihasi →](./29-project-ecommerce.md)

Keyingi darsda:
- Kattaroq loyiha
- Mahsulotlar katalogi
- Savat funksionalligi
- Checkout jarayoni
