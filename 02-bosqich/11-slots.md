# 📘 11-Kun: Slots - Default, Named, Scoped

> **Maqsad:** Vue.js Slots ni to'liq tushunish - content distribution
> **Vaqt:** 2-3 soat
> **Darajasi:** O'rta

---

## 📋 Mundarija

1. [Slots Nima?](#-1-slots-nima)
2. [Default Slot](#-2-default-slot)
3. [Named Slots](#-3-named-slots)
4. [Scoped Slots](#-4-scoped-slots)
5. [Amaliy Misollar](#-5-amaliy-misollar)

---

## 🎯 1. Slots Nima?

### Hayotiy Misol

Tasavvur qiling, siz **ramka** (frame) sotasiz:

```
┌─────────────────────────────────────┐
│  ┌─────────────────────────────┐    │
│  │                             │    │
│  │    [BU YERGA RASM QOYILADI] │    │  ← SLOT
│  │                             │    │
│  └─────────────────────────────┘    │
└─────────────────────────────────────┘
```

Ramka bir xil, lekin ichiga **har xil rasm** qo'yish mumkin. Slot - bu shu "bo'sh joy"!

### Vue da Slot

```vue
<!-- Card.vue (Component) -->
<template>
  <div class="card">
    <slot></slot>  <!-- Bu yerga content qo'yiladi -->
  </div>
</template>

<!-- Parent -->
<template>
  <Card>
    <h1>Salom!</h1>
    <p>Bu content slot ichiga tushadi</p>
  </Card>
</template>

<!-- Natija -->
<div class="card">
  <h1>Salom!</h1>
  <p>Bu content slot ichiga tushadi</p>
</div>
```

---

## 📦 2. Default Slot

### Asosiy Sintaksis

```vue
<!-- Button.vue -->
<template>
  <button class="btn">
    <slot>Default matn</slot>
  </button>
</template>

<!-- Ishlatish -->
<template>
  <!-- Content bilan -->
  <Button>Bosing</Button>
  <!-- Natija: <button class="btn">Bosing</button> -->
  
  <!-- Content siz (default ishlatiladi) -->
  <Button />
  <!-- Natija: <button class="btn">Default matn</button> -->
</template>
```

### Murakkab Default Slot

```vue
<!-- Alert.vue -->
<script setup>
defineProps({
  type: {
    type: String,
    default: 'info'
  }
})
</script>

<template>
  <div :class="['alert', `alert-${type}`]">
    <span class="icon">
      {{ type === 'success' ? '✅' : type === 'error' ? '❌' : 'ℹ️' }}
    </span>
    <div class="content">
      <slot>Default xabar</slot>
    </div>
  </div>
</template>

<!-- Ishlatish -->
<template>
  <Alert type="success">
    <strong>Muvaffaqiyat!</strong>
    <p>Ma'lumot saqlandi.</p>
  </Alert>
  
  <Alert type="error">
    Xatolik yuz berdi!
  </Alert>
</template>
```

---

## 🏷️ 3. Named Slots

Bir nechta slot kerak bo'lganda **named slots** ishlatiladi.

### Asosiy Sintaksis

```vue
<!-- Card.vue -->
<template>
  <div class="card">
    <header class="card-header">
      <slot name="header">Default header</slot>
    </header>
    
    <main class="card-body">
      <slot>Default content</slot>  <!-- default slot -->
    </main>
    
    <footer class="card-footer">
      <slot name="footer">Default footer</slot>
    </footer>
  </div>
</template>

<!-- Ishlatish -->
<template>
  <Card>
    <!-- Named slot: header -->
    <template #header>
      <h2>Card Title</h2>
    </template>
    
    <!-- Default slot -->
    <p>Bu card ning asosiy contenti.</p>
    <p>Ko'proq matn...</p>
    
    <!-- Named slot: footer -->
    <template #footer>
      <button>Saqlash</button>
      <button>Bekor qilish</button>
    </template>
  </Card>
</template>
```

### Slot Sintaksislari

```vue
<template>
  <!-- To'liq sintaksis -->
  <template v-slot:header>
    Content
  </template>
  
  <!-- Qisqa sintaksis (#) - TAVSIYA ETILADI -->
  <template #header>
    Content
  </template>
  
  <!-- Default slot -->
  <template #default>
    Content
  </template>
</template>
```

### Layout Component

```vue
<!-- PageLayout.vue -->
<template>
  <div class="page-layout">
    <header class="header">
      <slot name="header"></slot>
    </header>
    
    <div class="main-content">
      <aside class="sidebar">
        <slot name="sidebar"></slot>
      </aside>
      
      <main class="content">
        <slot></slot>
      </main>
    </div>
    
    <footer class="footer">
      <slot name="footer"></slot>
    </footer>
  </div>
</template>

<!-- Ishlatish -->
<template>
  <PageLayout>
    <template #header>
      <nav>Navigation</nav>
    </template>
    
    <template #sidebar>
      <ul>
        <li>Menu 1</li>
        <li>Menu 2</li>
      </ul>
    </template>
    
    <!-- Default slot - main content -->
    <h1>Sahifa sarlavhasi</h1>
    <p>Sahifa contenti...</p>
    
    <template #footer>
      <p>© 2025 Company</p>
    </template>
  </PageLayout>
</template>
```

---

## 🔄 4. Scoped Slots

Child component dan Parent ga ma'lumot uzatish uchun **scoped slots** ishlatiladi.

### Asosiy Sintaksis

```vue
<!-- List.vue -->
<script setup>
defineProps({
  items: Array
})
</script>

<template>
  <ul>
    <li v-for="item in items" :key="item.id">
      <!-- Slot ga ma'lumot uzatish -->
      <slot :item="item" :index="index">
        {{ item.name }}
      </slot>
    </li>
  </ul>
</template>

<!-- Ishlatish -->
<script setup>
const users = [
  { id: 1, name: 'Ali', role: 'Admin' },
  { id: 2, name: 'Vali', role: 'User' }
]
</script>

<template>
  <List :items="users">
    <!-- Scoped slot - item ni olish -->
    <template #default="{ item, index }">
      <span>{{ index + 1 }}. {{ item.name }} ({{ item.role }})</span>
    </template>
  </List>
</template>
```

### Murakkab Scoped Slot

```vue
<!-- DataTable.vue -->
<script setup>
import { ref, computed } from 'vue'

const props = defineProps({
  columns: Array,
  data: Array
})

const sortColumn = ref(null)
const sortOrder = ref('asc')

const sortedData = computed(() => {
  if (!sortColumn.value) return props.data
  
  return [...props.data].sort((a, b) => {
    const aVal = a[sortColumn.value]
    const bVal = b[sortColumn.value]
    const order = sortOrder.value === 'asc' ? 1 : -1
    return aVal > bVal ? order : -order
  })
})

function sort(column) {
  if (sortColumn.value === column) {
    sortOrder.value = sortOrder.value === 'asc' ? 'desc' : 'asc'
  } else {
    sortColumn.value = column
    sortOrder.value = 'asc'
  }
}
</script>

<template>
  <table class="data-table">
    <thead>
      <tr>
        <th 
          v-for="col in columns" 
          :key="col.key"
          @click="sort(col.key)"
        >
          {{ col.label }}
          <span v-if="sortColumn === col.key">
            {{ sortOrder === 'asc' ? '↑' : '↓' }}
          </span>
        </th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(row, index) in sortedData" :key="row.id || index">
        <td v-for="col in columns" :key="col.key">
          <!-- Scoped slot - custom cell rendering -->
          <slot 
            :name="col.key" 
            :value="row[col.key]" 
            :row="row"
            :index="index"
          >
            {{ row[col.key] }}
          </slot>
        </td>
      </tr>
    </tbody>
  </table>
</template>

<!-- Ishlatish -->
<script setup>
const columns = [
  { key: 'name', label: 'Ism' },
  { key: 'email', label: 'Email' },
  { key: 'status', label: 'Status' },
  { key: 'actions', label: 'Amallar' }
]

const users = [
  { id: 1, name: 'Ali', email: 'ali@test.com', status: 'active' },
  { id: 2, name: 'Vali', email: 'vali@test.com', status: 'inactive' }
]

function deleteUser(id) {
  console.log('Delete:', id)
}
</script>

<template>
  <DataTable :columns="columns" :data="users">
    <!-- Custom status cell -->
    <template #status="{ value }">
      <span :class="['badge', value]">
        {{ value === 'active' ? '✅ Faol' : '❌ Nofaol' }}
      </span>
    </template>
    
    <!-- Custom actions cell -->
    <template #actions="{ row }">
      <button @click="deleteUser(row.id)">🗑️ O'chirish</button>
    </template>
  </DataTable>
</template>
```

---

## 💡 5. Amaliy Misollar

### Modal Component

```vue
<!-- Modal.vue -->
<script setup>
defineProps({
  show: Boolean,
  title: String
})

const emit = defineEmits(['close'])
</script>

<template>
  <Teleport to="body">
    <div v-if="show" class="modal-overlay" @click.self="emit('close')">
      <div class="modal">
        <header class="modal-header">
          <slot name="header">
            <h2>{{ title }}</h2>
          </slot>
          <button @click="emit('close')" class="close-btn">✕</button>
        </header>
        
        <main class="modal-body">
          <slot></slot>
        </main>
        
        <footer class="modal-footer">
          <slot name="footer">
            <button @click="emit('close')">Yopish</button>
          </slot>
        </footer>
      </div>
    </div>
  </Teleport>
</template>

<!-- Ishlatish -->
<script setup>
import { ref } from 'vue'
import Modal from './Modal.vue'

const showModal = ref(false)
</script>

<template>
  <button @click="showModal = true">Modal ochish</button>
  
  <Modal :show="showModal" @close="showModal = false">
    <template #header>
      <h2>🎉 Custom Header</h2>
    </template>
    
    <p>Modal contenti...</p>
    
    <template #footer>
      <button @click="showModal = false">Bekor qilish</button>
      <button @click="save">Saqlash</button>
    </template>
  </Modal>
</template>
```

---

## 📝 Xulosa

| Slot Turi | Maqsad | Sintaksis |
|-----------|--------|-----------|
| Default | Asosiy content | `<slot>` |
| Named | Ko'p joyga content | `<slot name="x">` / `#x` |
| Scoped | Child dan data olish | `<slot :data="x">` / `#default="{ data }"` |

---

## 🔗 Keyingi Mavzu

[12-Kun: Provide/Inject va Lifecycle →](./12-provide-inject-lifecycle.md)
