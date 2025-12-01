# 📘 4-Kun: Event Handling va Form Bindings

> **Maqsad:** Vue.js da event handling va form bilan ishlashni noldan to'liq o'rganish
> **Vaqt:** 2-3 soat
> **Darajasi:** Boshlang'ich

---

## 📋 Mundarija

1. [Event Handling Nima?](#-1-event-handling-nima)
2. [v-on Directive](#-2-v-on-directive)
3. [Event Modifiers](#-3-event-modifiers)
4. [Key Modifiers](#-4-key-modifiers)
5. [Form Input Bindings - v-model](#-5-form-input-bindings---v-model)
6. [v-model Modifiers](#-6-v-model-modifiers)
7. [Murakkab Form Misollar](#-7-murakkab-form-misollar)
8. [Xatolar va Yechimlar](#-8-xatolar-va-yechimlar)
9. [Amaliy Mashqlar](#-9-amaliy-mashqlar)
10. [Xulosa](#-10-xulosa)

---

## 🎯 1. Event Handling Nima?

### Hayotiy Misol

Tasavvur qiling, siz **lift tugmasini** bosyapsiz:

```
┌─────────────────────────────────────┐
│                                     │
│    [1] [2] [3] [4] [5]              │
│                                     │
│    Siz "3" tugmasini bosdingiz      │
│              ↓                      │
│    Lift 3-qavatga harakat qiladi    │
│                                     │
└─────────────────────────────────────┘
```

Bu **event** (hodisa):
- **Event:** Tugma bosildi (click)
- **Handler:** Lift 3-qavatga boradi (funksiya)

Web dasturlashda ham xuddi shunday:
- Foydalanuvchi **tugma bosadi** → Funksiya ishlaydi
- Foydalanuvchi **matn yozadi** → Ma'lumot yangilanadi
- Foydalanuvchi **forma yuboradi** → Server ga so'rov ketadi

### Event Turlari

```
┌─────────────────────────────────────────────────────────────┐
│                    ASOSIY EVENT LAR                         │
├─────────────────────────────────────────────────────────────┤
│ MOUSE EVENTS:                                               │
│   click      - Bosish                                       │
│   dblclick   - Ikki marta bosish                            │
│   mouseenter - Ustiga kelish                                │
│   mouseleave - Ustidan ketish                               │
│   mousemove  - Harakatlanish                                │
│   mousedown  - Bosib turish                                 │
│   mouseup    - Qo'yib yuborish                              │
├─────────────────────────────────────────────────────────────┤
│ KEYBOARD EVENTS:                                            │
│   keydown    - Tugma bosildi                                │
│   keyup      - Tugma qo'yib yuborildi                       │
│   keypress   - Tugma bosildi (deprecated)                   │
├─────────────────────────────────────────────────────────────┤
│ FORM EVENTS:                                                │
│   submit     - Forma yuborildi                              │
│   input      - Qiymat o'zgardi                              │
│   change     - Qiymat o'zgardi (blur da)                    │
│   focus      - Element fokusga olindi                       │
│   blur       - Element fokusdan chiqdi                      │
├─────────────────────────────────────────────────────────────┤
│ OTHER EVENTS:                                               │
│   scroll     - Scroll qilindi                               │
│   resize     - O'lcham o'zgardi                             │
│   load       - Yuklandi                                     │
│   error      - Xato yuz berdi                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎮 2. v-on Directive

`v-on` - event larni tinglash uchun directive.

### Asosiy Sintaksis

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)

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
  <div>
    <h1>{{ count }}</h1>
    
    <!-- To'liq sintaksis -->
    <button v-on:click="increment">+1</button>
    
    <!-- Qisqa sintaksis (@ bilan) - TAVSIYA ETILADI -->
    <button @click="decrement">-1</button>
    <button @click="reset">Reset</button>
  </div>
</template>
```

### Inline Handler

Oddiy amallar uchun to'g'ridan-to'g'ri template da yozish mumkin:

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
const message = ref('Salom')
</script>

<template>
  <div>
    <!-- Inline expression -->
    <button @click="count++">+1</button>
    <button @click="count--">-1</button>
    <button @click="count = 0">Reset</button>
    
    <!-- Ko'p amallar -->
    <button @click="count++; message = 'Bosildi!'">
      Bos
    </button>
    
    <!-- Ternary -->
    <button @click="count = count >= 10 ? 0 : count + 1">
      {{ count >= 10 ? 'Reset' : '+1' }}
    </button>
  </div>
</template>
```

### Method Handler

Murakkab logika uchun method ishlatish yaxshiroq:

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
const history = ref([])

function increment() {
  count.value++
  history.value.push(`+1 → ${count.value}`)
}

function decrement() {
  if (count.value > 0) {
    count.value--
    history.value.push(`-1 → ${count.value}`)
  }
}

function reset() {
  count.value = 0
  history.value = []
}

// Event obyekti bilan
function handleClick(event) {
  console.log('Event:', event)
  console.log('Target:', event.target)
  console.log('Type:', event.type)
}
</script>

<template>
  <div>
    <h1>{{ count }}</h1>
    
    <button @click="increment">+1</button>
    <button @click="decrement">-1</button>
    <button @click="reset">Reset</button>
    
    <!-- Event obyektini olish -->
    <button @click="handleClick">Event ko'rish</button>
    
    <h3>Tarix:</h3>
    <ul>
      <li v-for="(item, index) in history" :key="index">
        {{ item }}
      </li>
    </ul>
  </div>
</template>
```

### Argument Uzatish

```vue
<script setup>
import { ref } from 'vue'

const message = ref('')

// Oddiy argument
function greet(name) {
  message.value = `Salom, ${name}!`
}

// Ko'p argument
function calculate(a, b, operation) {
  if (operation === 'add') {
    message.value = `${a} + ${b} = ${a + b}`
  } else if (operation === 'multiply') {
    message.value = `${a} × ${b} = ${a * b}`
  }
}

// Argument + Event
function handleButtonClick(buttonName, event) {
  console.log(`${buttonName} bosildi`)
  console.log('Event:', event)
  message.value = `${buttonName} tugmasi bosildi`
}
</script>

<template>
  <div>
    <p>{{ message }}</p>
    
    <!-- Oddiy argument -->
    <button @click="greet('Ali')">Ali ga salom</button>
    <button @click="greet('Vali')">Vali ga salom</button>
    
    <!-- Ko'p argument -->
    <button @click="calculate(5, 3, 'add')">5 + 3</button>
    <button @click="calculate(5, 3, 'multiply')">5 × 3</button>
    
    <!-- Argument + Event ($event) -->
    <button @click="handleButtonClick('Birinchi', $event)">
      Birinchi
    </button>
    <button @click="handleButtonClick('Ikkinchi', $event)">
      Ikkinchi
    </button>
    
    <!-- Arrow function bilan -->
    <button @click="(e) => handleButtonClick('Uchinchi', e)">
      Uchinchi
    </button>
  </div>
</template>
```

### Turli Event lar

```vue
<script setup>
import { ref } from 'vue'

const log = ref([])

function addLog(eventType, details = '') {
  const time = new Date().toLocaleTimeString()
  log.value.unshift(`[${time}] ${eventType} ${details}`)
  
  // Faqat oxirgi 10 ta
  if (log.value.length > 10) {
    log.value.pop()
  }
}

function handleMouseMove(event) {
  addLog('mousemove', `x:${event.clientX}, y:${event.clientY}`)
}
</script>

<template>
  <div>
    <h2>Event Demo</h2>
    
    <!-- Mouse events -->
    <div class="event-box">
      <button @click="addLog('click')">Click</button>
      <button @dblclick="addLog('dblclick')">Double Click</button>
      
      <div 
        class="hover-box"
        @mouseenter="addLog('mouseenter')"
        @mouseleave="addLog('mouseleave')"
      >
        Hover me
      </div>
      
      <div 
        class="move-box"
        @mousemove="handleMouseMove"
      >
        Move mouse here
      </div>
    </div>
    
    <!-- Keyboard events -->
    <div class="event-box">
      <input 
        @keydown="addLog('keydown', $event.key)"
        @keyup="addLog('keyup', $event.key)"
        placeholder="Type here..."
      >
    </div>
    
    <!-- Focus events -->
    <div class="event-box">
      <input 
        @focus="addLog('focus')"
        @blur="addLog('blur')"
        placeholder="Focus me..."
      >
    </div>
    
    <!-- Log -->
    <div class="log">
      <h3>Event Log:</h3>
      <div v-for="(item, index) in log" :key="index">
        {{ item }}
      </div>
    </div>
  </div>
</template>

<style scoped>
.event-box {
  margin: 20px 0;
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 8px;
}

.hover-box, .move-box {
  padding: 20px;
  background: #f0f0f0;
  margin: 10px 0;
  text-align: center;
}

.hover-box:hover {
  background: #e0e0e0;
}

.log {
  max-height: 200px;
  overflow-y: auto;
  padding: 10px;
  background: #f9f9f9;
  font-family: monospace;
  font-size: 12px;
}
</style>
```


---

## 🎛️ 3. Event Modifiers

Event modifiers - event ning xatti-harakatini o'zgartirish uchun.

### Asosiy Modifiers

```vue
<script setup>
import { ref } from 'vue'

const message = ref('')

function handleSubmit() {
  message.value = 'Forma yuborildi!'
}

function handleClick() {
  message.value = 'Bosildi!'
}

function handleLinkClick() {
  message.value = 'Link bosildi (sahifa o\'zgarmadi)'
}
</script>

<template>
  <div>
    <p>{{ message }}</p>
    
    <!-- .prevent - preventDefault() -->
    <!-- Forma yuborilganda sahifa yangilanmaydi -->
    <form @submit.prevent="handleSubmit">
      <input type="text" placeholder="Matn...">
      <button type="submit">Yuborish</button>
    </form>
    
    <!-- .prevent - link uchun -->
    <!-- Sahifa o'zgarmaydi -->
    <a href="https://google.com" @click.prevent="handleLinkClick">
      Google (o'tmaydi)
    </a>
    
    <!-- .stop - stopPropagation() -->
    <!-- Event parent ga o'tmaydi -->
    <div @click="message = 'Parent bosildi'" class="parent">
      Parent
      <button @click.stop="message = 'Child bosildi'">
        Child (stop)
      </button>
      <button @click="message = 'Child bosildi (no stop)'">
        Child (no stop)
      </button>
    </div>
    
    <!-- .once - faqat bir marta -->
    <button @click.once="message = 'Faqat bir marta ishlaydi'">
      Once
    </button>
    
    <!-- .self - faqat o'zi bosilganda -->
    <div @click.self="message = 'Div bosildi'" class="self-box">
      <span>Span (div ishlamaydi)</span>
      <p>Div ni bosing</p>
    </div>
    
    <!-- .capture - capture phase da -->
    <div @click.capture="message = 'Capture: Parent'" class="parent">
      <button @click="message = 'Bubble: Child'">
        Capture Demo
      </button>
    </div>
    
    <!-- .passive - scroll performance uchun -->
    <div @scroll.passive="handleScroll" class="scroll-box">
      Scroll content...
    </div>
  </div>
</template>

<style scoped>
.parent {
  padding: 20px;
  background: #e0e0e0;
  margin: 10px 0;
}

.self-box {
  padding: 20px;
  background: #f0f0f0;
  cursor: pointer;
}

.scroll-box {
  height: 100px;
  overflow-y: scroll;
  border: 1px solid #ddd;
}
</style>
```

### Modifier Kombinatsiyalari

```vue
<template>
  <!-- Bir nechta modifier -->
  <form @submit.prevent.stop="handleSubmit">
    <!-- prevent + stop -->
  </form>
  
  <!-- Tartib muhim! -->
  <a @click.prevent.self="handleClick">
    <!-- prevent, keyin self tekshiriladi -->
  </a>
  
  <a @click.self.prevent="handleClick">
    <!-- self, keyin prevent -->
  </a>
</template>
```

### Modifiers Jadvali

| Modifier | Vazifasi | Misol |
|----------|----------|-------|
| `.prevent` | `preventDefault()` | Form submit, link click |
| `.stop` | `stopPropagation()` | Event bubbling to'xtatish |
| `.once` | Faqat bir marta | One-time action |
| `.self` | Faqat o'zi | Parent/child farqlash |
| `.capture` | Capture phase | Event capture |
| `.passive` | Passive listener | Scroll performance |

---

## ⌨️ 4. Key Modifiers

Klaviatura tugmalari uchun maxsus modifiers.

### Asosiy Key Modifiers

```vue
<script setup>
import { ref } from 'vue'

const message = ref('')
const searchQuery = ref('')
const todos = ref([])
const newTodo = ref('')

function search() {
  message.value = `Qidirilmoqda: ${searchQuery.value}`
}

function addTodo() {
  if (newTodo.value.trim()) {
    todos.value.push(newTodo.value.trim())
    newTodo.value = ''
  }
}

function clearInput() {
  searchQuery.value = ''
  message.value = 'Tozalandi'
}
</script>

<template>
  <div>
    <p>{{ message }}</p>
    
    <!-- .enter - Enter tugmasi -->
    <input 
      v-model="searchQuery"
      @keyup.enter="search"
      placeholder="Enter bosing..."
    >
    
    <!-- .escape - Escape tugmasi -->
    <input 
      v-model="searchQuery"
      @keyup.escape="clearInput"
      placeholder="Escape - tozalash"
    >
    
    <!-- Todo qo'shish -->
    <div>
      <input 
        v-model="newTodo"
        @keyup.enter="addTodo"
        placeholder="Yangi todo (Enter)"
      >
      <ul>
        <li v-for="(todo, index) in todos" :key="index">
          {{ todo }}
        </li>
      </ul>
    </div>
    
    <!-- Boshqa tugmalar -->
    <input 
      @keyup.tab="message = 'Tab bosildi'"
      @keyup.delete="message = 'Delete bosildi'"
      @keyup.backspace="message = 'Backspace bosildi'"
      @keyup.space="message = 'Space bosildi'"
      @keyup.up="message = 'Up arrow'"
      @keyup.down="message = 'Down arrow'"
      @keyup.left="message = 'Left arrow'"
      @keyup.right="message = 'Right arrow'"
      placeholder="Turli tugmalarni bosing..."
    >
  </div>
</template>
```

### System Modifiers

```vue
<script setup>
import { ref } from 'vue'

const message = ref('')
</script>

<template>
  <div>
    <p>{{ message }}</p>
    
    <!-- Ctrl + tugma -->
    <input 
      @keyup.ctrl.enter="message = 'Ctrl + Enter'"
      @keyup.ctrl.s="message = 'Ctrl + S (saqlash)'"
      placeholder="Ctrl + Enter yoki Ctrl + S"
    >
    
    <!-- Alt + tugma -->
    <input 
      @keyup.alt.enter="message = 'Alt + Enter'"
      placeholder="Alt + Enter"
    >
    
    <!-- Shift + tugma -->
    <input 
      @keyup.shift.enter="message = 'Shift + Enter'"
      placeholder="Shift + Enter"
    >
    
    <!-- Meta (Cmd/Win) + tugma -->
    <input 
      @keyup.meta.enter="message = 'Meta + Enter'"
      placeholder="Cmd/Win + Enter"
    >
    
    <!-- Kombinatsiyalar -->
    <input 
      @keyup.ctrl.shift.enter="message = 'Ctrl + Shift + Enter'"
      placeholder="Ctrl + Shift + Enter"
    >
    
    <!-- .exact - faqat belgilangan tugmalar -->
    <button @click.ctrl.exact="message = 'Faqat Ctrl + Click'">
      Ctrl + Click (exact)
    </button>
    
    <button @click.exact="message = 'Faqat Click (modifier siz)'">
      Click (exact, modifier siz)
    </button>
  </div>
</template>
```

### Mouse Button Modifiers

```vue
<script setup>
import { ref } from 'vue'

const message = ref('')
</script>

<template>
  <div>
    <p>{{ message }}</p>
    
    <!-- Chap tugma (default) -->
    <button @click.left="message = 'Chap tugma'">
      Chap tugma
    </button>
    
    <!-- O'ng tugma -->
    <button @click.right.prevent="message = 'O\'ng tugma'">
      O'ng tugma
    </button>
    
    <!-- O'rta tugma -->
    <button @click.middle="message = 'O\'rta tugma'">
      O'rta tugma
    </button>
  </div>
</template>
```

---

## 📝 5. Form Input Bindings - v-model

`v-model` - ikki tomonlama (two-way) data binding.

### v-model Nima?

```
┌─────────────────────────────────────────────────────────────┐
│                    v-model = TWO-WAY BINDING                │
│                                                             │
│   ┌─────────────┐                    ┌─────────────┐        │
│   │   DATA      │ ←───────────────── │   INPUT     │        │
│   │  (ref)      │ ───────────────→   │  (element)  │        │
│   └─────────────┘                    └─────────────┘        │
│                                                             │
│   Data o'zgarsa → Input yangilanadi                         │
│   Input o'zgarsa → Data yangilanadi                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### v-model = v-bind + v-on

```vue
<script setup>
import { ref } from 'vue'

const message = ref('Salom')
</script>

<template>
  <!-- v-model -->
  <input v-model="message">
  
  <!-- Yuqoridagi quyidagiga teng: -->
  <input 
    :value="message"
    @input="message = $event.target.value"
  >
</template>
```

### Text Input

```vue
<script setup>
import { ref } from 'vue'

const name = ref('')
const email = ref('')
const password = ref('')
const bio = ref('')
</script>

<template>
  <div class="form">
    <!-- Text input -->
    <div class="field">
      <label>Ism:</label>
      <input v-model="name" type="text" placeholder="Ismingiz">
      <p>Kiritilgan: {{ name }}</p>
    </div>
    
    <!-- Email input -->
    <div class="field">
      <label>Email:</label>
      <input v-model="email" type="email" placeholder="email@example.com">
      <p>Kiritilgan: {{ email }}</p>
    </div>
    
    <!-- Password input -->
    <div class="field">
      <label>Parol:</label>
      <input v-model="password" type="password" placeholder="Parol">
      <p>Uzunlik: {{ password.length }} ta belgi</p>
    </div>
    
    <!-- Textarea -->
    <div class="field">
      <label>Bio:</label>
      <textarea v-model="bio" placeholder="O'zingiz haqingizda..." rows="4"></textarea>
      <p>{{ bio.length }} / 200 belgi</p>
    </div>
  </div>
</template>
```

### Checkbox

```vue
<script setup>
import { ref } from 'vue'

// Single checkbox - boolean
const isAgree = ref(false)
const rememberMe = ref(true)

// Multiple checkboxes - array
const selectedFruits = ref([])
const fruits = ['Olma', 'Banan', 'Uzum', 'Anor']

// Custom values
const toggle = ref('no')
</script>

<template>
  <div class="form">
    <!-- Single checkbox -->
    <div class="field">
      <label>
        <input type="checkbox" v-model="isAgree">
        Shartlarga roziman
      </label>
      <p>Rozimi: {{ isAgree ? 'Ha' : 'Yo\'q' }}</p>
    </div>
    
    <div class="field">
      <label>
        <input type="checkbox" v-model="rememberMe">
        Meni eslab qol
      </label>
    </div>
    
    <!-- Multiple checkboxes -->
    <div class="field">
      <p>Sevimli mevalar:</p>
      <label v-for="fruit in fruits" :key="fruit">
        <input 
          type="checkbox" 
          v-model="selectedFruits"
          :value="fruit"
        >
        {{ fruit }}
      </label>
      <p>Tanlangan: {{ selectedFruits.join(', ') || 'Hech narsa' }}</p>
    </div>
    
    <!-- Custom true/false values -->
    <div class="field">
      <label>
        <input 
          type="checkbox" 
          v-model="toggle"
          true-value="yes"
          false-value="no"
        >
        Toggle (yes/no)
      </label>
      <p>Qiymat: {{ toggle }}</p>
    </div>
  </div>
</template>
```

### Radio Buttons

```vue
<script setup>
import { ref } from 'vue'

const gender = ref('')
const plan = ref('free')
const color = ref('')

const plans = [
  { value: 'free', label: 'Bepul', price: 0 },
  { value: 'basic', label: 'Asosiy', price: 10 },
  { value: 'pro', label: 'Professional', price: 25 }
]
</script>

<template>
  <div class="form">
    <!-- Gender -->
    <div class="field">
      <p>Jins:</p>
      <label>
        <input type="radio" v-model="gender" value="male">
        Erkak
      </label>
      <label>
        <input type="radio" v-model="gender" value="female">
        Ayol
      </label>
      <p>Tanlangan: {{ gender || 'Tanlanmagan' }}</p>
    </div>
    
    <!-- Plans -->
    <div class="field">
      <p>Tarif:</p>
      <label v-for="p in plans" :key="p.value">
        <input type="radio" v-model="plan" :value="p.value">
        {{ p.label }} (${{ p.price }}/oy)
      </label>
      <p>Tanlangan: {{ plan }}</p>
    </div>
    
    <!-- Colors with styling -->
    <div class="field">
      <p>Rang:</p>
      <label v-for="c in ['red', 'green', 'blue']" :key="c">
        <input type="radio" v-model="color" :value="c">
        <span :style="{ color: c }">{{ c }}</span>
      </label>
      <p :style="{ color: color }">Tanlangan: {{ color }}</p>
    </div>
  </div>
</template>
```

### Select (Dropdown)

```vue
<script setup>
import { ref } from 'vue'

// Single select
const selectedCity = ref('')
const cities = ['Toshkent', 'Samarqand', 'Buxoro', 'Xiva', 'Namangan']

// Multiple select
const selectedSkills = ref([])
const skills = ['JavaScript', 'Python', 'Go', 'Rust', 'Java']

// Object options
const selectedCountry = ref(null)
const countries = [
  { code: 'UZ', name: 'O\'zbekiston' },
  { code: 'KZ', name: 'Qozog\'iston' },
  { code: 'KG', name: 'Qirg\'iziston' }
]
</script>

<template>
  <div class="form">
    <!-- Single select -->
    <div class="field">
      <label>Shahar:</label>
      <select v-model="selectedCity">
        <option value="" disabled>Tanlang...</option>
        <option v-for="city in cities" :key="city" :value="city">
          {{ city }}
        </option>
      </select>
      <p>Tanlangan: {{ selectedCity || 'Tanlanmagan' }}</p>
    </div>
    
    <!-- Multiple select -->
    <div class="field">
      <label>Ko'nikmalar (Ctrl + click):</label>
      <select v-model="selectedSkills" multiple>
        <option v-for="skill in skills" :key="skill" :value="skill">
          {{ skill }}
        </option>
      </select>
      <p>Tanlangan: {{ selectedSkills.join(', ') || 'Hech narsa' }}</p>
    </div>
    
    <!-- Object options -->
    <div class="field">
      <label>Davlat:</label>
      <select v-model="selectedCountry">
        <option :value="null" disabled>Tanlang...</option>
        <option 
          v-for="country in countries" 
          :key="country.code" 
          :value="country"
        >
          {{ country.name }}
        </option>
      </select>
      <p v-if="selectedCountry">
        Tanlangan: {{ selectedCountry.name }} ({{ selectedCountry.code }})
      </p>
    </div>
  </div>
</template>
```


---

## 🎛️ 6. v-model Modifiers

### .lazy - blur da yangilash

```vue
<script setup>
import { ref } from 'vue'

const immediate = ref('')
const lazy = ref('')
</script>

<template>
  <div>
    <!-- Default - har bir keystroke da -->
    <input v-model="immediate" placeholder="Immediate">
    <p>Immediate: {{ immediate }}</p>
    
    <!-- .lazy - faqat blur (fokusdan chiqqanda) -->
    <input v-model.lazy="lazy" placeholder="Lazy">
    <p>Lazy: {{ lazy }}</p>
  </div>
</template>
```

### .number - raqamga aylantirish

```vue
<script setup>
import { ref } from 'vue'

const withoutNumber = ref('')
const withNumber = ref('')
</script>

<template>
  <div>
    <!-- String sifatida -->
    <input v-model="withoutNumber" type="number">
    <p>Type: {{ typeof withoutNumber }} - {{ withoutNumber }}</p>
    <!-- "123" - string -->
    
    <!-- .number - raqam sifatida -->
    <input v-model.number="withNumber" type="number">
    <p>Type: {{ typeof withNumber }} - {{ withNumber }}</p>
    <!-- 123 - number -->
  </div>
</template>
```

### .trim - bo'sh joylarni olib tashlash

```vue
<script setup>
import { ref } from 'vue'

const withoutTrim = ref('')
const withTrim = ref('')
</script>

<template>
  <div>
    <!-- Bo'sh joylar saqlanadi -->
    <input v-model="withoutTrim" placeholder="Without trim">
    <p>Uzunlik: {{ withoutTrim.length }} - "{{ withoutTrim }}"</p>
    
    <!-- .trim - boshi va oxiridagi bo'sh joylar olib tashlanadi -->
    <input v-model.trim="withTrim" placeholder="With trim">
    <p>Uzunlik: {{ withTrim.length }} - "{{ withTrim }}"</p>
  </div>
</template>
```

### Modifier Kombinatsiyalari

```vue
<script setup>
import { ref } from 'vue'

const price = ref(0)
const name = ref('')
</script>

<template>
  <!-- Ko'p modifier -->
  <input v-model.number.lazy="price" type="number">
  <input v-model.trim.lazy="name" type="text">
</template>
```

---

## 🏗️ 7. Murakkab Form Misollar

### Misol 1: Ro'yxatdan O'tish Formasi

```vue
<script setup>
import { ref, reactive, computed } from 'vue'

const form = reactive({
  firstName: '',
  lastName: '',
  email: '',
  password: '',
  confirmPassword: '',
  phone: '',
  birthDate: '',
  gender: '',
  country: '',
  agreeToTerms: false,
  newsletter: false
})

const countries = [
  'O\'zbekiston',
  'Qozog\'iston',
  'Rossiya',
  'Turkiya',
  'AQSH'
]

const errors = reactive({
  firstName: '',
  lastName: '',
  email: '',
  password: '',
  confirmPassword: '',
  agreeToTerms: ''
})

const isSubmitting = ref(false)
const submitSuccess = ref(false)

// Validation
function validateForm() {
  let isValid = true
  
  // Reset errors
  Object.keys(errors).forEach(key => errors[key] = '')
  
  // First name
  if (!form.firstName.trim()) {
    errors.firstName = 'Ism kiritilishi shart'
    isValid = false
  }
  
  // Last name
  if (!form.lastName.trim()) {
    errors.lastName = 'Familiya kiritilishi shart'
    isValid = false
  }
  
  // Email
  if (!form.email) {
    errors.email = 'Email kiritilishi shart'
    isValid = false
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
    errors.email = 'Email formati noto\'g\'ri'
    isValid = false
  }
  
  // Password
  if (!form.password) {
    errors.password = 'Parol kiritilishi shart'
    isValid = false
  } else if (form.password.length < 8) {
    errors.password = 'Parol kamida 8 ta belgidan iborat bo\'lishi kerak'
    isValid = false
  }
  
  // Confirm password
  if (form.password !== form.confirmPassword) {
    errors.confirmPassword = 'Parollar mos kelmaydi'
    isValid = false
  }
  
  // Terms
  if (!form.agreeToTerms) {
    errors.agreeToTerms = 'Shartlarga rozilik bildirish shart'
    isValid = false
  }
  
  return isValid
}

// Full name computed
const fullName = computed(() => {
  return `${form.firstName} ${form.lastName}`.trim()
})

// Password strength
const passwordStrength = computed(() => {
  const password = form.password
  if (!password) return { level: 0, text: '' }
  
  let strength = 0
  if (password.length >= 8) strength++
  if (/[A-Z]/.test(password)) strength++
  if (/[a-z]/.test(password)) strength++
  if (/[0-9]/.test(password)) strength++
  if (/[^A-Za-z0-9]/.test(password)) strength++
  
  const levels = ['', 'Juda zaif', 'Zaif', 'O\'rtacha', 'Kuchli', 'Juda kuchli']
  return { level: strength, text: levels[strength] }
})

async function handleSubmit() {
  if (!validateForm()) return
  
  isSubmitting.value = true
  
  try {
    // Simulate API call
    await new Promise(resolve => setTimeout(resolve, 2000))
    
    console.log('Form data:', { ...form })
    submitSuccess.value = true
    
    // Reset form
    Object.keys(form).forEach(key => {
      if (typeof form[key] === 'boolean') {
        form[key] = false
      } else {
        form[key] = ''
      }
    })
  } catch (error) {
    console.error('Error:', error)
  } finally {
    isSubmitting.value = false
  }
}

function resetForm() {
  Object.keys(form).forEach(key => {
    if (typeof form[key] === 'boolean') {
      form[key] = false
    } else {
      form[key] = ''
    }
  })
  Object.keys(errors).forEach(key => errors[key] = '')
  submitSuccess.value = false
}
</script>

<template>
  <div class="registration-form">
    <h2>📝 Ro'yxatdan O'tish</h2>
    
    <!-- Success message -->
    <div v-if="submitSuccess" class="success-message">
      ✅ Muvaffaqiyatli ro'yxatdan o'tdingiz!
      <button @click="submitSuccess = false">Yopish</button>
    </div>
    
    <form @submit.prevent="handleSubmit" v-else>
      <!-- Name fields -->
      <div class="row">
        <div class="field">
          <label>Ism *</label>
          <input 
            v-model.trim="form.firstName"
            type="text"
            :class="{ error: errors.firstName }"
            placeholder="Ismingiz"
          >
          <span v-if="errors.firstName" class="error-text">
            {{ errors.firstName }}
          </span>
        </div>
        
        <div class="field">
          <label>Familiya *</label>
          <input 
            v-model.trim="form.lastName"
            type="text"
            :class="{ error: errors.lastName }"
            placeholder="Familiyangiz"
          >
          <span v-if="errors.lastName" class="error-text">
            {{ errors.lastName }}
          </span>
        </div>
      </div>
      
      <!-- Preview -->
      <p v-if="fullName" class="preview">
        Salom, {{ fullName }}! 👋
      </p>
      
      <!-- Email -->
      <div class="field">
        <label>Email *</label>
        <input 
          v-model.trim="form.email"
          type="email"
          :class="{ error: errors.email }"
          placeholder="email@example.com"
        >
        <span v-if="errors.email" class="error-text">
          {{ errors.email }}
        </span>
      </div>
      
      <!-- Password -->
      <div class="field">
        <label>Parol *</label>
        <input 
          v-model="form.password"
          type="password"
          :class="{ error: errors.password }"
          placeholder="Kamida 8 ta belgi"
        >
        <span v-if="errors.password" class="error-text">
          {{ errors.password }}
        </span>
        <div v-if="form.password" class="password-strength">
          <div 
            class="strength-bar"
            :class="'level-' + passwordStrength.level"
            :style="{ width: (passwordStrength.level * 20) + '%' }"
          ></div>
          <span>{{ passwordStrength.text }}</span>
        </div>
      </div>
      
      <!-- Confirm Password -->
      <div class="field">
        <label>Parolni tasdiqlang *</label>
        <input 
          v-model="form.confirmPassword"
          type="password"
          :class="{ error: errors.confirmPassword }"
          placeholder="Parolni qayta kiriting"
        >
        <span v-if="errors.confirmPassword" class="error-text">
          {{ errors.confirmPassword }}
        </span>
      </div>
      
      <!-- Phone -->
      <div class="field">
        <label>Telefon</label>
        <input 
          v-model="form.phone"
          type="tel"
          placeholder="+998 90 123 45 67"
        >
      </div>
      
      <!-- Birth date -->
      <div class="field">
        <label>Tug'ilgan sana</label>
        <input 
          v-model="form.birthDate"
          type="date"
        >
      </div>
      
      <!-- Gender -->
      <div class="field">
        <label>Jins</label>
        <div class="radio-group">
          <label>
            <input type="radio" v-model="form.gender" value="male">
            Erkak
          </label>
          <label>
            <input type="radio" v-model="form.gender" value="female">
            Ayol
          </label>
        </div>
      </div>
      
      <!-- Country -->
      <div class="field">
        <label>Davlat</label>
        <select v-model="form.country">
          <option value="">Tanlang...</option>
          <option v-for="country in countries" :key="country" :value="country">
            {{ country }}
          </option>
        </select>
      </div>
      
      <!-- Checkboxes -->
      <div class="field">
        <label class="checkbox-label" :class="{ error: errors.agreeToTerms }">
          <input type="checkbox" v-model="form.agreeToTerms">
          Foydalanish shartlariga roziman *
        </label>
        <span v-if="errors.agreeToTerms" class="error-text">
          {{ errors.agreeToTerms }}
        </span>
      </div>
      
      <div class="field">
        <label class="checkbox-label">
          <input type="checkbox" v-model="form.newsletter">
          Yangiliklarni email orqali olish
        </label>
      </div>
      
      <!-- Buttons -->
      <div class="buttons">
        <button type="button" @click="resetForm" class="btn-secondary">
          Tozalash
        </button>
        <button type="submit" :disabled="isSubmitting" class="btn-primary">
          {{ isSubmitting ? 'Yuborilmoqda...' : 'Ro\'yxatdan o\'tish' }}
        </button>
      </div>
    </form>
  </div>
</template>

<style scoped>
.registration-form {
  max-width: 500px;
  margin: 0 auto;
  padding: 20px;
}

.row {
  display: flex;
  gap: 15px;
}

.row .field {
  flex: 1;
}

.field {
  margin-bottom: 15px;
}

.field label {
  display: block;
  margin-bottom: 5px;
  font-weight: 500;
}

.field input,
.field select {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-size: 14px;
}

.field input.error,
.field select.error {
  border-color: #e74c3c;
}

.error-text {
  color: #e74c3c;
  font-size: 12px;
  margin-top: 5px;
  display: block;
}

.preview {
  padding: 10px;
  background: #e8f5e9;
  border-radius: 5px;
  margin-bottom: 15px;
}

.password-strength {
  margin-top: 5px;
}

.strength-bar {
  height: 5px;
  border-radius: 3px;
  transition: width 0.3s;
}

.level-1 { background: #e74c3c; }
.level-2 { background: #e67e22; }
.level-3 { background: #f1c40f; }
.level-4 { background: #2ecc71; }
.level-5 { background: #27ae60; }

.radio-group {
  display: flex;
  gap: 20px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}

.buttons {
  display: flex;
  gap: 10px;
  margin-top: 20px;
}

.btn-primary,
.btn-secondary {
  padding: 12px 24px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 14px;
}

.btn-primary {
  background: #3498db;
  color: white;
  flex: 1;
}

.btn-primary:disabled {
  background: #bdc3c7;
  cursor: not-allowed;
}

.btn-secondary {
  background: #ecf0f1;
}

.success-message {
  padding: 20px;
  background: #d4edda;
  border-radius: 5px;
  text-align: center;
}
</style>
```


---

## ❌ 8. Xatolar va Yechimlar

### Xato 1: v-model primitive da ishlamaydi

```vue
<script setup>
import { ref } from 'vue'

// ❌ XATO - primitive qiymat
let name = 'Ali'

// ✅ TO'G'RI - ref ishlatish
const name = ref('Ali')
</script>

<template>
  <!-- ❌ XATO -->
  <input v-model="name">
  
  <!-- ✅ TO'G'RI -->
  <input v-model="name">
</template>
```

### Xato 2: Checkbox array bilan

```vue
<script setup>
import { ref } from 'vue'

// ❌ XATO - string
const selected = ref('')

// ✅ TO'G'RI - array
const selected = ref([])
</script>

<template>
  <!-- Multiple checkbox uchun array kerak -->
  <input type="checkbox" v-model="selected" value="a">
  <input type="checkbox" v-model="selected" value="b">
</template>
```

### Xato 3: Select default value

```vue
<script setup>
import { ref } from 'vue'

// ❌ XATO - undefined
const selected = ref()

// ✅ TO'G'RI - bo'sh string yoki null
const selected = ref('')
</script>

<template>
  <select v-model="selected">
    <option value="" disabled>Tanlang...</option>
    <option value="a">A</option>
  </select>
</template>
```

### Xato 4: Form submit reload

```vue
<template>
  <!-- ❌ XATO - sahifa reload bo'ladi -->
  <form @submit="handleSubmit">
  
  <!-- ✅ TO'G'RI - .prevent -->
  <form @submit.prevent="handleSubmit">
</template>
```

### Xato 5: Number input string qaytaradi

```vue
<script setup>
import { ref } from 'vue'

const age = ref(0)
</script>

<template>
  <!-- ❌ XATO - string qaytaradi -->
  <input v-model="age" type="number">
  <!-- typeof age === 'string' -->
  
  <!-- ✅ TO'G'RI - .number modifier -->
  <input v-model.number="age" type="number">
  <!-- typeof age === 'number' -->
</template>
```

---

## 📝 9. Amaliy Mashqlar

### Mashq 1: Login Form (Oson)

**Vazifa:** Login formasi yarating:
- Email va parol maydonlari
- "Meni eslab qol" checkbox
- Validation
- Submit

<details>
<summary>📖 Yechimni ko'rish</summary>

```vue
<script setup>
import { ref, reactive } from 'vue'

const form = reactive({
  email: '',
  password: '',
  rememberMe: false
})

const errors = reactive({
  email: '',
  password: ''
})

const isLoading = ref(false)

function validate() {
  errors.email = ''
  errors.password = ''
  
  if (!form.email) {
    errors.email = 'Email kiritilishi shart'
    return false
  }
  
  if (!form.password) {
    errors.password = 'Parol kiritilishi shart'
    return false
  }
  
  return true
}

async function handleSubmit() {
  if (!validate()) return
  
  isLoading.value = true
  
  // Simulate API
  await new Promise(r => setTimeout(r, 1500))
  
  console.log('Login:', form)
  alert('Muvaffaqiyatli!')
  
  isLoading.value = false
}
</script>

<template>
  <form @submit.prevent="handleSubmit" class="login-form">
    <h2>🔐 Kirish</h2>
    
    <div class="field">
      <label>Email</label>
      <input 
        v-model.trim="form.email"
        type="email"
        :class="{ error: errors.email }"
        placeholder="email@example.com"
      >
      <span v-if="errors.email" class="error-text">{{ errors.email }}</span>
    </div>
    
    <div class="field">
      <label>Parol</label>
      <input 
        v-model="form.password"
        type="password"
        :class="{ error: errors.password }"
        placeholder="Parolingiz"
      >
      <span v-if="errors.password" class="error-text">{{ errors.password }}</span>
    </div>
    
    <div class="field">
      <label class="checkbox">
        <input type="checkbox" v-model="form.rememberMe">
        Meni eslab qol
      </label>
    </div>
    
    <button type="submit" :disabled="isLoading">
      {{ isLoading ? 'Kirish...' : 'Kirish' }}
    </button>
  </form>
</template>

<style scoped>
.login-form {
  max-width: 350px;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 10px;
}

.field {
  margin-bottom: 15px;
}

.field label {
  display: block;
  margin-bottom: 5px;
}

.field input[type="email"],
.field input[type="password"] {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
}

.field input.error {
  border-color: red;
}

.error-text {
  color: red;
  font-size: 12px;
}

.checkbox {
  display: flex;
  align-items: center;
  gap: 8px;
}

button {
  width: 100%;
  padding: 12px;
  background: #3498db;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

button:disabled {
  background: #bdc3c7;
}
</style>
```

</details>

### Mashq 2: Todo App (O'rta)

**Vazifa:** Todo ilovasi yarating:
- Yangi todo qo'shish (Enter bilan)
- Todo ni bajarilgan deb belgilash
- Todo ni o'chirish
- Filter (All/Active/Completed)

<details>
<summary>📖 Yechimni ko'rish</summary>

```vue
<script setup>
import { ref, computed } from 'vue'

const todos = ref([
  { id: 1, text: 'Vue o\'rganish', done: false },
  { id: 2, text: 'Loyiha qilish', done: true }
])

const newTodo = ref('')
const filter = ref('all') // 'all', 'active', 'completed'

const filteredTodos = computed(() => {
  switch (filter.value) {
    case 'active':
      return todos.value.filter(t => !t.done)
    case 'completed':
      return todos.value.filter(t => t.done)
    default:
      return todos.value
  }
})

const stats = computed(() => ({
  total: todos.value.length,
  active: todos.value.filter(t => !t.done).length,
  completed: todos.value.filter(t => t.done).length
}))

function addTodo() {
  const text = newTodo.value.trim()
  if (!text) return
  
  todos.value.push({
    id: Date.now(),
    text,
    done: false
  })
  
  newTodo.value = ''
}

function removeTodo(id) {
  todos.value = todos.value.filter(t => t.id !== id)
}

function clearCompleted() {
  todos.value = todos.value.filter(t => !t.done)
}
</script>

<template>
  <div class="todo-app">
    <h2>📝 Todo List</h2>
    
    <!-- Add form -->
    <div class="add-form">
      <input 
        v-model="newTodo"
        @keyup.enter="addTodo"
        placeholder="Yangi todo... (Enter)"
      >
      <button @click="addTodo">Qo'shish</button>
    </div>
    
    <!-- Filters -->
    <div class="filters">
      <button 
        @click="filter = 'all'"
        :class="{ active: filter === 'all' }"
      >
        Hammasi ({{ stats.total }})
      </button>
      <button 
        @click="filter = 'active'"
        :class="{ active: filter === 'active' }"
      >
        Faol ({{ stats.active }})
      </button>
      <button 
        @click="filter = 'completed'"
        :class="{ active: filter === 'completed' }"
      >
        Bajarilgan ({{ stats.completed }})
      </button>
    </div>
    
    <!-- Todo list -->
    <ul class="todo-list">
      <li 
        v-for="todo in filteredTodos" 
        :key="todo.id"
        :class="{ done: todo.done }"
      >
        <input type="checkbox" v-model="todo.done">
        <span>{{ todo.text }}</span>
        <button @click="removeTodo(todo.id)" class="delete">✕</button>
      </li>
    </ul>
    
    <!-- Empty state -->
    <p v-if="filteredTodos.length === 0" class="empty">
      {{ filter === 'all' ? 'Todo yo\'q' : 'Bu kategoriyada todo yo\'q' }}
    </p>
    
    <!-- Clear completed -->
    <button 
      v-if="stats.completed > 0"
      @click="clearCompleted"
      class="clear-btn"
    >
      Bajarilganlarni tozalash
    </button>
  </div>
</template>

<style scoped>
.todo-app {
  max-width: 500px;
  padding: 20px;
}

.add-form {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.add-form input {
  flex: 1;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
}

.add-form button {
  padding: 10px 20px;
  background: #27ae60;
  color: white;
  border: none;
  border-radius: 5px;
}

.filters {
  display: flex;
  gap: 5px;
  margin-bottom: 15px;
}

.filters button {
  padding: 8px 12px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 5px;
  cursor: pointer;
}

.filters button.active {
  background: #3498db;
  color: white;
  border-color: #3498db;
}

.todo-list {
  list-style: none;
  padding: 0;
}

.todo-list li {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px;
  border-bottom: 1px solid #eee;
}

.todo-list li.done span {
  text-decoration: line-through;
  color: #999;
}

.todo-list li span {
  flex: 1;
}

.todo-list li .delete {
  background: none;
  border: none;
  color: #e74c3c;
  cursor: pointer;
  font-size: 16px;
}

.empty {
  text-align: center;
  color: #999;
  padding: 20px;
}

.clear-btn {
  width: 100%;
  padding: 10px;
  background: #e74c3c;
  color: white;
  border: none;
  border-radius: 5px;
  margin-top: 15px;
  cursor: pointer;
}
</style>
```

</details>

---

## 📊 10. Xulosa

### Event Handling

| Sintaksis | Misol |
|-----------|-------|
| `v-on:event` | `v-on:click="handler"` |
| `@event` | `@click="handler"` |
| Inline | `@click="count++"` |
| Method | `@click="handleClick"` |
| Argument | `@click="handleClick(item)"` |
| Event + Arg | `@click="handleClick(item, $event)"` |

### Event Modifiers

| Modifier | Vazifasi |
|----------|----------|
| `.prevent` | `preventDefault()` |
| `.stop` | `stopPropagation()` |
| `.once` | Faqat bir marta |
| `.self` | Faqat o'zi |
| `.capture` | Capture phase |
| `.passive` | Passive listener |

### Key Modifiers

| Modifier | Tugma |
|----------|-------|
| `.enter` | Enter |
| `.escape` | Escape |
| `.tab` | Tab |
| `.delete` | Delete/Backspace |
| `.space` | Space |
| `.up/down/left/right` | Arrow keys |
| `.ctrl/.alt/.shift/.meta` | System keys |

### v-model

| Element | Qiymat turi |
|---------|-------------|
| `input[text]` | String |
| `input[number]` | String (`.number` bilan Number) |
| `textarea` | String |
| `checkbox` (single) | Boolean |
| `checkbox` (multiple) | Array |
| `radio` | String |
| `select` (single) | String/Object |
| `select` (multiple) | Array |

### v-model Modifiers

| Modifier | Vazifasi |
|----------|----------|
| `.lazy` | Blur da yangilash |
| `.number` | Raqamga aylantirish |
| `.trim` | Bo'sh joylarni olib tashlash |

---

## 🔗 Keyingi Mavzu

[05-Kun: Loyiha - Counter App →](./05-project-counter.md)

---

## 📚 Qo'shimcha Resurslar

- [Vue.js Official - Event Handling](https://vuejs.org/guide/essentials/event-handling.html)
- [Vue.js Official - Form Input Bindings](https://vuejs.org/guide/essentials/forms.html)
