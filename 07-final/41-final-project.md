# 📘 41-50 Kun: Final Project - Full-Stack Vue Application

## 🎯 Maqsad

O'rganilgan barcha bilimlarni amalda qo'llab, professional darajadagi loyiha yaratish.

---

## 🏆 Loyiha Tanlash

Quyidagi loyihalardan birini tanlang:

### 1. 📋 TaskFlow - Project Management Tool

**Trello/Jira kabi loyiha boshqaruv tizimi**

Xususiyatlar:
- Boards, Lists, Cards (Drag & Drop)
- Team collaboration
- Real-time updates (WebSocket)
- File attachments
- Comments va mentions
- Due dates va reminders
- Activity log

Texnologiyalar:
- Vue 3 + TypeScript
- Pinia (state management)
- Vue Router
- TanStack Query
- Socket.io (real-time)
- Shadcn-vue (UI)

---

### 2. 🛒 ShopVue - E-commerce Platform

**Amazon/Shopify kabi online do'kon**

Xususiyatlar:
- Product catalog
- Shopping cart
- Checkout flow
- Payment integration
- Order tracking
- User reviews
- Admin dashboard

Texnologiyalar:
- Vue 3 + TypeScript
- Pinia
- Vue Router
- Stripe (payments)
- Shadcn-vue

---

### 3. 📚 LearnHub - Learning Platform

**Udemy/Coursera kabi ta'lim platformasi**

Xususiyatlar:
- Course catalog
- Video player
- Progress tracking
- Quizzes
- Certificates
- Instructor dashboard
- Student dashboard

---

### 4. 💬 ChatVue - Real-time Chat

**Slack/Discord kabi chat ilovasi**

Xususiyatlar:
- Real-time messaging
- Channels/Rooms
- Direct messages
- File sharing
- Emoji reactions
- Online status
- Notifications

---

## 🏗️ TaskFlow Loyihasi (Batafsil)

Keling, TaskFlow loyihasini batafsil ko'rib chiqamiz:

### Project Structure

```
taskflow/
├── src/
│   ├── assets/
│   │   └── styles/
│   │       ├── main.css
│   │       └── variables.css
│   │
│   ├── components/
│   │   ├── common/
│   │   │   ├── BaseButton.vue
│   │   │   ├── BaseInput.vue
│   │   │   ├── BaseModal.vue
│   │   │   ├── BaseDropdown.vue
│   │   │   └── LoadingSpinner.vue
│   │   │
│   │   ├── layout/
│   │   │   ├── TheHeader.vue
│   │   │   ├── TheSidebar.vue
│   │   │   └── TheFooter.vue
│   │   │
│   │   ├── board/
│   │   │   ├── BoardCard.vue
│   │   │   ├── BoardList.vue
│   │   │   ├── BoardColumn.vue
│   │   │   └── BoardHeader.vue
│   │   │
│   │   ├── task/
│   │   │   ├── TaskCard.vue
│   │   │   ├── TaskModal.vue
│   │   │   ├── TaskForm.vue
│   │   │   ├── TaskComments.vue
│   │   │   └── TaskAttachments.vue
│   │   │
│   │   └── auth/
│   │       ├── LoginForm.vue
│   │       └── RegisterForm.vue
│   │
│   ├── composables/
│   │   ├── useAuth.ts
│   │   ├── useDragDrop.ts
│   │   ├── useSocket.ts
│   │   ├── useToast.ts
│   │   └── useLocalStorage.ts
│   │
│   ├── stores/
│   │   ├── index.ts
│   │   ├── auth.ts
│   │   ├── boards.ts
│   │   ├── tasks.ts
│   │   └── ui.ts
│   │
│   ├── services/
│   │   ├── api.ts
│   │   ├── authService.ts
│   │   ├── boardService.ts
│   │   └── taskService.ts
│   │
│   ├── types/
│   │   ├── index.ts
│   │   ├── auth.ts
│   │   ├── board.ts
│   │   └── task.ts
│   │
│   ├── utils/
│   │   ├── formatters.ts
│   │   ├── validators.ts
│   │   └── helpers.ts
│   │
│   ├── views/
│   │   ├── HomeView.vue
│   │   ├── auth/
│   │   │   ├── LoginView.vue
│   │   │   └── RegisterView.vue
│   │   ├── boards/
│   │   │   ├── BoardsView.vue
│   │   │   └── BoardDetailView.vue
│   │   └── settings/
│   │       └── SettingsView.vue
│   │
│   ├── router/
│   │   ├── index.ts
│   │   └── guards.ts
│   │
│   ├── App.vue
│   └── main.ts
│
├── e2e/
│   ├── auth.spec.ts
│   ├── boards.spec.ts
│   └── tasks.spec.ts
│
├── tests/
│   └── unit/
│
├── .env
├── .env.production
├── package.json
├── tsconfig.json
├── vite.config.ts
└── playwright.config.ts
```

---

## 📝 Types

```typescript
// src/types/auth.ts
export interface User {
  id: string
  email: string
  name: string
  avatar?: string
  createdAt: string
}

export interface LoginCredentials {
  email: string
  password: string
}

export interface RegisterData {
  name: string
  email: string
  password: string
}

// src/types/board.ts
export interface Board {
  id: string
  title: string
  description?: string
  color: string
  ownerId: string
  members: BoardMember[]
  columns: Column[]
  createdAt: string
  updatedAt: string
}

export interface BoardMember {
  userId: string
  user: User
  role: 'owner' | 'admin' | 'member'
}

export interface Column {
  id: string
  title: string
  boardId: string
  order: number
  tasks: Task[]
}

// src/types/task.ts
export interface Task {
  id: string
  title: string
  description?: string
  columnId: string
  boardId: string
  order: number
  priority: 'low' | 'medium' | 'high'
  dueDate?: string
  assignees: User[]
  labels: Label[]
  attachments: Attachment[]
  comments: Comment[]
  createdBy: User
  createdAt: string
  updatedAt: string
}

export interface Label {
  id: string
  name: string
  color: string
}

export interface Attachment {
  id: string
  name: string
  url: string
  type: string
  size: number
}

export interface Comment {
  id: string
  content: string
  author: User
  createdAt: string
}
```


---

## 🗃️ Stores

### Auth Store

```typescript
// src/stores/auth.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import type { User, LoginCredentials, RegisterData } from '@/types'
import { authService } from '@/services/authService'
import { useSocket } from '@/composables/useSocket'

export const useAuthStore = defineStore('auth', () => {
  const { connect, disconnect } = useSocket()
  
  // State
  const user = ref<User | null>(null)
  const token = ref<string | null>(null)
  const isLoading = ref(false)
  const error = ref<string | null>(null)
  
  // Getters
  const isAuthenticated = computed(() => !!token.value && !!user.value)
  
  // Actions
  async function login(credentials: LoginCredentials) {
    isLoading.value = true
    error.value = null
    
    try {
      const response = await authService.login(credentials)
      token.value = response.token
      user.value = response.user
      
      // Connect to WebSocket
      connect(response.token)
      
      return response
    } catch (e) {
      error.value = (e as Error).message
      throw e
    } finally {
      isLoading.value = false
    }
  }
  
  async function register(data: RegisterData) {
    isLoading.value = true
    error.value = null
    
    try {
      const response = await authService.register(data)
      token.value = response.token
      user.value = response.user
      connect(response.token)
      return response
    } catch (e) {
      error.value = (e as Error).message
      throw e
    } finally {
      isLoading.value = false
    }
  }
  
  function logout() {
    user.value = null
    token.value = null
    disconnect()
  }
  
  async function initAuth() {
    const savedToken = localStorage.getItem('token')
    if (savedToken) {
      try {
        token.value = savedToken
        user.value = await authService.getMe()
        connect(savedToken)
      } catch {
        logout()
      }
    }
  }
  
  return {
    user,
    token,
    isLoading,
    error,
    isAuthenticated,
    login,
    register,
    logout,
    initAuth
  }
}, {
  persist: {
    paths: ['token']
  }
})
```

### Boards Store

```typescript
// src/stores/boards.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import type { Board, Column, Task } from '@/types'
import { boardService } from '@/services/boardService'
import { useSocket } from '@/composables/useSocket'

export const useBoardsStore = defineStore('boards', () => {
  const { on, emit } = useSocket()
  
  // State
  const boards = ref<Board[]>([])
  const currentBoard = ref<Board | null>(null)
  const isLoading = ref(false)
  
  // Getters
  const boardById = computed(() => (id: string) => 
    boards.value.find(b => b.id === id)
  )
  
  // Actions
  async function fetchBoards() {
    isLoading.value = true
    try {
      boards.value = await boardService.getAll()
    } finally {
      isLoading.value = false
    }
  }
  
  async function fetchBoard(id: string) {
    isLoading.value = true
    try {
      currentBoard.value = await boardService.getById(id)
      
      // Join board room for real-time updates
      emit('board:join', { boardId: id })
    } finally {
      isLoading.value = false
    }
  }
  
  async function createBoard(data: Partial<Board>) {
    const newBoard = await boardService.create(data)
    boards.value.push(newBoard)
    return newBoard
  }
  
  async function updateBoard(id: string, data: Partial<Board>) {
    const updated = await boardService.update(id, data)
    const index = boards.value.findIndex(b => b.id === id)
    if (index > -1) {
      boards.value[index] = updated
    }
    if (currentBoard.value?.id === id) {
      currentBoard.value = updated
    }
    return updated
  }
  
  async function deleteBoard(id: string) {
    await boardService.delete(id)
    boards.value = boards.value.filter(b => b.id !== id)
    if (currentBoard.value?.id === id) {
      currentBoard.value = null
    }
  }
  
  // Column actions
  async function addColumn(boardId: string, title: string) {
    const column = await boardService.addColumn(boardId, { title })
    if (currentBoard.value?.id === boardId) {
      currentBoard.value.columns.push(column)
    }
    emit('column:created', { boardId, column })
  }
  
  async function moveTask(taskId: string, fromColumnId: string, toColumnId: string, newOrder: number) {
    // Optimistic update
    if (currentBoard.value) {
      const fromColumn = currentBoard.value.columns.find(c => c.id === fromColumnId)
      const toColumn = currentBoard.value.columns.find(c => c.id === toColumnId)
      
      if (fromColumn && toColumn) {
        const taskIndex = fromColumn.tasks.findIndex(t => t.id === taskId)
        if (taskIndex > -1) {
          const [task] = fromColumn.tasks.splice(taskIndex, 1)
          task.columnId = toColumnId
          task.order = newOrder
          toColumn.tasks.splice(newOrder, 0, task)
        }
      }
    }
    
    // API call
    await boardService.moveTask(taskId, { toColumnId, order: newOrder })
    
    // Emit for real-time sync
    emit('task:moved', { taskId, fromColumnId, toColumnId, newOrder })
  }
  
  // Real-time listeners
  function setupRealtimeListeners() {
    on('task:created', (task: Task) => {
      if (currentBoard.value) {
        const column = currentBoard.value.columns.find(c => c.id === task.columnId)
        if (column) {
          column.tasks.push(task)
        }
      }
    })
    
    on('task:updated', (task: Task) => {
      if (currentBoard.value) {
        const column = currentBoard.value.columns.find(c => c.id === task.columnId)
        if (column) {
          const index = column.tasks.findIndex(t => t.id === task.id)
          if (index > -1) {
            column.tasks[index] = task
          }
        }
      }
    })
    
    on('task:moved', ({ taskId, fromColumnId, toColumnId, newOrder }) => {
      // Handle remote task move
    })
  }
  
  return {
    boards,
    currentBoard,
    isLoading,
    boardById,
    fetchBoards,
    fetchBoard,
    createBoard,
    updateBoard,
    deleteBoard,
    addColumn,
    moveTask,
    setupRealtimeListeners
  }
})
```

---

## 🧩 Key Components

### BoardColumn with Drag & Drop

```vue
<!-- src/components/board/BoardColumn.vue -->
<script setup lang="ts">
import { ref, computed } from 'vue'
import { useDragDrop } from '@/composables/useDragDrop'
import { useBoardsStore } from '@/stores/boards'
import TaskCard from '@/components/task/TaskCard.vue'
import type { Column, Task } from '@/types'

const props = defineProps<{
  column: Column
}>()

const boardsStore = useBoardsStore()

const { 
  isDragging, 
  draggedItem,
  handleDragStart,
  handleDragOver,
  handleDrop
} = useDragDrop()

const isAddingTask = ref(false)
const newTaskTitle = ref('')

async function addTask() {
  if (!newTaskTitle.value.trim()) return
  
  await boardsStore.addTask(props.column.id, {
    title: newTaskTitle.value
  })
  
  newTaskTitle.value = ''
  isAddingTask.value = false
}

function onDrop(event: DragEvent) {
  const taskId = event.dataTransfer?.getData('taskId')
  const fromColumnId = event.dataTransfer?.getData('columnId')
  
  if (taskId && fromColumnId) {
    const dropIndex = getDropIndex(event)
    boardsStore.moveTask(taskId, fromColumnId, props.column.id, dropIndex)
  }
}

function getDropIndex(event: DragEvent): number {
  // Calculate drop position based on mouse position
  const cards = Array.from(event.currentTarget?.querySelectorAll('.task-card') || [])
  const mouseY = event.clientY
  
  for (let i = 0; i < cards.length; i++) {
    const rect = cards[i].getBoundingClientRect()
    if (mouseY < rect.top + rect.height / 2) {
      return i
    }
  }
  
  return cards.length
}
</script>

<template>
  <div 
    class="board-column"
    @dragover.prevent="handleDragOver"
    @drop="onDrop"
  >
    <div class="column-header">
      <h3>{{ column.title }}</h3>
      <span class="task-count">{{ column.tasks.length }}</span>
    </div>
    
    <div class="column-content">
      <TaskCard
        v-for="task in column.tasks"
        :key="task.id"
        :task="task"
        :column-id="column.id"
        draggable="true"
        @dragstart="handleDragStart($event, task)"
      />
      
      <!-- Add task form -->
      <div v-if="isAddingTask" class="add-task-form">
        <input
          v-model="newTaskTitle"
          placeholder="Task title..."
          @keyup.enter="addTask"
          @keyup.escape="isAddingTask = false"
          autofocus
        />
        <div class="form-actions">
          <button @click="addTask" class="btn-primary">Add</button>
          <button @click="isAddingTask = false" class="btn-secondary">Cancel</button>
        </div>
      </div>
      
      <button 
        v-else 
        @click="isAddingTask = true"
        class="add-task-btn"
      >
        + Add task
      </button>
    </div>
  </div>
</template>

<style scoped>
.board-column {
  width: 300px;
  min-width: 300px;
  background: #f4f5f7;
  border-radius: 8px;
  display: flex;
  flex-direction: column;
  max-height: calc(100vh - 200px);
}

.column-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  border-bottom: 1px solid #ddd;
}

.column-header h3 {
  margin: 0;
  font-size: 1rem;
}

.task-count {
  background: #ddd;
  padding: 0.25rem 0.5rem;
  border-radius: 12px;
  font-size: 0.8rem;
}

.column-content {
  flex: 1;
  overflow-y: auto;
  padding: 0.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.add-task-form {
  background: white;
  padding: 0.75rem;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.1);
}

.add-task-form input {
  width: 100%;
  padding: 0.5rem;
  border: 1px solid #ddd;
  border-radius: 4px;
  margin-bottom: 0.5rem;
}

.form-actions {
  display: flex;
  gap: 0.5rem;
}

.add-task-btn {
  width: 100%;
  padding: 0.75rem;
  background: transparent;
  border: none;
  color: #666;
  cursor: pointer;
  text-align: left;
  border-radius: 4px;
}

.add-task-btn:hover {
  background: #e0e0e0;
}
</style>
```


---

## 🔌 Composables

### useDragDrop

```typescript
// src/composables/useDragDrop.ts
import { ref } from 'vue'

export function useDragDrop<T>() {
  const isDragging = ref(false)
  const draggedItem = ref<T | null>(null)
  
  function handleDragStart(event: DragEvent, item: T, data: Record<string, string> = {}) {
    isDragging.value = true
    draggedItem.value = item
    
    // Set drag data
    Object.entries(data).forEach(([key, value]) => {
      event.dataTransfer?.setData(key, value)
    })
    
    // Set drag image
    if (event.target instanceof HTMLElement) {
      event.dataTransfer?.setDragImage(event.target, 0, 0)
    }
  }
  
  function handleDragEnd() {
    isDragging.value = false
    draggedItem.value = null
  }
  
  function handleDragOver(event: DragEvent) {
    event.preventDefault()
    event.dataTransfer!.dropEffect = 'move'
  }
  
  function handleDrop(event: DragEvent, callback: (data: Record<string, string>) => void) {
    event.preventDefault()
    
    const data: Record<string, string> = {}
    event.dataTransfer?.types.forEach(type => {
      data[type] = event.dataTransfer?.getData(type) || ''
    })
    
    callback(data)
    handleDragEnd()
  }
  
  return {
    isDragging,
    draggedItem,
    handleDragStart,
    handleDragEnd,
    handleDragOver,
    handleDrop
  }
}
```

### useSocket

```typescript
// src/composables/useSocket.ts
import { ref, onUnmounted } from 'vue'
import { io, Socket } from 'socket.io-client'

const socket = ref<Socket | null>(null)
const isConnected = ref(false)

export function useSocket() {
  function connect(token: string) {
    if (socket.value?.connected) return
    
    socket.value = io(import.meta.env.VITE_SOCKET_URL, {
      auth: { token }
    })
    
    socket.value.on('connect', () => {
      isConnected.value = true
      console.log('Socket connected')
    })
    
    socket.value.on('disconnect', () => {
      isConnected.value = false
      console.log('Socket disconnected')
    })
  }
  
  function disconnect() {
    socket.value?.disconnect()
    socket.value = null
    isConnected.value = false
  }
  
  function emit(event: string, data?: any) {
    socket.value?.emit(event, data)
  }
  
  function on(event: string, callback: (...args: any[]) => void) {
    socket.value?.on(event, callback)
  }
  
  function off(event: string, callback?: (...args: any[]) => void) {
    socket.value?.off(event, callback)
  }
  
  onUnmounted(() => {
    // Clean up listeners when component unmounts
  })
  
  return {
    socket,
    isConnected,
    connect,
    disconnect,
    emit,
    on,
    off
  }
}
```

---

## 🧪 Testing

### Unit Test Example

```typescript
// tests/unit/stores/boards.test.ts
import { describe, it, expect, beforeEach, vi } from 'vitest'
import { setActivePinia, createPinia } from 'pinia'
import { useBoardsStore } from '@/stores/boards'
import { boardService } from '@/services/boardService'

vi.mock('@/services/boardService')

describe('Boards Store', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
    vi.clearAllMocks()
  })
  
  it('fetches boards', async () => {
    const mockBoards = [
      { id: '1', title: 'Board 1' },
      { id: '2', title: 'Board 2' }
    ]
    
    vi.mocked(boardService.getAll).mockResolvedValue(mockBoards)
    
    const store = useBoardsStore()
    await store.fetchBoards()
    
    expect(store.boards).toEqual(mockBoards)
    expect(store.isLoading).toBe(false)
  })
  
  it('creates a board', async () => {
    const newBoard = { id: '3', title: 'New Board' }
    vi.mocked(boardService.create).mockResolvedValue(newBoard)
    
    const store = useBoardsStore()
    const result = await store.createBoard({ title: 'New Board' })
    
    expect(result).toEqual(newBoard)
    expect(store.boards).toContainEqual(newBoard)
  })
})
```

### E2E Test Example

```typescript
// e2e/boards.spec.ts
import { test, expect } from '@playwright/test'

test.describe('Board Management', () => {
  test.beforeEach(async ({ page }) => {
    // Login
    await page.goto('/login')
    await page.fill('[data-testid="email"]', 'test@example.com')
    await page.fill('[data-testid="password"]', 'password123')
    await page.click('[data-testid="login-btn"]')
    await page.waitForURL('/boards')
  })
  
  test('should create a new board', async ({ page }) => {
    await page.click('[data-testid="create-board-btn"]')
    await page.fill('[data-testid="board-title"]', 'My New Board')
    await page.click('[data-testid="save-board-btn"]')
    
    await expect(page.getByText('My New Board')).toBeVisible()
  })
  
  test('should add a task to column', async ({ page }) => {
    await page.click('[data-testid="board-card"]:first-child')
    await page.click('[data-testid="add-task-btn"]:first-child')
    await page.fill('[data-testid="task-title"]', 'New Task')
    await page.click('[data-testid="save-task-btn"]')
    
    await expect(page.getByText('New Task')).toBeVisible()
  })
  
  test('should drag and drop task between columns', async ({ page }) => {
    await page.click('[data-testid="board-card"]:first-child')
    
    const task = page.locator('[data-testid="task-card"]:first-child')
    const targetColumn = page.locator('[data-testid="column"]:nth-child(2)')
    
    await task.dragTo(targetColumn)
    
    // Verify task is in new column
    await expect(targetColumn.locator('[data-testid="task-card"]')).toContainText('Task')
  })
})
```

---

## 🚀 Deployment Checklist

```
✅ Pre-deployment
  □ All tests passing
  □ No TypeScript errors
  □ No ESLint warnings
  □ Environment variables set
  □ Build successful

✅ CI/CD
  □ GitHub Actions configured
  □ Automated tests running
  □ Automated deployment

✅ Production
  □ HTTPS enabled
  □ Error tracking (Sentry)
  □ Performance monitoring
  □ Logging configured

✅ Post-deployment
  □ Smoke tests passing
  □ Monitoring dashboards
  □ Alerts configured
```

---

## 🎉 Tabriklaymiz!

Agar shu nuqtaga yetib keldingiz, demak siz:

- ✅ Vue.js 3 Composition API ni o'rgandingiz
- ✅ TypeScript bilan ishlashni bilib oldingiz
- ✅ State management (Pinia) ni tushundingiz
- ✅ Routing (Vue Router) ni o'zlashtirdingiz
- ✅ API integration (Axios, TanStack Query)
- ✅ Real-time (WebSocket)
- ✅ Testing (Vitest, Playwright)
- ✅ CI/CD (GitHub Actions, Docker)
- ✅ Security best practices
- ✅ Performance optimization

**Siz endi Vue.js Professional dasturchi siz! 🏆**

---

## 📚 Keyingi Qadamlar

1. **Portfolio** - Loyihalaringizni GitHub ga joylashtiring
2. **Open Source** - Vue ecosystem ga hissa qo'shing
3. **Community** - Vue Discord, Reddit ga qo'shiling
4. **Advanced Topics**:
   - Nuxt.js (SSR/SSG)
   - Vue Native (Mobile)
   - Electron + Vue (Desktop)
   - PWA (Progressive Web Apps)

---

## 🔗 Foydali Resurslar

- [Vue.js Official Docs](https://vuejs.org)
- [Vue Router](https://router.vuejs.org)
- [Pinia](https://pinia.vuejs.org)
- [VueUse](https://vueuse.org)
- [Vitest](https://vitest.dev)
- [Playwright](https://playwright.dev)
- [Shadcn-vue](https://www.shadcn-vue.com)
- [Vue School](https://vueschool.io)
- [Vue Mastery](https://vuemastery.com)

---

**Omad tilaymiz! 🚀**
