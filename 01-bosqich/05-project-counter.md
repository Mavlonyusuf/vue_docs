# 📘 5-Kun: Loyiha - Counter App with Multiple Features

> **Maqsad:** O'rgangan bilimlarni amalda qo'llash - to'liq funksional Counter ilovasi yaratish
> **Vaqt:** 2-3 soat
> **Darajasi:** Boshlang'ich

---

## 📋 Loyiha Haqida

Bu loyihada biz **Counter App** yaratamiz. Oddiy counter emas, balki ko'p funksiyali ilova:

### Xususiyatlar:
- ✅ Asosiy counter (increment, decrement, reset)
- ✅ Step (qadam) o'zgartirish
- ✅ Min/Max chegaralar
- ✅ Tarix (history) tracking
- ✅ Undo/Redo funksiyasi
- ✅ LocalStorage ga saqlash
- ✅ Klaviatura shortcut lar
- ✅ Animatsiyalar

---

## 🚀 Loyihani Boshlash

### 1. Yangi Vue Loyiha Yaratish

```bash
# Vite bilan yangi loyiha
npm create vue@latest counter-app

# Sozlamalar:
# ✔ Add TypeScript? No
# ✔ Add JSX Support? No
# ✔ Add Vue Router? No
# ✔ Add Pinia? No
# ✔ Add Vitest? No
# ✔ Add ESLint? Yes
# ✔ Add Prettier? Yes

# Loyihaga kirish
cd counter-app

# Dependencies o'rnatish
npm install

# Development server
npm run dev
```

### 2. Loyiha Strukturasi

```
counter-app/
├── src/
│   ├── App.vue           # Asosiy component
│   ├── main.js           # Entry point
│   └── style.css         # Global styles
├── index.html
├── package.json
└── vite.config.js
```

---

## 📝 Bosqichma-Bosqich Yaratish

### Bosqich 1: Asosiy Counter

Avval eng oddiy counter yaratamiz:

```vue
<!-- src/App.vue -->
<script setup>
import { ref } from 'vue'

// State
const count = ref(0)

// Methods
function increment() {
  count.value++
}

function decrement() {
  count.value--
}

function reset() {
  count.value = 0
}
</script>

<template>
  <div class="counter-app">
    <h1>🔢 Counter App</h1>
    
    <div class="counter-display">
      <span class="count">{{ count }}</span>
    </div>
    
    <div class="controls">
      <button @click="decrement" class="btn btn-minus">−</button>
      <button @click="reset" class="btn btn-reset">Reset</button>
      <button @click="increment" class="btn btn-plus">+</button>
    </div>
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
  display: flex;
  justify-content: center;
  align-items: center;
}

.counter-app {
  background: white;
  padding: 40px;
  border-radius: 20px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  text-align: center;
  min-width: 350px;
}

h1 {
  color: #333;
  margin-bottom: 30px;
}

.counter-display {
  margin: 30px 0;
}

.count {
  font-size: 80px;
  font-weight: bold;
  color: #667eea;
}

.controls {
  display: flex;
  gap: 15px;
  justify-content: center;
}

.btn {
  padding: 15px 30px;
  font-size: 24px;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.2s;
}

.btn:hover {
  transform: scale(1.05);
}

.btn:active {
  transform: scale(0.95);
}

.btn-plus {
  background: #27ae60;
  color: white;
}

.btn-minus {
  background: #e74c3c;
  color: white;
}

.btn-reset {
  background: #95a5a6;
  color: white;
}
</style>
```

### Bosqich 2: Step (Qadam) Qo'shish

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
const step = ref(1)  // Qadam

function increment() {
  count.value += step.value
}

function decrement() {
  count.value -= step.value
}

function reset() {
  count.value = 0
}
</script>

<template>
  <div class="counter-app">
    <h1>🔢 Counter App</h1>
    
    <!-- Step sozlash -->
    <div class="step-control">
      <label>Qadam:</label>
      <input 
        v-model.number="step" 
        type="number" 
        min="1" 
        max="100"
        class="step-input"
      >
    </div>
    
    <div class="counter-display">
      <span class="count">{{ count }}</span>
    </div>
    
    <div class="controls">
      <button @click="decrement" class="btn btn-minus">−{{ step }}</button>
      <button @click="reset" class="btn btn-reset">Reset</button>
      <button @click="increment" class="btn btn-plus">+{{ step }}</button>
    </div>
  </div>
</template>

<style>
/* Oldingi stillar + */
.step-control {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  margin-bottom: 20px;
}

.step-input {
  width: 80px;
  padding: 10px;
  font-size: 18px;
  border: 2px solid #ddd;
  border-radius: 8px;
  text-align: center;
}

.step-input:focus {
  border-color: #667eea;
  outline: none;
}
</style>
```

### Bosqich 3: Min/Max Chegaralar

```vue
<script setup>
import { ref, computed } from 'vue'

const count = ref(0)
const step = ref(1)
const min = ref(-100)
const max = ref(100)

// Computed - chegaralarni tekshirish
const canIncrement = computed(() => count.value + step.value <= max.value)
const canDecrement = computed(() => count.value - step.value >= min.value)

// Progress foizi
const progress = computed(() => {
  const range = max.value - min.value
  const current = count.value - min.value
  return Math.round((current / range) * 100)
})

function increment() {
  if (canIncrement.value) {
    count.value += step.value
  }
}

function decrement() {
  if (canDecrement.value) {
    count.value -= step.value
  }
}

function reset() {
  count.value = 0
}

// Chegaraga yetganda rang
const countColor = computed(() => {
  if (count.value >= max.value) return '#e74c3c'
  if (count.value <= min.value) return '#e74c3c'
  if (count.value > 0) return '#27ae60'
  if (count.value < 0) return '#e67e22'
  return '#667eea'
})
</script>

<template>
  <div class="counter-app">
    <h1>🔢 Counter App</h1>
    
    <!-- Chegaralar -->
    <div class="limits">
      <div class="limit-control">
        <label>Min:</label>
        <input v-model.number="min" type="number" class="limit-input">
      </div>
      <div class="limit-control">
        <label>Max:</label>
        <input v-model.number="max" type="number" class="limit-input">
      </div>
    </div>
    
    <!-- Step -->
    <div class="step-control">
      <label>Qadam:</label>
      <input v-model.number="step" type="number" min="1" class="step-input">
    </div>
    
    <!-- Counter -->
    <div class="counter-display">
      <span class="count" :style="{ color: countColor }">{{ count }}</span>
    </div>
    
    <!-- Progress bar -->
    <div class="progress-container">
      <div class="progress-bar" :style="{ width: progress + '%' }"></div>
      <span class="progress-text">{{ progress }}%</span>
    </div>
    
    <!-- Controls -->
    <div class="controls">
      <button 
        @click="decrement" 
        :disabled="!canDecrement"
        class="btn btn-minus"
      >
        −{{ step }}
      </button>
      <button @click="reset" class="btn btn-reset">Reset</button>
      <button 
        @click="increment" 
        :disabled="!canIncrement"
        class="btn btn-plus"
      >
        +{{ step }}
      </button>
    </div>
    
    <!-- Info -->
    <div class="info">
      <span>Min: {{ min }}</span>
      <span>Max: {{ max }}</span>
    </div>
  </div>
</template>

<style>
/* Oldingi stillar + */
.limits {
  display: flex;
  gap: 20px;
  justify-content: center;
  margin-bottom: 15px;
}

.limit-control {
  display: flex;
  align-items: center;
  gap: 5px;
}

.limit-input {
  width: 70px;
  padding: 8px;
  border: 2px solid #ddd;
  border-radius: 5px;
  text-align: center;
}

.progress-container {
  position: relative;
  height: 20px;
  background: #ecf0f1;
  border-radius: 10px;
  margin: 20px 0;
  overflow: hidden;
}

.progress-bar {
  height: 100%;
  background: linear-gradient(90deg, #667eea, #764ba2);
  transition: width 0.3s ease;
}

.progress-text {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 12px;
  font-weight: bold;
  color: #333;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  transform: none !important;
}

.info {
  display: flex;
  justify-content: space-between;
  margin-top: 20px;
  color: #666;
  font-size: 14px;
}
</style>
```


### Bosqich 4: History va Undo/Redo

```vue
<script setup>
import { ref, computed, watch } from 'vue'

const count = ref(0)
const step = ref(1)
const min = ref(-100)
const max = ref(100)

// History
const history = ref([0])  // Boshlang'ich qiymat
const historyIndex = ref(0)

// Computed
const canIncrement = computed(() => count.value + step.value <= max.value)
const canDecrement = computed(() => count.value - step.value >= min.value)
const canUndo = computed(() => historyIndex.value > 0)
const canRedo = computed(() => historyIndex.value < history.value.length - 1)

const progress = computed(() => {
  const range = max.value - min.value
  const current = count.value - min.value
  return Math.round((current / range) * 100)
})

const countColor = computed(() => {
  if (count.value >= max.value || count.value <= min.value) return '#e74c3c'
  if (count.value > 0) return '#27ae60'
  if (count.value < 0) return '#e67e22'
  return '#667eea'
})

// History ga qo'shish
function addToHistory(value) {
  // Agar undo qilingan bo'lsa, keyingi history ni o'chirish
  if (historyIndex.value < history.value.length - 1) {
    history.value = history.value.slice(0, historyIndex.value + 1)
  }
  
  history.value.push(value)
  historyIndex.value = history.value.length - 1
  
  // Faqat oxirgi 50 ta saqlash
  if (history.value.length > 50) {
    history.value.shift()
    historyIndex.value--
  }
}

function increment() {
  if (canIncrement.value) {
    count.value += step.value
    addToHistory(count.value)
  }
}

function decrement() {
  if (canDecrement.value) {
    count.value -= step.value
    addToHistory(count.value)
  }
}

function reset() {
  count.value = 0
  addToHistory(0)
}

function undo() {
  if (canUndo.value) {
    historyIndex.value--
    count.value = history.value[historyIndex.value]
  }
}

function redo() {
  if (canRedo.value) {
    historyIndex.value++
    count.value = history.value[historyIndex.value]
  }
}

// Oxirgi 5 ta history
const recentHistory = computed(() => {
  return history.value.slice(-5).reverse()
})
</script>

<template>
  <div class="counter-app">
    <h1>🔢 Counter App</h1>
    
    <!-- Undo/Redo -->
    <div class="undo-redo">
      <button @click="undo" :disabled="!canUndo" class="btn-small">
        ↩️ Undo
      </button>
      <button @click="redo" :disabled="!canRedo" class="btn-small">
        Redo ↪️
      </button>
    </div>
    
    <!-- Limits -->
    <div class="limits">
      <div class="limit-control">
        <label>Min:</label>
        <input v-model.number="min" type="number" class="limit-input">
      </div>
      <div class="limit-control">
        <label>Max:</label>
        <input v-model.number="max" type="number" class="limit-input">
      </div>
    </div>
    
    <!-- Step -->
    <div class="step-control">
      <label>Qadam:</label>
      <input v-model.number="step" type="number" min="1" class="step-input">
    </div>
    
    <!-- Counter -->
    <div class="counter-display">
      <span class="count" :style="{ color: countColor }">{{ count }}</span>
    </div>
    
    <!-- Progress -->
    <div class="progress-container">
      <div class="progress-bar" :style="{ width: progress + '%' }"></div>
      <span class="progress-text">{{ progress }}%</span>
    </div>
    
    <!-- Controls -->
    <div class="controls">
      <button @click="decrement" :disabled="!canDecrement" class="btn btn-minus">
        −{{ step }}
      </button>
      <button @click="reset" class="btn btn-reset">Reset</button>
      <button @click="increment" :disabled="!canIncrement" class="btn btn-plus">
        +{{ step }}
      </button>
    </div>
    
    <!-- History -->
    <div class="history">
      <h3>📜 Tarix (oxirgi 5 ta)</h3>
      <div class="history-items">
        <span 
          v-for="(value, index) in recentHistory" 
          :key="index"
          class="history-item"
        >
          {{ value }}
        </span>
      </div>
    </div>
  </div>
</template>

<style>
/* Oldingi stillar + */
.undo-redo {
  display: flex;
  gap: 10px;
  justify-content: center;
  margin-bottom: 20px;
}

.btn-small {
  padding: 8px 15px;
  font-size: 14px;
  border: none;
  border-radius: 5px;
  background: #ecf0f1;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-small:hover:not(:disabled) {
  background: #bdc3c7;
}

.btn-small:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.history {
  margin-top: 30px;
  padding-top: 20px;
  border-top: 1px solid #eee;
}

.history h3 {
  font-size: 14px;
  color: #666;
  margin-bottom: 10px;
}

.history-items {
  display: flex;
  gap: 10px;
  justify-content: center;
  flex-wrap: wrap;
}

.history-item {
  padding: 5px 12px;
  background: #f0f0f0;
  border-radius: 15px;
  font-size: 14px;
  color: #666;
}
</style>
```

### Bosqich 5: LocalStorage va Keyboard Shortcuts

```vue
<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'

const count = ref(0)
const step = ref(1)
const min = ref(-100)
const max = ref(100)
const history = ref([0])
const historyIndex = ref(0)

// LocalStorage dan yuklash
onMounted(() => {
  const saved = localStorage.getItem('counter-app')
  if (saved) {
    const data = JSON.parse(saved)
    count.value = data.count ?? 0
    step.value = data.step ?? 1
    min.value = data.min ?? -100
    max.value = data.max ?? 100
    history.value = data.history ?? [0]
    historyIndex.value = data.historyIndex ?? 0
  }
  
  // Keyboard listener
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// LocalStorage ga saqlash
watch(
  [count, step, min, max, history, historyIndex],
  () => {
    localStorage.setItem('counter-app', JSON.stringify({
      count: count.value,
      step: step.value,
      min: min.value,
      max: max.value,
      history: history.value,
      historyIndex: historyIndex.value
    }))
  },
  { deep: true }
)

// Keyboard shortcuts
function handleKeydown(event) {
  // Agar input da bo'lsa, ishlamasin
  if (event.target.tagName === 'INPUT') return
  
  switch (event.key) {
    case 'ArrowUp':
    case '+':
    case '=':
      event.preventDefault()
      increment()
      break
    case 'ArrowDown':
    case '-':
      event.preventDefault()
      decrement()
      break
    case 'r':
    case 'R':
      event.preventDefault()
      reset()
      break
    case 'z':
      if (event.ctrlKey || event.metaKey) {
        event.preventDefault()
        if (event.shiftKey) {
          redo()
        } else {
          undo()
        }
      }
      break
    case 'y':
      if (event.ctrlKey || event.metaKey) {
        event.preventDefault()
        redo()
      }
      break
  }
}

// Computed
const canIncrement = computed(() => count.value + step.value <= max.value)
const canDecrement = computed(() => count.value - step.value >= min.value)
const canUndo = computed(() => historyIndex.value > 0)
const canRedo = computed(() => historyIndex.value < history.value.length - 1)

const progress = computed(() => {
  const range = max.value - min.value
  const current = count.value - min.value
  return Math.round((current / range) * 100)
})

const countColor = computed(() => {
  if (count.value >= max.value || count.value <= min.value) return '#e74c3c'
  if (count.value > 0) return '#27ae60'
  if (count.value < 0) return '#e67e22'
  return '#667eea'
})

const recentHistory = computed(() => history.value.slice(-5).reverse())

// Methods
function addToHistory(value) {
  if (historyIndex.value < history.value.length - 1) {
    history.value = history.value.slice(0, historyIndex.value + 1)
  }
  history.value.push(value)
  historyIndex.value = history.value.length - 1
  if (history.value.length > 50) {
    history.value.shift()
    historyIndex.value--
  }
}

function increment() {
  if (canIncrement.value) {
    count.value += step.value
    addToHistory(count.value)
  }
}

function decrement() {
  if (canDecrement.value) {
    count.value -= step.value
    addToHistory(count.value)
  }
}

function reset() {
  count.value = 0
  addToHistory(0)
}

function undo() {
  if (canUndo.value) {
    historyIndex.value--
    count.value = history.value[historyIndex.value]
  }
}

function redo() {
  if (canRedo.value) {
    historyIndex.value++
    count.value = history.value[historyIndex.value]
  }
}

function clearAll() {
  count.value = 0
  step.value = 1
  min.value = -100
  max.value = 100
  history.value = [0]
  historyIndex.value = 0
  localStorage.removeItem('counter-app')
}
</script>

<template>
  <div class="counter-app">
    <h1>🔢 Counter App</h1>
    
    <!-- Undo/Redo -->
    <div class="undo-redo">
      <button @click="undo" :disabled="!canUndo" class="btn-small" title="Ctrl+Z">
        ↩️ Undo
      </button>
      <button @click="redo" :disabled="!canRedo" class="btn-small" title="Ctrl+Y">
        Redo ↪️
      </button>
    </div>
    
    <!-- Limits -->
    <div class="limits">
      <div class="limit-control">
        <label>Min:</label>
        <input v-model.number="min" type="number" class="limit-input">
      </div>
      <div class="limit-control">
        <label>Max:</label>
        <input v-model.number="max" type="number" class="limit-input">
      </div>
    </div>
    
    <!-- Step -->
    <div class="step-control">
      <label>Qadam:</label>
      <input v-model.number="step" type="number" min="1" class="step-input">
    </div>
    
    <!-- Counter -->
    <div class="counter-display">
      <span class="count" :style="{ color: countColor }">{{ count }}</span>
    </div>
    
    <!-- Progress -->
    <div class="progress-container">
      <div class="progress-bar" :style="{ width: progress + '%' }"></div>
      <span class="progress-text">{{ progress }}%</span>
    </div>
    
    <!-- Controls -->
    <div class="controls">
      <button @click="decrement" :disabled="!canDecrement" class="btn btn-minus" title="↓ yoki -">
        −{{ step }}
      </button>
      <button @click="reset" class="btn btn-reset" title="R">Reset</button>
      <button @click="increment" :disabled="!canIncrement" class="btn btn-plus" title="↑ yoki +">
        +{{ step }}
      </button>
    </div>
    
    <!-- History -->
    <div class="history">
      <h3>📜 Tarix (oxirgi 5 ta)</h3>
      <div class="history-items">
        <span v-for="(value, index) in recentHistory" :key="index" class="history-item">
          {{ value }}
        </span>
      </div>
    </div>
    
    <!-- Keyboard shortcuts info -->
    <div class="shortcuts">
      <h4>⌨️ Klaviatura:</h4>
      <p>↑/+ Oshirish | ↓/- Kamaytirish | R Reset | Ctrl+Z Undo | Ctrl+Y Redo</p>
    </div>
    
    <!-- Clear all -->
    <button @click="clearAll" class="btn-clear">
      🗑️ Hammasini tozalash
    </button>
  </div>
</template>

<style>
/* Barcha oldingi stillar + */
.shortcuts {
  margin-top: 20px;
  padding: 15px;
  background: #f9f9f9;
  border-radius: 10px;
  font-size: 12px;
  color: #666;
}

.shortcuts h4 {
  margin-bottom: 5px;
}

.btn-clear {
  margin-top: 15px;
  padding: 10px 20px;
  background: #e74c3c;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 14px;
}

.btn-clear:hover {
  background: #c0392b;
}
</style>
```

---

## 🎯 To'liq Kod

Quyida loyihaning to'liq kodi berilgan:

```vue
<!-- src/App.vue - FINAL VERSION -->
<script setup>
import { ref, computed, watch, onMounted, onUnmounted } from 'vue'

// ==================== STATE ====================
const count = ref(0)
const step = ref(1)
const min = ref(-100)
const max = ref(100)
const history = ref([0])
const historyIndex = ref(0)

// ==================== LIFECYCLE ====================
onMounted(() => {
  // LocalStorage dan yuklash
  loadFromStorage()
  
  // Keyboard listener
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// ==================== WATCHERS ====================
// LocalStorage ga saqlash
watch(
  [count, step, min, max, history, historyIndex],
  () => saveToStorage(),
  { deep: true }
)

// ==================== COMPUTED ====================
const canIncrement = computed(() => count.value + step.value <= max.value)
const canDecrement = computed(() => count.value - step.value >= min.value)
const canUndo = computed(() => historyIndex.value > 0)
const canRedo = computed(() => historyIndex.value < history.value.length - 1)

const progress = computed(() => {
  const range = max.value - min.value
  if (range === 0) return 50
  const current = count.value - min.value
  return Math.max(0, Math.min(100, Math.round((current / range) * 100)))
})

const countColor = computed(() => {
  if (count.value >= max.value || count.value <= min.value) return '#e74c3c'
  if (count.value > 0) return '#27ae60'
  if (count.value < 0) return '#e67e22'
  return '#667eea'
})

const recentHistory = computed(() => history.value.slice(-5).reverse())

// ==================== METHODS ====================
function loadFromStorage() {
  try {
    const saved = localStorage.getItem('counter-app')
    if (saved) {
      const data = JSON.parse(saved)
      count.value = data.count ?? 0
      step.value = data.step ?? 1
      min.value = data.min ?? -100
      max.value = data.max ?? 100
      history.value = data.history ?? [0]
      historyIndex.value = data.historyIndex ?? 0
    }
  } catch (e) {
    console.error('LocalStorage error:', e)
  }
}

function saveToStorage() {
  try {
    localStorage.setItem('counter-app', JSON.stringify({
      count: count.value,
      step: step.value,
      min: min.value,
      max: max.value,
      history: history.value,
      historyIndex: historyIndex.value
    }))
  } catch (e) {
    console.error('LocalStorage error:', e)
  }
}

function addToHistory(value) {
  if (historyIndex.value < history.value.length - 1) {
    history.value = history.value.slice(0, historyIndex.value + 1)
  }
  history.value.push(value)
  historyIndex.value = history.value.length - 1
  if (history.value.length > 50) {
    history.value.shift()
    historyIndex.value--
  }
}

function increment() {
  if (canIncrement.value) {
    count.value += step.value
    addToHistory(count.value)
  }
}

function decrement() {
  if (canDecrement.value) {
    count.value -= step.value
    addToHistory(count.value)
  }
}

function reset() {
  count.value = 0
  addToHistory(0)
}

function undo() {
  if (canUndo.value) {
    historyIndex.value--
    count.value = history.value[historyIndex.value]
  }
}

function redo() {
  if (canRedo.value) {
    historyIndex.value++
    count.value = history.value[historyIndex.value]
  }
}

function clearAll() {
  count.value = 0
  step.value = 1
  min.value = -100
  max.value = 100
  history.value = [0]
  historyIndex.value = 0
  localStorage.removeItem('counter-app')
}

function handleKeydown(event) {
  if (event.target.tagName === 'INPUT') return
  
  switch (event.key) {
    case 'ArrowUp':
    case '+':
    case '=':
      event.preventDefault()
      increment()
      break
    case 'ArrowDown':
    case '-':
      event.preventDefault()
      decrement()
      break
    case 'r':
    case 'R':
      event.preventDefault()
      reset()
      break
    case 'z':
      if (event.ctrlKey || event.metaKey) {
        event.preventDefault()
        event.shiftKey ? redo() : undo()
      }
      break
    case 'y':
      if (event.ctrlKey || event.metaKey) {
        event.preventDefault()
        redo()
      }
      break
  }
}
</script>

<template>
  <div class="counter-app">
    <h1>🔢 Counter App</h1>
    
    <div class="undo-redo">
      <button @click="undo" :disabled="!canUndo" class="btn-small">↩️ Undo</button>
      <button @click="redo" :disabled="!canRedo" class="btn-small">Redo ↪️</button>
    </div>
    
    <div class="limits">
      <div class="limit-control">
        <label>Min:</label>
        <input v-model.number="min" type="number" class="limit-input">
      </div>
      <div class="limit-control">
        <label>Max:</label>
        <input v-model.number="max" type="number" class="limit-input">
      </div>
    </div>
    
    <div class="step-control">
      <label>Qadam:</label>
      <input v-model.number="step" type="number" min="1" class="step-input">
    </div>
    
    <div class="counter-display">
      <span class="count" :style="{ color: countColor }">{{ count }}</span>
    </div>
    
    <div class="progress-container">
      <div class="progress-bar" :style="{ width: progress + '%' }"></div>
      <span class="progress-text">{{ progress }}%</span>
    </div>
    
    <div class="controls">
      <button @click="decrement" :disabled="!canDecrement" class="btn btn-minus">−{{ step }}</button>
      <button @click="reset" class="btn btn-reset">Reset</button>
      <button @click="increment" :disabled="!canIncrement" class="btn btn-plus">+{{ step }}</button>
    </div>
    
    <div class="history">
      <h3>📜 Tarix</h3>
      <div class="history-items">
        <span v-for="(value, index) in recentHistory" :key="index" class="history-item">{{ value }}</span>
      </div>
    </div>
    
    <div class="shortcuts">
      <p>⌨️ ↑/+ Oshirish | ↓/- Kamaytirish | R Reset | Ctrl+Z Undo | Ctrl+Y Redo</p>
    </div>
    
    <button @click="clearAll" class="btn-clear">🗑️ Tozalash</button>
  </div>
</template>

<style>
/* Stillar yuqorida berilgan */
</style>
```

---

## 📝 O'rganilgan Tushunchalar

Bu loyihada quyidagilarni amalda qo'lladik:

1. **ref()** - reactive state yaratish
2. **computed()** - hisoblangan qiymatlar
3. **watch()** - o'zgarishlarni kuzatish
4. **onMounted/onUnmounted** - lifecycle hooks
5. **v-model** - form binding
6. **v-bind (:)** - attribute binding
7. **v-on (@)** - event handling
8. **:disabled** - shartli attribute
9. **:style** - dynamic styling
10. **LocalStorage** - ma'lumotlarni saqlash

---

## 🔗 Keyingi Loyiha

[06-Kun: Loyiha - Todo List →](./06-project-todo.md)
