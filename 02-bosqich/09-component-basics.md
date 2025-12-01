# 📘 9-Kun: Component Architecture - script setup

> **Maqsad:** Vue.js componentlarini noldan to'liq tushunish
> **Vaqt:** 2-3 soat
> **Darajasi:** O'rta

---

## 📋 Mundarija

1. [Component Nima?](#-1-component-nima)
2. [Component Yaratish](#-2-component-yaratish)
3. [script setup Sintaksisi](#-3-script-setup-sintaksisi)
4. [Component Import va Ishlatish](#-4-component-import-va-ishlatish)
5. [Component Tuzilishi](#-5-component-tuzilishi)
6. [Amaliy Misollar](#-6-amaliy-misollar)

---

## 🎯 1. Component Nima?

### Hayotiy Misol

Tasavvur qiling, siz **LEGO** bilan uy quryapsiz:

```
🏠 Uy = Butun ilova
├── 🚪 Eshik = Component
├── 🪟 Deraza = Component
├── 🧱 Devor = Component
└── 🏗️ Tom = Component
```

Har bir qism (eshik, deraza) - bu **qayta ishlatilishi mumkin bo'lgan** bo'lak. Bir xil eshikni ko'p joylarda ishlatishingiz mumkin!

### Vue Component

```
📱 Ilova
├── 🔝 Header Component
│   ├── Logo
│   ├── Navigation
│   └── User Menu
├── 📄 Main Content
│   ├── Sidebar Component
│   └── Product List Component
│       ├── Product Card Component
│       ├── Product Card Component
│       └── Product Card Component
└── 🔻 Footer Component
```

### Component Afzalliklari

1. **Qayta ishlatish** - Bir marta yozasiz, ko'p joyda ishlatasiz
2. **Tashkilotchilik** - Kod toza va tartibli
3. **Mustaqillik** - Har bir component o'z state va logikasiga ega
4. **Test qilish oson** - Kichik qismlarni test qilish oson
5. **Jamoa ishi** - Har kim o'z componentida ishlaydi

---

## 🔧 2. Component Yaratish

### Single File Component (SFC)

Vue da component `.vue` faylida yoziladi:

```vue
<!-- components/MyButton.vue -->
<script setup>
// JavaScript logikasi
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <!-- HTML template -->
  <button @click="count++">
    Bosildi: {{ count }} marta
  </button>
</template>

<style scoped>
/* CSS stillar */
button {
  padding: 10px 20px;
  background: #3498db;
  color: white;
  border: none;
  border-radius: 5px;
}
</style>
```

### Component Qismlari

```
┌─────────────────────────────────────────────────────────────┐
│                    VUE COMPONENT                            │
├─────────────────────────────────────────────────────────────┤
│  <script setup>                                             │
│    // 1. LOGIC - JavaScript/TypeScript                      │
│    // - Imports                                             │
│    // - Reactive state (ref, reactive)                      │
│    // - Computed properties                                 │
│    // - Methods/Functions                                   │
│    // - Lifecycle hooks                                     │
│  </script>                                                  │
├─────────────────────────────────────────────────────────────┤
│  <template>                                                 │
│    // 2. TEMPLATE - HTML                                    │
│    // - Component structure                                 │
│    // - Directives (v-if, v-for, v-bind, v-on)              │
│    // - Child components                                    │
│  </template>                                                │
├─────────────────────────────────────────────────────────────┤
│  <style scoped>                                             │
│    // 3. STYLES - CSS                                       │
│    // - Component-specific styles                           │
│    // - scoped = faqat shu componentga ta'sir qiladi        │
│  </style>                                                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 3. script setup Sintaksisi

### Eski usul vs script setup

```vue
<!-- ❌ Eski usul (Options API) -->
<script>
export default {
  data() {
    return {
      count: 0
    }
  },
  methods: {
    increment() {
      this.count++
    }
  },
  computed: {
    doubled() {
      return this.count * 2
    }
  }
}
</script>

<!-- ✅ Yangi usul (script setup) - TAVSIYA ETILADI -->
<script setup>
import { ref, computed } from 'vue'

const count = ref(0)

function increment() {
  count.value++
}

const doubled = computed(() => count.value * 2)
</script>
```

### script setup Afzalliklari

1. **Kamroq kod** - `export default`, `return` kerak emas
2. **Yaxshiroq TypeScript** - type inference yaxshiroq
3. **Yaxshiroq performance** - compile-time optimizatsiya
4. **Oddiyroq** - o'rganish oson

### script setup da Nima Bor?

```vue
<script setup>
// 1. IMPORTS
import { ref, computed, watch, onMounted } from 'vue'
import MyComponent from './MyComponent.vue'
import { useCounter } from './composables/useCounter'

// 2. PROPS (keyingi darsda)
const props = defineProps({
  title: String,
  count: Number
})

// 3. EMITS (keyingi darsda)
const emit = defineEmits(['update', 'delete'])

// 4. REACTIVE STATE
const count = ref(0)
const user = ref({ name: 'Ali' })

// 5. COMPUTED
const doubled = computed(() => count.value * 2)

// 6. METHODS
function increment() {
  count.value++
}

// 7. WATCHERS
watch(count, (newVal) => {
  console.log('Count changed:', newVal)
})

// 8. LIFECYCLE
onMounted(() => {
  console.log('Component mounted!')
})

// 9. COMPOSABLES
const { counter, increment: inc } = useCounter()

// Hammasi AVTOMATIK template da mavjud!
</script>

<template>
  <!-- Barcha o'zgaruvchilar va funksiyalar shu yerda ishlatiladi -->
  <div>
    <h1>{{ props.title }}</h1>
    <p>Count: {{ count }}</p>
    <p>Doubled: {{ doubled }}</p>
    <button @click="increment">+1</button>
    <MyComponent />
  </div>
</template>
```

---

## 📦 4. Component Import va Ishlatish

### Component Import

```vue
<!-- App.vue -->
<script setup>
// Component import - avtomatik ro'yxatdan o'tadi!
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'
import ProductCard from './components/ProductCard.vue'
</script>

<template>
  <div class="app">
    <!-- Component ishlatish -->
    <Header />
    
    <main>
      <ProductCard />
      <ProductCard />
      <ProductCard />
    </main>
    
    <Footer />
  </div>
</template>
```

### Component Nomlash

```vue
<script setup>
// PascalCase bilan import
import MyButton from './components/MyButton.vue'
import UserProfile from './components/UserProfile.vue'
</script>

<template>
  <!-- PascalCase (tavsiya etiladi) -->
  <MyButton />
  <UserProfile />
  
  <!-- yoki kebab-case -->
  <my-button />
  <user-profile />
</template>
```

---

## 🏗️ 5. Component Tuzilishi

### Loyiha Strukturasi

```
src/
├── components/
│   ├── common/           # Umumiy componentlar
│   │   ├── Button.vue
│   │   ├── Input.vue
│   │   ├── Modal.vue
│   │   └── Card.vue
│   ├── layout/           # Layout componentlar
│   │   ├── Header.vue
│   │   ├── Footer.vue
│   │   └── Sidebar.vue
│   └── features/         # Feature componentlar
│       ├── ProductCard.vue
│       ├── ProductList.vue
│       └── CartItem.vue
├── composables/          # Composable funksiyalar
│   ├── useCounter.js
│   └── useFetch.js
├── views/                # Sahifa componentlar
│   ├── Home.vue
│   ├── Products.vue
│   └── About.vue
├── App.vue
└── main.js
```

---

## 💡 6. Amaliy Misollar

### Misol 1: Button Component

```vue
<!-- components/common/Button.vue -->
<script setup>
import { computed } from 'vue'

const props = defineProps({
  variant: {
    type: String,
    default: 'primary',
    validator: (value) => ['primary', 'secondary', 'danger'].includes(value)
  },
  size: {
    type: String,
    default: 'medium'
  },
  disabled: {
    type: Boolean,
    default: false
  },
  loading: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['click'])

const classes = computed(() => [
  'btn',
  `btn-${props.variant}`,
  `btn-${props.size}`,
  {
    'btn-disabled': props.disabled,
    'btn-loading': props.loading
  }
])

function handleClick(event) {
  if (!props.disabled && !props.loading) {
    emit('click', event)
  }
}
</script>

<template>
  <button 
    :class="classes"
    :disabled="disabled || loading"
    @click="handleClick"
  >
    <span v-if="loading" class="spinner">⏳</span>
    <slot>Button</slot>
  </button>
</template>

<style scoped>
.btn {
  padding: 10px 20px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.2s;
}

.btn-primary {
  background: #3498db;
  color: white;
}

.btn-primary:hover {
  background: #2980b9;
}

.btn-secondary {
  background: #95a5a6;
  color: white;
}

.btn-danger {
  background: #e74c3c;
  color: white;
}

.btn-small { padding: 6px 12px; font-size: 12px; }
.btn-medium { padding: 10px 20px; font-size: 14px; }
.btn-large { padding: 14px 28px; font-size: 16px; }

.btn-disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-loading {
  position: relative;
}

.spinner {
  margin-right: 8px;
}
</style>
```

### Misol 2: Card Component

```vue
<!-- components/common/Card.vue -->
<script setup>
defineProps({
  title: String,
  subtitle: String,
  image: String,
  hoverable: {
    type: Boolean,
    default: false
  }
})
</script>

<template>
  <div :class="['card', { 'card-hoverable': hoverable }]">
    <div v-if="image" class="card-image">
      <img :src="image" :alt="title">
    </div>
    
    <div class="card-header" v-if="title || $slots.header">
      <slot name="header">
        <h3 class="card-title">{{ title }}</h3>
        <p v-if="subtitle" class="card-subtitle">{{ subtitle }}</p>
      </slot>
    </div>
    
    <div class="card-body">
      <slot></slot>
    </div>
    
    <div class="card-footer" v-if="$slots.footer">
      <slot name="footer"></slot>
    </div>
  </div>
</template>

<style scoped>
.card {
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  overflow: hidden;
}

.card-hoverable {
  transition: transform 0.2s, box-shadow 0.2s;
  cursor: pointer;
}

.card-hoverable:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0,0,0,0.15);
}

.card-image img {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.card-header {
  padding: 20px 20px 0;
}

.card-title {
  margin: 0;
  font-size: 18px;
}

.card-subtitle {
  margin: 5px 0 0;
  color: #666;
  font-size: 14px;
}

.card-body {
  padding: 20px;
}

.card-footer {
  padding: 15px 20px;
  border-top: 1px solid #eee;
  background: #f9f9f9;
}
</style>
```

### Misol 3: Componentlarni Birga Ishlatish

```vue
<!-- App.vue -->
<script setup>
import Button from './components/common/Button.vue'
import Card from './components/common/Card.vue'
import { ref } from 'vue'

const isLoading = ref(false)

async function handleClick() {
  isLoading.value = true
  await new Promise(r => setTimeout(r, 2000))
  isLoading.value = false
  alert('Muvaffaqiyatli!')
}
</script>

<template>
  <div class="app">
    <Card 
      title="Mahsulot nomi"
      subtitle="Kategoriya"
      image="https://picsum.photos/400/200"
      hoverable
    >
      <p>Bu mahsulot haqida ma'lumot.</p>
      <p>Narx: 100,000 so'm</p>
      
      <template #footer>
        <Button variant="primary" :loading="isLoading" @click="handleClick">
          Sotib olish
        </Button>
        <Button variant="secondary">
          Savatga qo'shish
        </Button>
      </template>
    </Card>
  </div>
</template>
```

---

## 📝 Xulosa

- **Component** - qayta ishlatilishi mumkin bo'lgan UI bo'lagi
- **script setup** - Vue 3 ning tavsiya etilgan sintaksisi
- **SFC** - Single File Component (.vue fayl)
- **Import** - componentlarni import qilish va ishlatish

---

## 🔗 Keyingi Mavzu

[10-Kun: Props va Events →](./10-props-events.md)
