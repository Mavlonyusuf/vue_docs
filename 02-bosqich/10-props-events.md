# 📘 10-Kun: Props va Events

> **Maqsad:** Componentlar orasida ma'lumot almashishni to'liq tushunish
> **Vaqt:** 2-3 soat
> **Darajasi:** O'rta

---

## 📋 Mundarija

1. [Props Nima?](#-1-props-nima)
2. [defineProps()](#-2-defineprops)
3. [Props Validation](#-3-props-validation)
4. [Events (Emits) Nima?](#-4-events-emits-nima)
5. [defineEmits()](#-5-defineemits)
6. [Props vs Events](#-6-props-vs-events)
7. [Amaliy Misollar](#-7-amaliy-misollar)

---

## 🎯 1. Props Nima?

### Hayotiy Misol

Tasavvur qiling, siz **vizitka** chop etasiz:

```
┌─────────────────────────────────────┐
│  👤 Ali Valiyev                     │  ← Ism (prop)
│  💼 Senior Developer                │  ← Lavozim (prop)
│  📧 ali@example.com                 │  ← Email (prop)
│  📱 +998 90 123 45 67               │  ← Telefon (prop)
└─────────────────────────────────────┘
```

Vizitka **shablon** bir xil, lekin **ma'lumotlar** har xil. Props - bu shu ma'lumotlar!

### Vue da Props

```vue
<!-- Parent component -->
<template>
  <UserCard 
    name="Ali Valiyev"
    role="Senior Developer"
    email="ali@example.com"
  />
</template>

<!-- UserCard.vue (Child component) -->
<script setup>
const props = defineProps({
  name: String,
  role: String,
  email: String
})
</script>

<template>
  <div class="card">
    <h2>{{ props.name }}</h2>
    <p>{{ props.role }}</p>
    <p>{{ props.email }}</p>
  </div>
</template>
```

### Props Oqimi

```
┌─────────────────────────────────────────────────────────────┐
│                    DATA FLOW (ONE-WAY)                      │
│                                                             │
│   PARENT                           CHILD                    │
│   ┌─────────┐                     ┌─────────┐               │
│   │  data   │ ───── props ─────▶  │  props  │               │
│   └─────────┘                     └─────────┘               │
│                                                             │
│   Parent o'zgartiradi → Child yangilanadi                   │
│   Child o'zgartira OLMAYDI! (read-only)                     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📦 2. defineProps()

### Asosiy Sintaksis

```vue
<script setup>
// 1. Oddiy array sintaksis
const props = defineProps(['title', 'count', 'isActive'])

// 2. Object sintaksis (type bilan)
const props = defineProps({
  title: String,
  count: Number,
  isActive: Boolean
})

// 3. To'liq sintaksis (validation bilan)
const props = defineProps({
  title: {
    type: String,
    required: true
  },
  count: {
    type: Number,
    default: 0
  },
  isActive: {
    type: Boolean,
    default: false
  }
})
</script>
```

### Props Turlari

```vue
<script setup>
const props = defineProps({
  // String
  title: String,
  
  // Number
  count: Number,
  
  // Boolean
  isActive: Boolean,
  
  // Array
  items: Array,
  
  // Object
  user: Object,
  
  // Function
  callback: Function,
  
  // Date
  createdAt: Date,
  
  // Symbol
  id: Symbol,
  
  // Bir nechta tur
  value: [String, Number],
  
  // Har qanday tur
  data: null  // yoki undefined
})
</script>
```

### Props Ishlatish

```vue
<script setup>
const props = defineProps({
  title: String,
  count: Number
})

// Template da
// {{ title }} yoki {{ props.title }}

// Script da
console.log(props.title)
console.log(props.count)

// Destructuring (reactivity yo'qoladi!)
// const { title } = props  // ❌ XATO

// toRefs bilan destructuring
import { toRefs } from 'vue'
const { title, count } = toRefs(props)  // ✅ TO'G'RI
</script>

<template>
  <div>
    <!-- Ikkalasi ham ishlaydi -->
    <h1>{{ title }}</h1>
    <h1>{{ props.title }}</h1>
    
    <p>Count: {{ count }}</p>
  </div>
</template>
```

---

## ✅ 3. Props Validation

### Required Props

```vue
<script setup>
const props = defineProps({
  // Majburiy prop
  id: {
    type: Number,
    required: true
  },
  
  // Ixtiyoriy prop (default bilan)
  title: {
    type: String,
    required: false,
    default: 'Untitled'
  }
})
</script>
```

### Default Values

```vue
<script setup>
const props = defineProps({
  // Primitive default
  count: {
    type: Number,
    default: 0
  },
  
  // Object default (factory function kerak!)
  user: {
    type: Object,
    default: () => ({
      name: 'Guest',
      role: 'user'
    })
  },
  
  // Array default (factory function kerak!)
  items: {
    type: Array,
    default: () => []
  }
})
</script>
```

### Custom Validator

```vue
<script setup>
const props = defineProps({
  // Validator funksiya
  status: {
    type: String,
    validator: (value) => {
      return ['pending', 'active', 'completed'].includes(value)
    }
  },
  
  // Murakkab validator
  age: {
    type: Number,
    validator: (value) => {
      return value >= 0 && value <= 150
    }
  },
  
  // Email validator
  email: {
    type: String,
    validator: (value) => {
      return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value)
    }
  }
})
</script>
```

### Boolean Props

```vue
<!-- Parent -->
<template>
  <!-- Boolean props -->
  <MyComponent disabled />           <!-- disabled = true -->
  <MyComponent :disabled="true" />   <!-- disabled = true -->
  <MyComponent :disabled="false" />  <!-- disabled = false -->
  <MyComponent />                    <!-- disabled = false (default) -->
</template>

<!-- Child -->
<script setup>
const props = defineProps({
  disabled: {
    type: Boolean,
    default: false
  }
})
</script>
```

---

## 📤 4. Events (Emits) Nima?

### Hayotiy Misol

Tasavvur qiling, siz **lift** ichidaiz:

```
┌─────────────────────────────────────┐
│  Siz (Child):                       │
│  "3-qavatga boramiz!" deb           │
│  tugmani bosdingiz                  │
│              ↓                      │
│  Lift tizimi (Parent):              │
│  "OK, 3-qavatga olib boraman"       │
└─────────────────────────────────────┘
```

Child → Parent ga **xabar yuborish** = **Event emit qilish**

### Vue da Events

```vue
<!-- Child component -->
<script setup>
const emit = defineEmits(['update', 'delete'])

function handleUpdate() {
  emit('update', { id: 1, name: 'Yangi nom' })
}

function handleDelete() {
  emit('delete', 1)
}
</script>

<template>
  <button @click="handleUpdate">Yangilash</button>
  <button @click="handleDelete">O'chirish</button>
</template>

<!-- Parent component -->
<template>
  <ChildComponent 
    @update="handleUpdate"
    @delete="handleDelete"
  />
</template>

<script setup>
function handleUpdate(data) {
  console.log('Update:', data)  // { id: 1, name: 'Yangi nom' }
}

function handleDelete(id) {
  console.log('Delete:', id)  // 1
}
</script>
```

### Events Oqimi

```
┌─────────────────────────────────────────────────────────────┐
│                    EVENT FLOW (CHILD → PARENT)              │
│                                                             │
│   CHILD                            PARENT                   │
│   ┌─────────┐                     ┌─────────┐               │
│   │  emit   │ ───── event ─────▶  │ handler │               │
│   └─────────┘                     └─────────┘               │
│                                                             │
│   Child event emit qiladi → Parent handler ishlaydi         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 5. defineEmits()

### Asosiy Sintaksis

```vue
<script setup>
// 1. Array sintaksis
const emit = defineEmits(['update', 'delete', 'submit'])

// 2. Object sintaksis (validation bilan)
const emit = defineEmits({
  update: (payload) => {
    // Validation
    if (payload && payload.id) {
      return true
    }
    console.warn('Invalid update payload!')
    return false
  },
  delete: (id) => {
    return typeof id === 'number'
  }
})

// Emit qilish
emit('update', { id: 1, name: 'Test' })
emit('delete', 1)
</script>
```

### Event bilan Ma'lumot Yuborish

```vue
<script setup>
const emit = defineEmits(['submit'])

function handleSubmit() {
  // Bitta argument
  emit('submit', 'data')
  
  // Object
  emit('submit', { name: 'Ali', age: 25 })
  
  // Ko'p argument
  emit('submit', 'arg1', 'arg2', 'arg3')
}
</script>
```

### v-model bilan Event

```vue
<!-- Child: CustomInput.vue -->
<script setup>
const props = defineProps({
  modelValue: String
})

const emit = defineEmits(['update:modelValue'])

function handleInput(event) {
  emit('update:modelValue', event.target.value)
}
</script>

<template>
  <input 
    :value="modelValue"
    @input="handleInput"
  >
</template>

<!-- Parent -->
<template>
  <!-- v-model ishlaydi! -->
  <CustomInput v-model="name" />
  
  <!-- Yuqoridagi quyidagiga teng: -->
  <CustomInput 
    :modelValue="name"
    @update:modelValue="name = $event"
  />
</template>
```

---

## ⚖️ 6. Props vs Events

```
┌─────────────────────────────────────────────────────────────┐
│                    PROPS vs EVENTS                          │
│                                                             │
│   PROPS (Parent → Child)                                    │
│   ┌─────────┐                     ┌─────────┐               │
│   │ Parent  │ ───── data ──────▶  │  Child  │               │
│   └─────────┘                     └─────────┘               │
│   - Ma'lumot uzatish                                        │
│   - Read-only                                               │
│   - Yuqoridan pastga                                        │
│                                                             │
│   EVENTS (Child → Parent)                                   │
│   ┌─────────┐                     ┌─────────┐               │
│   │  Child  │ ───── event ─────▶  │ Parent  │               │
│   └─────────┘                     └─────────┘               │
│   - Xabar yuborish                                          │
│   - Action trigger                                          │
│   - Pastdan yuqoriga                                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 💡 7. Amaliy Misollar

### Misol: Todo Item Component

```vue
<!-- TodoItem.vue -->
<script setup>
const props = defineProps({
  todo: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['toggle', 'delete', 'edit'])
</script>

<template>
  <div :class="['todo-item', { done: todo.done }]">
    <input 
      type="checkbox"
      :checked="todo.done"
      @change="emit('toggle', todo.id)"
    >
    <span>{{ todo.text }}</span>
    <button @click="emit('edit', todo)">✏️</button>
    <button @click="emit('delete', todo.id)">🗑️</button>
  </div>
</template>

<!-- Parent: TodoList.vue -->
<script setup>
import { ref } from 'vue'
import TodoItem from './TodoItem.vue'

const todos = ref([
  { id: 1, text: 'Vue o\'rganish', done: false },
  { id: 2, text: 'Loyiha qilish', done: true }
])

function toggleTodo(id) {
  const todo = todos.value.find(t => t.id === id)
  if (todo) todo.done = !todo.done
}

function deleteTodo(id) {
  todos.value = todos.value.filter(t => t.id !== id)
}

function editTodo(todo) {
  const newText = prompt('Yangi matn:', todo.text)
  if (newText) todo.text = newText
}
</script>

<template>
  <div class="todo-list">
    <TodoItem
      v-for="todo in todos"
      :key="todo.id"
      :todo="todo"
      @toggle="toggleTodo"
      @delete="deleteTodo"
      @edit="editTodo"
    />
  </div>
</template>
```

---

## 📝 Xulosa

| Xususiyat | Props | Events |
|-----------|-------|--------|
| Yo'nalish | Parent → Child | Child → Parent |
| Maqsad | Ma'lumot uzatish | Xabar yuborish |
| O'zgartirish | Read-only | - |
| Sintaksis | `:prop="value"` | `@event="handler"` |

---

## 🔗 Keyingi Mavzu

[11-Kun: Slots →](./11-slots.md)
