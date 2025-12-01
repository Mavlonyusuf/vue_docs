# 📘 1-Kun: Reactivity Asoslari - ref() va reactive()

> **Maqsad:** Vue.js ning eng muhim tushunchasi - Reactivity ni noldan to'liq tushunish
> **Vaqt:** 2-3 soat
> **Darajasi:** Mutlaqo boshlang'ich

---

## 📋 Mundarija

1. [Reactivity Nima va Nega Kerak?](#-1-reactivity-nima-va-nega-kerak)
2. [Oddiy JavaScript Muammosi](#-2-oddiy-javascript-muammosi)
3. [Vue.js Yechimi - Reactivity](#-3-vuejs-yechimi---reactivity)
4. [ref() - Batafsil O'rganamiz](#-4-ref---batafsil-organamiz)
5. [reactive() - Batafsil O'rganamiz](#-5-reactive---batafsil-organamiz)
6. [ref() vs reactive() - Qaysi Birini Tanlash?](#-6-ref-vs-reactive---qaysi-birini-tanlash)
7. [Reactivity Ichki Mexanizmi](#-7-reactivity-ichki-mexanizmi)
8. [Xatolar va Ularning Yechimlari](#-8-xatolar-va-ularning-yechimlari)
9. [Amaliy Mashqlar](#-9-amaliy-mashqlar)
10. [Xulosa](#-10-xulosa)

---

## 🎯 1. Reactivity Nima va Nega Kerak?

### Hayotiy Misol Bilan Tushuntirish

Tasavvur qiling, siz **harorat o'lchagich** yasayapsiz:

```
🌡️ Harorat: 25°C
```

Endi harorat o'zgardi - 30°C bo'ldi. Ekranda nima ko'rinishi kerak?

```
🌡️ Harorat: 30°C  ← Avtomatik yangilanishi kerak!
```

**Reactivity** - bu shunday tizim: **ma'lumot o'zgarganda, ekran avtomatik yangilanadi**.

### Nega Bu Muhim?

Tasavvur qiling, siz 100 ta joyda haroratni ko'rsatyapsiz:
- Bosh sahifada
- Sidebar da
- Header da
- Grafik da
- va hokazo...

Agar reactivity bo'lmasa, har safar harorat o'zgarganda **100 ta joyni qo'lda yangilashingiz** kerak bo'lardi. Bu:
- ❌ Juda ko'p kod
- ❌ Xatolarga olib keladi
- ❌ Vaqt talab qiladi

Vue.js bilan:
- ✅ Faqat 1 joyda o'zgartirasiz
- ✅ 100 ta joy AVTOMATIK yangilanadi
- ✅ Xatolar kam
- ✅ Kod toza va sodda

---

## 🔴 2. Oddiy JavaScript Muammosi

Keling, avval **oddiy JavaScript** da qanday muammo borligini ko'raylik.

### Misol: Oddiy Counter

```html
<!DOCTYPE html>
<html>
<body>
  <h1 id="counter">0</h1>
  <button onclick="increment()">+1</button>

  <script>
    // Ma'lumot (data)
    let count = 0
    
    // Funksiya
    function increment() {
      count = count + 1
      console.log('count:', count) // Console da 1, 2, 3... ko'rinadi
      
      // LEKIN! Ekranda hali ham 0 ko'rinadi! 😱
      // Chunki biz qo'lda yangilashimiz kerak:
      document.getElementById('counter').textContent = count
    }
  </script>
</body>
</html>
```

**Muammo:** Har safar `count` o'zgarganda, biz **qo'lda** DOM ni yangilashimiz kerak.

### Kattaroq Muammo

Agar `count` 10 ta joyda ko'rsatilsa:

```javascript
function increment() {
  count = count + 1
  
  // 10 ta joyni qo'lda yangilash kerak! 😰
  document.getElementById('counter1').textContent = count
  document.getElementById('counter2').textContent = count
  document.getElementById('counter3').textContent = count
  document.getElementById('header-count').textContent = count
  document.getElementById('sidebar-count').textContent = count
  document.getElementById('footer-count').textContent = count
  // ... va hokazo
}
```

Bu **dahshatli**! Agar bitta joyni unutsangiz - bug! Agar yangi joy qo'shsangiz - funksiyani o'zgartirish kerak!

---

## 🟢 3. Vue.js Yechimi - Reactivity

Vue.js bu muammoni **Reactivity System** bilan hal qiladi.

### Vue.js da Xuddi Shu Counter

```vue
<script setup>
import { ref } from 'vue'

// Ma'lumot (reactive)
const count = ref(0)

// Funksiya
function increment() {
  count.value = count.value + 1
  // TAMOM! Boshqa hech narsa kerak emas! 🎉
}
</script>

<template>
  <!-- 10 ta joy - hammasi AVTOMATIK yangilanadi! -->
  <h1>{{ count }}</h1>
  <p>Counter: {{ count }}</p>
  <div>Qiymat: {{ count }}</div>
  <span>{{ count }} marta bosildi</span>
  
  <button @click="increment">+1</button>
</template>
```

**Natija:** `count.value` o'zgarganda, **barcha** `{{ count }}` lar avtomatik yangilanadi!

### Bu Qanday Ishlaydi? (Sodda Tushuntirish)

```
1. Siz: count.value = 5 deb yozdingiz

2. Vue: "Oh! count o'zgardi!"

3. Vue: "count qayerlarda ishlatilgan? Template da 4 ta joyda"

4. Vue: "4 ta joyni yangilayman"

5. Ekran: Avtomatik yangilandi! ✨
```

Bu **sehrli** emas - bu Vue ning aqlli tizimi!

---

## 📦 4. ref() - Batafsil O'rganamiz

`ref()` - Vue.js ning eng asosiy reactivity funksiyasi.

### ref() Nima?

`ref` so'zi **reference** (havola) dan kelgan. U qiymatni **maxsus qutiga** o'rab oladi.

```javascript
import { ref } from 'vue'

// Oddiy qiymat
let oddiyCount = 0

// ref bilan o'ralgan qiymat
const reactiveCount = ref(0)
```

**Tasavvur qiling:**
- `oddiyCount` - bu oddiy qog'ozga yozilgan raqam
- `reactiveCount` - bu **aqlli quti** ichidagi raqam. Quti ichidagi raqam o'zgarganda, quti buni hammaga xabar beradi!

### ref() Sintaksisi

```javascript
import { ref } from 'vue'

// Turli xil qiymatlar bilan ref yaratish
const count = ref(0)              // number (raqam)
const name = ref('Ali')           // string (matn)
const isActive = ref(true)        // boolean (true/false)
const price = ref(99.99)          // float (o'nlik son)
const user = ref(null)            // null (hozircha bo'sh)
const items = ref([])             // array (ro'yxat)
const settings = ref({})          // object (obyekt)
```

### .value - Eng Muhim Qoida!

ref ichidagi qiymatga kirish uchun **DOIMO** `.value` ishlatamiz:

```javascript
const count = ref(0)

// ❌ XATO - bu ishlamaydi!
console.log(count)        // Proxy obyekti chiqadi, 0 emas!
count = 5                 // Bu ref ni o'zgartirmaydi!

// ✅ TO'G'RI - .value ishlatamiz
console.log(count.value)  // 0
count.value = 5           // Endi 5 bo'ldi
console.log(count.value)  // 5
```

### Nega .value Kerak?

**Texnik sabab:** JavaScript da primitive qiymatlar (number, string, boolean) **reference bo'yicha** emas, **qiymat bo'yicha** uzatiladi.

```javascript
// Oddiy JavaScript
let a = 5
let b = a    // b ga 5 QIYMATI nusxalanadi
b = 10       // b = 10, lekin a hali ham 5!
console.log(a) // 5 (o'zgarmadi)

// Vue ref bilan
const a = ref(5)
const b = a    // b ga ref HAVOLASI beriladi
b.value = 10   // a.value ham 10 bo'ladi!
console.log(a.value) // 10 (o'zgardi!)
```

### Template da .value KERAK EMAS!

Vue template ichida `.value` ni **avtomatik** ochadi:

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
const name = ref('Ali')
</script>

<template>
  <!-- Template da .value YOZMAYMIZ! -->
  <p>Count: {{ count }}</p>      <!-- ✅ To'g'ri -->
  <p>Name: {{ name }}</p>        <!-- ✅ To'g'ri -->
  
  <!-- Bu ham ishlaydi, lekin keraksiz -->
  <p>Count: {{ count.value }}</p> <!-- ⚠️ Ishlaydi, lekin ortiqcha -->
</template>
```

**Qoida:**
- JavaScript/TypeScript kodda: `.value` **KERAK**
- Template ichida: `.value` **KERAK EMAS**


### ref() bilan Funksiyalar Yozish

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)

// Oshirish
function increment() {
  count.value++  // count.value = count.value + 1 ning qisqasi
}

// Kamaytirish
function decrement() {
  count.value--
}

// Qayta o'rnatish
function reset() {
  count.value = 0
}

// Ma'lum qiymatga o'rnatish
function setTo(newValue) {
  count.value = newValue
}

// Ikki barobar oshirish
function double() {
  count.value = count.value * 2
}
</script>

<template>
  <div class="counter">
    <h1>{{ count }}</h1>
    
    <div class="buttons">
      <button @click="decrement">➖</button>
      <button @click="reset">🔄</button>
      <button @click="increment">➕</button>
    </div>
    
    <div class="extra">
      <button @click="setTo(100)">100 ga o'rnat</button>
      <button @click="double">2x</button>
    </div>
  </div>
</template>
```

### ref() bilan String (Matn)

```vue
<script setup>
import { ref } from 'vue'

const message = ref('Salom!')

// Matnni o'zgartirish
function changeMessage() {
  message.value = 'Yangi xabar!'
}

// Matn qo'shish
function addText() {
  message.value = message.value + ' Qo\'shimcha matn.'
}

// Katta harfga o'tkazish
function toUpperCase() {
  message.value = message.value.toUpperCase()
}

// Matnni tozalash
function clear() {
  message.value = ''
}
</script>

<template>
  <div>
    <p>Xabar: {{ message }}</p>
    <p>Uzunligi: {{ message.length }} ta belgi</p>
    
    <button @click="changeMessage">O'zgartir</button>
    <button @click="addText">Qo'sh</button>
    <button @click="toUpperCase">KATTA HARF</button>
    <button @click="clear">Tozala</button>
  </div>
</template>
```

### ref() bilan Boolean (true/false)

```vue
<script setup>
import { ref } from 'vue'

const isVisible = ref(true)
const isDarkMode = ref(false)
const isLoading = ref(false)

// Toggle (almashish)
function toggleVisibility() {
  isVisible.value = !isVisible.value
  // Agar true bo'lsa false bo'ladi
  // Agar false bo'lsa true bo'ladi
}

function toggleDarkMode() {
  isDarkMode.value = !isDarkMode.value
}

// Loading simulatsiya
async function loadData() {
  isLoading.value = true
  
  // 2 soniya kutish (API call simulatsiyasi)
  await new Promise(resolve => setTimeout(resolve, 2000))
  
  isLoading.value = false
}
</script>

<template>
  <div :class="{ 'dark-mode': isDarkMode }">
    <!-- Shartli ko'rsatish -->
    <div v-if="isVisible">
      Bu matn ko'rinadi
    </div>
    
    <button @click="toggleVisibility">
      {{ isVisible ? 'Yashir' : 'Ko\'rsat' }}
    </button>
    
    <button @click="toggleDarkMode">
      {{ isDarkMode ? '☀️ Light' : '🌙 Dark' }}
    </button>
    
    <button @click="loadData" :disabled="isLoading">
      {{ isLoading ? 'Yuklanmoqda...' : 'Ma\'lumot yuklash' }}
    </button>
  </div>
</template>
```

### ref() bilan Array (Ro'yxat)

Array bilan ishlash juda ko'p uchraydi. Keling batafsil ko'raylik:

```vue
<script setup>
import { ref } from 'vue'

// Bo'sh array bilan boshlash
const fruits = ref([])

// Yoki boshlang'ich qiymatlar bilan
const colors = ref(['qizil', 'yashil', 'ko\'k'])

// Yangi element qo'shish (oxiriga)
function addFruit(fruit) {
  fruits.value.push(fruit)
}

// Boshiga qo'shish
function addToStart(fruit) {
  fruits.value.unshift(fruit)
}

// Oxirgi elementni o'chirish
function removeLast() {
  fruits.value.pop()
}

// Birinchi elementni o'chirish
function removeFirst() {
  fruits.value.shift()
}

// Index bo'yicha o'chirish
function removeAt(index) {
  fruits.value.splice(index, 1)
}

// Qiymat bo'yicha o'chirish
function removeByValue(fruit) {
  const index = fruits.value.indexOf(fruit)
  if (index !== -1) {
    fruits.value.splice(index, 1)
  }
}

// Butun array ni almashtirish
function replaceAll(newFruits) {
  fruits.value = newFruits
}

// Array ni tozalash
function clearAll() {
  fruits.value = []
}

// Element borligini tekshirish
function hasFruit(fruit) {
  return fruits.value.includes(fruit)
}
</script>

<template>
  <div>
    <h2>Mevalar ({{ fruits.length }} ta)</h2>
    
    <!-- Ro'yxatni ko'rsatish -->
    <ul>
      <li v-for="(fruit, index) in fruits" :key="index">
        {{ index + 1 }}. {{ fruit }}
        <button @click="removeAt(index)">❌</button>
      </li>
    </ul>
    
    <!-- Bo'sh bo'lsa -->
    <p v-if="fruits.length === 0">Ro'yxat bo'sh</p>
    
    <!-- Qo'shish -->
    <button @click="addFruit('Olma')">🍎 Olma qo'sh</button>
    <button @click="addFruit('Banan')">🍌 Banan qo'sh</button>
    <button @click="clearAll">🗑️ Tozala</button>
  </div>
</template>
```

### ref() bilan Object (Obyekt)

```vue
<script setup>
import { ref } from 'vue'

// Obyekt bilan ref
const user = ref({
  name: 'Ali',
  age: 25,
  email: 'ali@example.com'
})

// Property ni o'zgartirish
function updateName(newName) {
  user.value.name = newName
}

function incrementAge() {
  user.value.age++
}

// Yangi property qo'shish
function addPhone(phone) {
  user.value.phone = phone
}

// Property ni o'chirish
function removeEmail() {
  delete user.value.email
}

// Butun obyektni almashtirish
function replaceUser(newUser) {
  user.value = newUser
}

// Obyektni tozalash
function clearUser() {
  user.value = {}
}
</script>

<template>
  <div>
    <h2>Foydalanuvchi</h2>
    
    <p><strong>Ism:</strong> {{ user.name }}</p>
    <p><strong>Yosh:</strong> {{ user.age }}</p>
    <p><strong>Email:</strong> {{ user.email || 'Kiritilmagan' }}</p>
    <p v-if="user.phone"><strong>Telefon:</strong> {{ user.phone }}</p>
    
    <button @click="incrementAge">Yosh +1</button>
    <button @click="addPhone('+998901234567')">Telefon qo'sh</button>
    <button @click="updateName('Vali')">Ismni Vali ga o'zgartir</button>
  </div>
</template>
```

### ref() bilan Nested (Ichma-ich) Obyektlar

```vue
<script setup>
import { ref } from 'vue'

const company = ref({
  name: 'TechCorp',
  address: {
    city: 'Toshkent',
    street: 'Amir Temur ko\'chasi',
    building: 15
  },
  employees: [
    { id: 1, name: 'Ali', role: 'Developer' },
    { id: 2, name: 'Vali', role: 'Designer' }
  ]
})

// Ichki property ni o'zgartirish
function updateCity(newCity) {
  company.value.address.city = newCity
}

// Ichki array ga qo'shish
function addEmployee(employee) {
  company.value.employees.push(employee)
}

// Ichki array dan o'chirish
function removeEmployee(id) {
  company.value.employees = company.value.employees.filter(
    emp => emp.id !== id
  )
}
</script>

<template>
  <div>
    <h2>{{ company.name }}</h2>
    
    <h3>Manzil:</h3>
    <p>{{ company.address.city }}, {{ company.address.street }}</p>
    
    <h3>Xodimlar ({{ company.employees.length }}):</h3>
    <ul>
      <li v-for="emp in company.employees" :key="emp.id">
        {{ emp.name }} - {{ emp.role }}
        <button @click="removeEmployee(emp.id)">O'chir</button>
      </li>
    </ul>
  </div>
</template>
```

---

## 🧊 5. reactive() - Batafsil O'rganamiz

`reactive()` - obyektlar uchun maxsus optimizatsiya qilingan reactivity funksiyasi.

### reactive() Nima?

`reactive()` obyektni **to'liq reactive** qiladi. `ref()` dan farqi - `.value` **kerak emas**!

```javascript
import { reactive } from 'vue'

const state = reactive({
  count: 0,
  name: 'Ali'
})

// .value KERAK EMAS!
console.log(state.count)  // 0
state.count = 5           // To'g'ridan-to'g'ri o'zgartiramiz
console.log(state.count)  // 5
```

### reactive() Sintaksisi

```vue
<script setup>
import { reactive } from 'vue'

// reactive obyekt yaratish
const state = reactive({
  count: 0,
  message: 'Salom',
  isActive: true
})

// O'zgartirish - .value kerak emas!
function increment() {
  state.count++
}

function updateMessage(newMessage) {
  state.message = newMessage
}

function toggle() {
  state.isActive = !state.isActive
}
</script>

<template>
  <div>
    <p>Count: {{ state.count }}</p>
    <p>Message: {{ state.message }}</p>
    <p>Active: {{ state.isActive }}</p>
    
    <button @click="increment">+1</button>
    <button @click="toggle">Toggle</button>
  </div>
</template>
```


### reactive() bilan Murakkab State

```vue
<script setup>
import { reactive } from 'vue'

// Katta state obyekti
const appState = reactive({
  // User ma'lumotlari
  user: {
    id: null,
    name: '',
    email: '',
    isLoggedIn: false
  },
  
  // UI holati
  ui: {
    theme: 'light',
    sidebarOpen: true,
    modalOpen: false,
    currentPage: 'home'
  },
  
  // Ma'lumotlar
  data: {
    posts: [],
    comments: [],
    isLoading: false,
    error: null
  }
})

// User bilan ishlash
function login(userData) {
  appState.user.id = userData.id
  appState.user.name = userData.name
  appState.user.email = userData.email
  appState.user.isLoggedIn = true
}

function logout() {
  appState.user.id = null
  appState.user.name = ''
  appState.user.email = ''
  appState.user.isLoggedIn = false
}

// UI bilan ishlash
function toggleTheme() {
  appState.ui.theme = appState.ui.theme === 'light' ? 'dark' : 'light'
}

function toggleSidebar() {
  appState.ui.sidebarOpen = !appState.ui.sidebarOpen
}

function openModal() {
  appState.ui.modalOpen = true
}

function closeModal() {
  appState.ui.modalOpen = false
}

// Data bilan ishlash
async function fetchPosts() {
  appState.data.isLoading = true
  appState.data.error = null
  
  try {
    const response = await fetch('/api/posts')
    appState.data.posts = await response.json()
  } catch (error) {
    appState.data.error = error.message
  } finally {
    appState.data.isLoading = false
  }
}
</script>

<template>
  <div :class="appState.ui.theme">
    <!-- Header -->
    <header>
      <button @click="toggleSidebar">☰</button>
      <span v-if="appState.user.isLoggedIn">
        Salom, {{ appState.user.name }}!
      </span>
      <button @click="toggleTheme">
        {{ appState.ui.theme === 'light' ? '🌙' : '☀️' }}
      </button>
    </header>
    
    <!-- Sidebar -->
    <aside v-if="appState.ui.sidebarOpen">
      Sidebar content
    </aside>
    
    <!-- Main content -->
    <main>
      <div v-if="appState.data.isLoading">Yuklanmoqda...</div>
      <div v-else-if="appState.data.error">Xato: {{ appState.data.error }}</div>
      <div v-else>
        <article v-for="post in appState.data.posts" :key="post.id">
          {{ post.title }}
        </article>
      </div>
    </main>
    
    <!-- Modal -->
    <div v-if="appState.ui.modalOpen" class="modal">
      <button @click="closeModal">✕</button>
      Modal content
    </div>
  </div>
</template>
```

### ⚠️ reactive() ning Muhim Cheklovlari

**1. Faqat obyektlar bilan ishlaydi:**

```javascript
import { reactive } from 'vue'

// ❌ XATO - primitive qiymatlar bilan ishlamaydi!
const count = reactive(0)        // ISHLAMAYDI!
const name = reactive('Ali')     // ISHLAMAYDI!
const isActive = reactive(true)  // ISHLAMAYDI!

// ✅ TO'G'RI - faqat obyekt yoki array
const state = reactive({ count: 0 })
const items = reactive([1, 2, 3])
```

**2. Butun obyektni almashtirish reactivity ni yo'qotadi:**

```javascript
import { reactive } from 'vue'

let state = reactive({ count: 0 })

// ❌ XATO - reactivity yo'qoladi!
state = { count: 5 }  // Endi state oddiy obyekt, reactive emas!

// ✅ TO'G'RI - property larni o'zgartiring
state.count = 5  // Bu ishlaydi!

// ✅ TO'G'RI - Object.assign ishlatish
Object.assign(state, { count: 5, name: 'Ali' })
```

**3. Destructuring reactivity ni yo'qotadi:**

```javascript
import { reactive } from 'vue'

const state = reactive({
  count: 0,
  name: 'Ali'
})

// ❌ XATO - destructuring reactivity ni yo'qotadi!
let { count, name } = state
count = 5  // Bu state.count ni O'ZGARTIRMAYDI!

// ✅ TO'G'RI - to'g'ridan-to'g'ri ishlatish
state.count = 5  // Bu ishlaydi!

// ✅ TO'G'RI - toRefs ishlatish (keyinroq o'rganamiz)
import { toRefs } from 'vue'
const { count, name } = toRefs(state)
count.value = 5  // Endi ishlaydi!
```

**4. Funksiyaga uzatishda ehtiyot bo'ling:**

```javascript
import { reactive } from 'vue'

const state = reactive({ count: 0 })

// ❌ XATO - primitive qiymat uzatiladi
function updateCount(count) {
  count = 5  // Bu state.count ni o'zgartirmaydi!
}
updateCount(state.count)

// ✅ TO'G'RI - butun obyektni uzating
function updateState(state) {
  state.count = 5  // Bu ishlaydi!
}
updateState(state)

// ✅ TO'G'RI - yoki ref ishlatish
import { ref } from 'vue'
const count = ref(0)

function updateRef(countRef) {
  countRef.value = 5  // Bu ishlaydi!
}
updateRef(count)
```

---

## ⚖️ 6. ref() vs reactive() - Qaysi Birini Tanlash?

### Qisqa Javob

**2024-2025 yillarda Vue community tavsiyasi:**

> **`ref()` ni default sifatida ishlating!**

### Batafsil Taqqoslash

| Xususiyat | ref() | reactive() |
|-----------|-------|------------|
| Primitive qiymatlar | ✅ Ha | ❌ Yo'q |
| Obyektlar | ✅ Ha | ✅ Ha |
| Arraylar | ✅ Ha | ✅ Ha |
| `.value` kerakmi? | Ha (JS da) | Yo'q |
| Butun qiymatni almashtirish | ✅ Oson | ❌ Muammo |
| Destructuring | ✅ Ishlaydi | ❌ Reactivity yo'qoladi |
| Composable dan qaytarish | ✅ Oson | ⚠️ Murakkab |
| TypeScript bilan | ✅ Yaxshi | ✅ Yaxshi |

### Qachon ref() Ishlating?

```javascript
import { ref } from 'vue'

// ✅ Primitive qiymatlar
const count = ref(0)
const name = ref('Ali')
const isLoading = ref(false)

// ✅ Butun obyektni almashtirish kerak bo'lganda
const user = ref(null)
// Keyinroq:
user.value = await fetchUser()  // Yangi obyekt

// ✅ Composable dan qaytarishda
function useCounter() {
  const count = ref(0)
  
  function increment() {
    count.value++
  }
  
  return { count, increment }  // ref qaytarish oson
}

// ✅ Array bilan ishlashda (ko'pincha)
const items = ref([])
items.value = await fetchItems()  // Butun array almashtirish
```

### Qachon reactive() Ishlating?

```javascript
import { reactive } from 'vue'

// ✅ Katta state obyektlari
const state = reactive({
  users: [],
  currentUser: null,
  isLoading: false,
  error: null,
  pagination: {
    page: 1,
    perPage: 10,
    total: 0
  }
})

// ✅ Form data
const form = reactive({
  name: '',
  email: '',
  password: '',
  confirmPassword: '',
  agreeToTerms: false
})

// ✅ Bir nechta bog'liq qiymatlar
const mouse = reactive({
  x: 0,
  y: 0
})

document.addEventListener('mousemove', (e) => {
  mouse.x = e.clientX
  mouse.y = e.clientY
})
```

### Aralash Ishlatish

Ko'pincha ikkalasini birga ishlatamiz:

```vue
<script setup>
import { ref, reactive } from 'vue'

// Oddiy qiymatlar uchun ref
const isLoading = ref(false)
const error = ref(null)

// Murakkab state uchun reactive
const form = reactive({
  name: '',
  email: '',
  message: ''
})

// Array uchun ref (butun array almashishi mumkin)
const messages = ref([])

async function submitForm() {
  isLoading.value = true
  error.value = null
  
  try {
    const response = await fetch('/api/contact', {
      method: 'POST',
      body: JSON.stringify(form)
    })
    
    const result = await response.json()
    messages.value = [...messages.value, result]
    
    // Form ni tozalash
    form.name = ''
    form.email = ''
    form.message = ''
  } catch (e) {
    error.value = e.message
  } finally {
    isLoading.value = false
  }
}
</script>
```


---

## 🔬 7. Reactivity Ichki Mexanizmi

Bu qism biroz murakkab, lekin tushunish juda foydali!

### JavaScript Proxy

Vue 3 **JavaScript Proxy** dan foydalanadi. Proxy - bu obyektga "qo'riqchi" qo'yish.

```javascript
// Oddiy obyekt
const original = { count: 0 }

// Proxy bilan o'ralgan obyekt
const proxy = new Proxy(original, {
  // Qiymat O'QILGANDA chaqiriladi
  get(target, key) {
    console.log(`"${key}" o'qildi`)
    return target[key]
  },
  
  // Qiymat YOZILGANDA chaqiriladi
  set(target, key, value) {
    console.log(`"${key}" o'zgartirildi: ${target[key]} -> ${value}`)
    target[key] = value
    return true
  }
})

// Ishlatish
proxy.count      // Console: "count" o'qildi
proxy.count = 5  // Console: "count" o'zgartirildi: 0 -> 5
```

### Vue Qanday Ishlaydi (Soddalashtirilgan)

```javascript
// Vue ichida taxminan shunday ishlaydi:

// 1. Dependency tracking (bog'liqliklarni kuzatish)
let activeEffect = null
const targetMap = new WeakMap()

function track(target, key) {
  if (activeEffect) {
    // Bu property qaysi effect ga bog'liqligini saqlash
    let depsMap = targetMap.get(target)
    if (!depsMap) {
      targetMap.set(target, (depsMap = new Map()))
    }
    let dep = depsMap.get(key)
    if (!dep) {
      depsMap.set(key, (dep = new Set()))
    }
    dep.add(activeEffect)
  }
}

// 2. Trigger (yangilashni boshlash)
function trigger(target, key) {
  const depsMap = targetMap.get(target)
  if (!depsMap) return
  
  const dep = depsMap.get(key)
  if (dep) {
    dep.forEach(effect => effect())  // Barcha bog'liq effect larni ishga tushirish
  }
}

// 3. Reactive funksiya
function reactive(obj) {
  return new Proxy(obj, {
    get(target, key) {
      track(target, key)  // Dependency ni qayd qilish
      return target[key]
    },
    set(target, key, value) {
      target[key] = value
      trigger(target, key)  // Yangilashni boshlash
      return true
    }
  })
}
```

### Amaliy Misol: Reactivity Qanday Ishlaydi

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)

// Bu funksiya "effect" deb ataladi
// Vue template ni render qilganda, bu effect ishga tushadi
// va count.value o'qiladi
// Vue eslab qoladi: "count o'zgarganda, template ni qayta render qilish kerak"

function increment() {
  count.value++
  // 1. count.value o'zgaradi
  // 2. Vue: "count o'zgardi!"
  // 3. Vue: "count qayerlarda ishlatilgan? Template da!"
  // 4. Vue: "Template ni qayta render qilaman"
  // 5. Ekran yangilanadi
}
</script>

<template>
  <!-- Vue bu template ni "effect" sifatida ishga tushiradi -->
  <!-- count.value o'qilganda, Vue dependency ni qayd qiladi -->
  <p>{{ count }}</p>
  <button @click="increment">+1</button>
</template>
```

### Reactivity Debugging

```vue
<script setup>
import { ref, watch, onRenderTracked, onRenderTriggered } from 'vue'

const count = ref(0)

// Qaysi dependency lar track qilinganini ko'rish
onRenderTracked((event) => {
  console.log('Tracked:', event)
  // { effect, target, type, key }
})

// Qaysi dependency trigger qilganini ko'rish
onRenderTriggered((event) => {
  console.log('Triggered:', event)
  // { effect, target, type, key, newValue, oldValue }
})
</script>
```

---

## ❌ 8. Xatolar va Ularning Yechimlari

### Xato 1: .value ni unutish

```javascript
import { ref } from 'vue'

const count = ref(0)

// ❌ XATO
count = 5
console.log(count)  // Proxy obyekti, 5 emas!

// ✅ TO'G'RI
count.value = 5
console.log(count.value)  // 5
```

### Xato 2: reactive ni qayta tayinlash

```javascript
import { reactive } from 'vue'

let state = reactive({ count: 0 })

// ❌ XATO - reactivity yo'qoladi!
state = { count: 5 }

// ✅ TO'G'RI
state.count = 5

// ✅ TO'G'RI - Object.assign
Object.assign(state, { count: 5 })
```

### Xato 3: reactive dan destructuring

```javascript
import { reactive } from 'vue'

const state = reactive({ count: 0, name: 'Ali' })

// ❌ XATO - reactivity yo'qoladi!
const { count } = state
count = 5  // state.count o'zgarmaydi!

// ✅ TO'G'RI - toRefs ishlatish
import { toRefs } from 'vue'
const { count } = toRefs(state)
count.value = 5  // Endi ishlaydi!
```

### Xato 4: Async funksiyada ref yo'qolishi

```javascript
import { ref } from 'vue'

const user = ref(null)

// ❌ XATO - async ichida ref yo'qolishi mumkin
async function fetchUser() {
  const response = await fetch('/api/user')
  const data = await response.json()
  
  // Bu vaqtda component unmount bo'lgan bo'lishi mumkin!
  user.value = data  // Xato berishi mumkin
}

// ✅ TO'G'RI - tekshirish qo'shish
import { ref, onUnmounted } from 'vue'

const user = ref(null)
let isMounted = true

onUnmounted(() => {
  isMounted = false
})

async function fetchUser() {
  const response = await fetch('/api/user')
  const data = await response.json()
  
  if (isMounted) {
    user.value = data
  }
}
```

### Xato 5: Template da .value ishlatish

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <!-- ❌ XATO - template da .value kerak emas -->
  <p>{{ count.value }}</p>
  
  <!-- ✅ TO'G'RI -->
  <p>{{ count }}</p>
</template>
```

### Xato 6: reactive ichida ref

```javascript
import { ref, reactive } from 'vue'

const count = ref(0)

// reactive ichida ref avtomatik "unwrap" bo'ladi
const state = reactive({
  count: count  // ref
})

// Template da:
// {{ state.count }} - .value kerak emas, avtomatik unwrap

// JavaScript da:
console.log(state.count)  // 0 (avtomatik unwrap)
state.count = 5           // count.value ham 5 bo'ladi
```

---

## 📝 9. Amaliy Mashqlar

### Mashq 1: Oddiy Counter (Oson)

**Vazifa:** Counter yarating:
- Boshlang'ich qiymat: 0
- "+1" tugmasi - 1 ga oshiradi
- "-1" tugmasi - 1 ga kamaytiradi
- "Reset" tugmasi - 0 ga qaytaradi
- Qiymat manfiy bo'lmasligi kerak

```vue
<script setup>
import { ref } from 'vue'

// TODO: Kodingizni yozing
</script>

<template>
  <!-- TODO: Template yarating -->
</template>
```

<details>
<summary>📖 Yechimni ko'rish</summary>

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)

function increment() {
  count.value++
}

function decrement() {
  // Manfiy bo'lmasligi uchun tekshirish
  if (count.value > 0) {
    count.value--
  }
}

function reset() {
  count.value = 0
}
</script>

<template>
  <div class="counter">
    <h1>{{ count }}</h1>
    
    <div class="buttons">
      <button @click="decrement" :disabled="count === 0">-1</button>
      <button @click="reset">Reset</button>
      <button @click="increment">+1</button>
    </div>
  </div>
</template>

<style scoped>
.counter {
  text-align: center;
  padding: 20px;
}

.buttons {
  display: flex;
  gap: 10px;
  justify-content: center;
}

button {
  padding: 10px 20px;
  font-size: 18px;
  cursor: pointer;
  border: none;
  border-radius: 5px;
  background: #3498db;
  color: white;
}

button:hover {
  background: #2980b9;
}

button:disabled {
  background: #bdc3c7;
  cursor: not-allowed;
}
</style>
```

</details>

### Mashq 2: User Profile (O'rta)

**Vazifa:** User profile yarating:
- Ism, email, yosh ko'rsatilsin
- Har bir maydonni tahrirlash mumkin bo'lsin
- "Saqlash" tugmasi bosilganda console ga chiqsin

```vue
<script setup>
import { reactive } from 'vue'

// TODO: Kodingizni yozing
</script>

<template>
  <!-- TODO: Template yarating -->
</template>
```

<details>
<summary>📖 Yechimni ko'rish</summary>

```vue
<script setup>
import { reactive, ref } from 'vue'

const user = reactive({
  name: 'Ali Valiyev',
  email: 'ali@example.com',
  age: 25
})

const isEditing = ref(false)

// Tahrirlash uchun vaqtinchalik nusxa
const editForm = reactive({
  name: '',
  email: '',
  age: 0
})

function startEdit() {
  // Joriy qiymatlarni nusxalash
  editForm.name = user.name
  editForm.email = user.email
  editForm.age = user.age
  isEditing.value = true
}

function cancelEdit() {
  isEditing.value = false
}

function saveChanges() {
  // O'zgarishlarni saqlash
  user.name = editForm.name
  user.email = editForm.email
  user.age = editForm.age
  
  console.log('Saqlandi:', { ...user })
  isEditing.value = false
}
</script>

<template>
  <div class="profile">
    <h2>👤 User Profile</h2>
    
    <!-- Ko'rish rejimi -->
    <div v-if="!isEditing" class="view-mode">
      <p><strong>Ism:</strong> {{ user.name }}</p>
      <p><strong>Email:</strong> {{ user.email }}</p>
      <p><strong>Yosh:</strong> {{ user.age }}</p>
      
      <button @click="startEdit">✏️ Tahrirlash</button>
    </div>
    
    <!-- Tahrirlash rejimi -->
    <div v-else class="edit-mode">
      <div class="field">
        <label>Ism:</label>
        <input v-model="editForm.name" type="text">
      </div>
      
      <div class="field">
        <label>Email:</label>
        <input v-model="editForm.email" type="email">
      </div>
      
      <div class="field">
        <label>Yosh:</label>
        <input v-model.number="editForm.age" type="number">
      </div>
      
      <div class="buttons">
        <button @click="cancelEdit" class="cancel">Bekor qilish</button>
        <button @click="saveChanges" class="save">💾 Saqlash</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.profile {
  max-width: 400px;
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
  font-weight: bold;
}

.field input {
  width: 100%;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 5px;
}

.buttons {
  display: flex;
  gap: 10px;
}

button {
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

.save {
  background: #27ae60;
  color: white;
}

.cancel {
  background: #e74c3c;
  color: white;
}
</style>
```

</details>

### Mashq 3: Shopping List (Qiyin)

**Vazifa:** Shopping list yarating:
- Yangi mahsulot qo'shish
- Mahsulotni o'chirish
- Mahsulotni "sotib olingan" deb belgilash
- Jami va sotib olinganlar sonini ko'rsatish
- LocalStorage ga saqlash

```vue
<script setup>
import { ref, watch } from 'vue'

// TODO: Kodingizni yozing
</script>

<template>
  <!-- TODO: Template yarating -->
</template>
```

<details>
<summary>📖 Yechimni ko'rish</summary>

```vue
<script setup>
import { ref, watch, onMounted } from 'vue'

// LocalStorage dan o'qish
const savedItems = localStorage.getItem('shopping-list')
const items = ref(savedItems ? JSON.parse(savedItems) : [])

const newItemName = ref('')

// LocalStorage ga saqlash
watch(items, (newItems) => {
  localStorage.setItem('shopping-list', JSON.stringify(newItems))
}, { deep: true })

// Yangi mahsulot qo'shish
function addItem() {
  const name = newItemName.value.trim()
  if (!name) return
  
  items.value.push({
    id: Date.now(),
    name: name,
    bought: false
  })
  
  newItemName.value = ''
}

// Mahsulotni o'chirish
function removeItem(id) {
  items.value = items.value.filter(item => item.id !== id)
}

// Sotib olingan deb belgilash
function toggleBought(id) {
  const item = items.value.find(item => item.id === id)
  if (item) {
    item.bought = !item.bought
  }
}

// Hammasini tozalash
function clearAll() {
  items.value = []
}

// Statistika
function getStats() {
  const total = items.value.length
  const bought = items.value.filter(item => item.bought).length
  const remaining = total - bought
  return { total, bought, remaining }
}
</script>

<template>
  <div class="shopping-list">
    <h2>🛒 Shopping List</h2>
    
    <!-- Statistika -->
    <div class="stats">
      <span>Jami: {{ getStats().total }}</span>
      <span>Sotib olingan: {{ getStats().bought }}</span>
      <span>Qolgan: {{ getStats().remaining }}</span>
    </div>
    
    <!-- Qo'shish formasi -->
    <div class="add-form">
      <input 
        v-model="newItemName"
        @keyup.enter="addItem"
        placeholder="Mahsulot nomi..."
        type="text"
      >
      <button @click="addItem">➕ Qo'shish</button>
    </div>
    
    <!-- Ro'yxat -->
    <ul class="items">
      <li 
        v-for="item in items" 
        :key="item.id"
        :class="{ bought: item.bought }"
      >
        <input 
          type="checkbox"
          :checked="item.bought"
          @change="toggleBought(item.id)"
        >
        <span class="name">{{ item.name }}</span>
        <button @click="removeItem(item.id)" class="delete">🗑️</button>
      </li>
    </ul>
    
    <!-- Bo'sh holat -->
    <p v-if="items.length === 0" class="empty">
      Ro'yxat bo'sh. Mahsulot qo'shing!
    </p>
    
    <!-- Tozalash -->
    <button 
      v-if="items.length > 0" 
      @click="clearAll"
      class="clear-all"
    >
      🗑️ Hammasini o'chirish
    </button>
  </div>
</template>

<style scoped>
.shopping-list {
  max-width: 500px;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.stats {
  display: flex;
  gap: 20px;
  margin-bottom: 20px;
  padding: 10px;
  background: #f0f0f0;
  border-radius: 5px;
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
  cursor: pointer;
}

.items {
  list-style: none;
  padding: 0;
}

.items li {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px;
  border-bottom: 1px solid #eee;
}

.items li.bought .name {
  text-decoration: line-through;
  color: #999;
}

.items li .name {
  flex: 1;
}

.items li .delete {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 18px;
}

.empty {
  text-align: center;
  color: #999;
  padding: 20px;
}

.clear-all {
  width: 100%;
  padding: 10px;
  background: #e74c3c;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  margin-top: 20px;
}
</style>
```

</details>

---

## 📊 10. Xulosa

### Asosiy Tushunchalar

1. **Reactivity** - ma'lumot o'zgarganda UI avtomatik yangilanishi
2. **ref()** - har qanday qiymat uchun, `.value` bilan ishlatiladi
3. **reactive()** - faqat obyektlar uchun, `.value` kerak emas
4. **Template** da `.value` yozish shart emas

### Qoidalar

| Vaziyat | Tavsiya |
|---------|---------|
| Primitive qiymat (number, string, boolean) | `ref()` |
| Oddiy obyekt | `ref()` yoki `reactive()` |
| Katta state obyekti | `reactive()` |
| Array (butun almashtirish kerak) | `ref()` |
| Composable dan qaytarish | `ref()` |
| Default tanlash | `ref()` |

### Eslab Qoling

```javascript
// ref - .value bilan
const count = ref(0)
count.value = 5

// reactive - to'g'ridan-to'g'ri
const state = reactive({ count: 0 })
state.count = 5

// Template da - ikkalasi ham .value siz
// {{ count }} va {{ state.count }}
```

---

## 🔗 Keyingi Mavzu

[02-Kun: Computed va Watch →](./02-computed-watch.md)

---

## 📚 Qo'shimcha Resurslar

- [Vue.js Official - Reactivity Fundamentals](https://vuejs.org/guide/essentials/reactivity-fundamentals.html)
- [Vue.js Official - Reactivity in Depth](https://vuejs.org/guide/extras/reactivity-in-depth.html)
- [Vue.js Official - ref vs reactive](https://vuejs.org/guide/essentials/reactivity-fundamentals.html#ref-vs-reactive)
