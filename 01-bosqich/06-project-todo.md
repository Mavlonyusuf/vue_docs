# 📘 6-Kun: Loyiha - Todo List (Basic)

> **Maqsad:** To'liq funksional Todo List ilovasi yaratish
> **Vaqt:** 3-4 soat
> **Darajasi:** Boshlang'ich-O'rta

---

## 📋 Loyiha Haqida

Bu loyihada klassik **Todo List** ilovasi yaratamiz:

### Xususiyatlar:
- ✅ Todo qo'shish, o'chirish, tahrirlash
- ✅ Todo ni bajarilgan deb belgilash
- ✅ Filter (All/Active/Completed)
- ✅ Qidiruv
- ✅ Statistika (computed)
- ✅ LocalStorage ga saqlash (watch)
- ✅ Drag & Drop (bonus)

---

## 🚀 To'liq Kod

```vue
<!-- src/App.vue -->
<script setup>
import { ref, computed, watch, onMounted } from 'vue'

// ==================== STATE ====================
const todos = ref([])
const newTodoText = ref('')
const filter = ref('all') // 'all', 'active', 'completed'
const searchQuery = ref('')
const editingId = ref(null)
const editingText = ref('')

// ==================== LIFECYCLE ====================
onMounted(() => {
  // LocalStorage dan yuklash
  const saved = localStorage.getItem('vue-todos')
  if (saved) {
    try {
      todos.value = JSON.parse(saved)
    } catch (e) {
      console.error('LocalStorage parse error:', e)
    }
  }
})

// ==================== WATCHERS ====================
// LocalStorage ga saqlash
watch(
  todos,
  (newTodos) => {
    localStorage.setItem('vue-todos', JSON.stringify(newTodos))
  },
  { deep: true }
)

// ==================== COMPUTED ====================
// Statistika
const stats = computed(() => {
  const total = todos.value.length
  const completed = todos.value.filter(t => t.done).length
  const active = total - completed
  const percentage = total > 0 ? Math.round((completed / total) * 100) : 0
  
  return { total, completed, active, percentage }
})

// Filtrlangan va qidirilgan todolar
const filteredTodos = computed(() => {
  let result = [...todos.value]
  
  // Qidiruv
  if (searchQuery.value.trim()) {
    const query = searchQuery.value.toLowerCase()
    result = result.filter(todo => 
      todo.text.toLowerCase().includes(query)
    )
  }
  
  // Filter
  switch (filter.value) {
    case 'active':
      return result.filter(todo => !todo.done)
    case 'completed':
      return result.filter(todo => todo.done)
    default:
      return result
  }
})

// Hammasi bajarilganmi?
const allCompleted = computed(() => {
  return todos.value.length > 0 && todos.value.every(t => t.done)
})

// ==================== METHODS ====================
// Yangi todo qo'shish
function addTodo() {
  const text = newTodoText.value.trim()
  if (!text) return
  
  todos.value.push({
    id: Date.now(),
    text,
    done: false,
    createdAt: new Date().toISOString()
  })
  
  newTodoText.value = ''
}

// Todo o'chirish
function removeTodo(id) {
  todos.value = todos.value.filter(todo => todo.id !== id)
}

// Todo holatini o'zgartirish
function toggleTodo(id) {
  const todo = todos.value.find(t => t.id === id)
  if (todo) {
    todo.done = !todo.done
  }
}

// Hammasini toggle qilish
function toggleAll() {
  const newState = !allCompleted.value
  todos.value.forEach(todo => {
    todo.done = newState
  })
}

// Tahrirlashni boshlash
function startEdit(todo) {
  editingId.value = todo.id
  editingText.value = todo.text
}

// Tahrirlashni saqlash
function saveEdit(id) {
  const text = editingText.value.trim()
  if (!text) {
    removeTodo(id)
  } else {
    const todo = todos.value.find(t => t.id === id)
    if (todo) {
      todo.text = text
    }
  }
  cancelEdit()
}

// Tahrirlashni bekor qilish
function cancelEdit() {
  editingId.value = null
  editingText.value = ''
}

// Bajarilganlarni tozalash
function clearCompleted() {
  todos.value = todos.value.filter(todo => !todo.done)
}

// Hammasini tozalash
function clearAll() {
  if (confirm('Hamma todolarni o\'chirmoqchimisiz?')) {
    todos.value = []
  }
}

// Vaqtni formatlash
function formatDate(dateString) {
  const date = new Date(dateString)
  return date.toLocaleDateString('uz-UZ', {
    day: 'numeric',
    month: 'short',
    hour: '2-digit',
    minute: '2-digit'
  })
}
</script>

<template>
  <div class="todo-app">
    <header class="header">
      <h1>📝 Todo List</h1>
      
      <!-- Statistika -->
      <div class="stats">
        <div class="stat">
          <span class="stat-value">{{ stats.total }}</span>
          <span class="stat-label">Jami</span>
        </div>
        <div class="stat">
          <span class="stat-value">{{ stats.active }}</span>
          <span class="stat-label">Faol</span>
        </div>
        <div class="stat">
          <span class="stat-value">{{ stats.completed }}</span>
          <span class="stat-label">Bajarilgan</span>
        </div>
        <div class="stat">
          <span class="stat-value">{{ stats.percentage }}%</span>
          <span class="stat-label">Progress</span>
        </div>
      </div>
      
      <!-- Progress bar -->
      <div class="progress-bar">
        <div 
          class="progress" 
          :style="{ width: stats.percentage + '%' }"
        ></div>
      </div>
    </header>
    
    <!-- Qo'shish formasi -->
    <div class="add-form">
      <input
        v-model="newTodoText"
        @keyup.enter="addTodo"
        type="text"
        placeholder="Yangi todo qo'shish... (Enter)"
        class="add-input"
      >
      <button @click="addTodo" class="add-btn">
        ➕ Qo'shish
      </button>
    </div>
    
    <!-- Qidiruv va Filter -->
    <div class="toolbar">
      <input
        v-model="searchQuery"
        type="search"
        placeholder="🔍 Qidirish..."
        class="search-input"
      >
      
      <div class="filters">
        <button 
          @click="filter = 'all'"
          :class="['filter-btn', { active: filter === 'all' }]"
        >
          Hammasi
        </button>
        <button 
          @click="filter = 'active'"
          :class="['filter-btn', { active: filter === 'active' }]"
        >
          Faol
        </button>
        <button 
          @click="filter = 'completed'"
          :class="['filter-btn', { active: filter === 'completed' }]"
        >
          Bajarilgan
        </button>
      </div>
    </div>
    
    <!-- Toggle All -->
    <div v-if="todos.length > 0" class="toggle-all">
      <label>
        <input 
          type="checkbox" 
          :checked="allCompleted"
          @change="toggleAll"
        >
        Hammasini {{ allCompleted ? 'bekor qilish' : 'bajarish' }}
      </label>
    </div>
    
    <!-- Todo ro'yxati -->
    <ul class="todo-list">
      <li 
        v-for="todo in filteredTodos" 
        :key="todo.id"
        :class="['todo-item', { done: todo.done, editing: editingId === todo.id }]"
      >
        <!-- Ko'rish rejimi -->
        <template v-if="editingId !== todo.id">
          <input 
            type="checkbox" 
            :checked="todo.done"
            @change="toggleTodo(todo.id)"
            class="todo-checkbox"
          >
          
          <div class="todo-content" @dblclick="startEdit(todo)">
            <span class="todo-text">{{ todo.text }}</span>
            <span class="todo-date">{{ formatDate(todo.createdAt) }}</span>
          </div>
          
          <div class="todo-actions">
            <button @click="startEdit(todo)" class="btn-edit" title="Tahrirlash">
              ✏️
            </button>
            <button @click="removeTodo(todo.id)" class="btn-delete" title="O'chirish">
              🗑️
            </button>
          </div>
        </template>
        
        <!-- Tahrirlash rejimi -->
        <template v-else>
          <input
            v-model="editingText"
            @keyup.enter="saveEdit(todo.id)"
            @keyup.escape="cancelEdit"
            @blur="saveEdit(todo.id)"
            type="text"
            class="edit-input"
            ref="editInput"
            autofocus
          >
        </template>
      </li>
    </ul>
    
    <!-- Bo'sh holat -->
    <div v-if="filteredTodos.length === 0" class="empty-state">
      <template v-if="todos.length === 0">
        <p>📋 Hali todo yo'q</p>
        <p>Yuqoridagi formadan yangi todo qo'shing!</p>
      </template>
      <template v-else-if="searchQuery">
        <p>🔍 "{{ searchQuery }}" bo'yicha hech narsa topilmadi</p>
      </template>
      <template v-else>
        <p>📭 Bu kategoriyada todo yo'q</p>
      </template>
    </div>
    
    <!-- Footer -->
    <footer v-if="todos.length > 0" class="footer">
      <span class="todo-count">
        {{ stats.active }} ta todo qoldi
      </span>
      
      <div class="footer-actions">
        <button 
          v-if="stats.completed > 0"
          @click="clearCompleted"
          class="btn-clear"
        >
          Bajarilganlarni tozalash
        </button>
        <button @click="clearAll" class="btn-clear-all">
          Hammasini o'chirish
        </button>
      </div>
    </footer>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  padding: 20px;
}

.todo-app {
  max-width: 600px;
  margin: 0 auto;
  background: white;
  border-radius: 20px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  overflow: hidden;
}

/* Header */
.header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 30px;
  text-align: center;
}

.header h1 {
  margin-bottom: 20px;
}

.stats {
  display: flex;
  justify-content: space-around;
  margin-bottom: 15px;
}

.stat {
  text-align: center;
}

.stat-value {
  display: block;
  font-size: 24px;
  font-weight: bold;
}

.stat-label {
  font-size: 12px;
  opacity: 0.8;
}

.progress-bar {
  height: 6px;
  background: rgba(255, 255, 255, 0.3);
  border-radius: 3px;
  overflow: hidden;
}

.progress {
  height: 100%;
  background: white;
  transition: width 0.3s ease;
}

/* Add Form */
.add-form {
  display: flex;
  padding: 20px;
  gap: 10px;
  border-bottom: 1px solid #eee;
}

.add-input {
  flex: 1;
  padding: 15px;
  border: 2px solid #eee;
  border-radius: 10px;
  font-size: 16px;
  transition: border-color 0.2s;
}

.add-input:focus {
  border-color: #667eea;
  outline: none;
}

.add-btn {
  padding: 15px 25px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 16px;
  cursor: pointer;
  transition: background 0.2s;
}

.add-btn:hover {
  background: #5a6fd6;
}

/* Toolbar */
.toolbar {
  display: flex;
  padding: 15px 20px;
  gap: 15px;
  border-bottom: 1px solid #eee;
  flex-wrap: wrap;
}

.search-input {
  flex: 1;
  min-width: 200px;
  padding: 10px 15px;
  border: 2px solid #eee;
  border-radius: 8px;
  font-size: 14px;
}

.search-input:focus {
  border-color: #667eea;
  outline: none;
}

.filters {
  display: flex;
  gap: 5px;
}

.filter-btn {
  padding: 10px 15px;
  border: 2px solid #eee;
  background: white;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.2s;
}

.filter-btn:hover {
  border-color: #667eea;
}

.filter-btn.active {
  background: #667eea;
  border-color: #667eea;
  color: white;
}

/* Toggle All */
.toggle-all {
  padding: 10px 20px;
  border-bottom: 1px solid #eee;
}

.toggle-all label {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  color: #666;
}

/* Todo List */
.todo-list {
  list-style: none;
}

.todo-item {
  display: flex;
  align-items: center;
  padding: 15px 20px;
  border-bottom: 1px solid #eee;
  transition: background 0.2s;
}

.todo-item:hover {
  background: #f9f9f9;
}

.todo-item.done {
  background: #f5f5f5;
}

.todo-item.done .todo-text {
  text-decoration: line-through;
  color: #999;
}

.todo-checkbox {
  width: 22px;
  height: 22px;
  cursor: pointer;
}

.todo-content {
  flex: 1;
  margin-left: 15px;
  cursor: pointer;
}

.todo-text {
  display: block;
  font-size: 16px;
}

.todo-date {
  display: block;
  font-size: 12px;
  color: #999;
  margin-top: 3px;
}

.todo-actions {
  display: flex;
  gap: 5px;
  opacity: 0;
  transition: opacity 0.2s;
}

.todo-item:hover .todo-actions {
  opacity: 1;
}

.btn-edit,
.btn-delete {
  padding: 8px;
  border: none;
  background: none;
  cursor: pointer;
  font-size: 16px;
  border-radius: 5px;
  transition: background 0.2s;
}

.btn-edit:hover {
  background: #e8f4fd;
}

.btn-delete:hover {
  background: #fde8e8;
}

/* Edit Mode */
.todo-item.editing {
  padding: 10px 20px;
}

.edit-input {
  flex: 1;
  padding: 10px;
  border: 2px solid #667eea;
  border-radius: 5px;
  font-size: 16px;
  outline: none;
}

/* Empty State */
.empty-state {
  text-align: center;
  padding: 50px 20px;
  color: #999;
}

.empty-state p:first-child {
  font-size: 24px;
  margin-bottom: 10px;
}

/* Footer */
.footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 20px;
  background: #f9f9f9;
  flex-wrap: wrap;
  gap: 10px;
}

.todo-count {
  color: #666;
}

.footer-actions {
  display: flex;
  gap: 10px;
}

.btn-clear,
.btn-clear-all {
  padding: 8px 15px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 14px;
  transition: background 0.2s;
}

.btn-clear {
  background: #ffeaa7;
  color: #6c5ce7;
}

.btn-clear:hover {
  background: #fdcb6e;
}

.btn-clear-all {
  background: #fab1a0;
  color: #d63031;
}

.btn-clear-all:hover {
  background: #e17055;
  color: white;
}

/* Responsive */
@media (max-width: 500px) {
  .toolbar {
    flex-direction: column;
  }
  
  .filters {
    justify-content: center;
  }
  
  .footer {
    flex-direction: column;
    text-align: center;
  }
}
</style>
```

---

## 📝 O'rganilgan Tushunchalar

1. **ref()** - todos array, filter, searchQuery
2. **computed()** - stats, filteredTodos, allCompleted
3. **watch()** - LocalStorage ga saqlash
4. **v-model** - input binding
5. **v-for** - ro'yxatni render qilish
6. **v-if/v-else** - shartli rendering
7. **:class** - dynamic class binding
8. **@keyup.enter/escape** - keyboard events
9. **@dblclick** - double click event

---

## 🔗 Keyingi Loyiha

[07-Kun: Loyiha - Dynamic Form Builder →](./07-project-form-builder.md)
