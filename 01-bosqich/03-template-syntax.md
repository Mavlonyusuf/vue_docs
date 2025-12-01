# 📘 3-Kun: Template Syntax va Rendering

> **Maqsad:** Vue.js template sintaksisini noldan to'liq o'rganish - interpolation, directives, va rendering
> **Vaqt:** 2-3 soat
> **Darajasi:** Boshlang'ich

---

## 📋 Mundarija

1. [Template Nima?](#-1-template-nima)
2. [Text Interpolation - {{ }}](#-2-text-interpolation)
3. [Attribute Binding - v-bind](#-3-attribute-binding---v-bind)
4. [Conditional Rendering - v-if, v-show](#-4-conditional-rendering)
5. [List Rendering - v-for](#-5-list-rendering---v-for)
6. [v-if vs v-show](#-6-v-if-vs-v-show)
7. [v-for bilan v-if](#-7-v-for-bilan-v-if)
8. [Xatolar va Yechimlar](#-8-xatolar-va-yechimlar)
9. [Amaliy Mashqlar](#-9-amaliy-mashqlar)
10. [Xulosa](#-10-xulosa)

---

## 🎯 1. Template Nima?

### Hayotiy Misol

Tasavvur qiling, siz **shablon** (template) bilan xat yozmoqchisiz:

```
Hurmatli [ISM],

Sizning buyurtmangiz #[BUYURTMA_RAQAMI] qabul qilindi.
Jami summa: [SUMMA] so'm.

Hurmat bilan,
[KOMPANIYA]
```

Bu shablonda `[ISM]`, `[BUYURTMA_RAQAMI]`, `[SUMMA]`, `[KOMPANIYA]` - bu **placeholder** lar. Ular haqiqiy ma'lumotlar bilan almashtiriladi.

Vue.js template ham xuddi shunday ishlaydi!

### Vue Template

```vue
<template>
  <div>
    <h1>Hurmatli {{ userName }},</h1>
    <p>Sizning buyurtmangiz #{{ orderId }} qabul qilindi.</p>
    <p>Jami summa: {{ totalAmount }} so'm.</p>
    <p>Hurmat bilan, {{ companyName }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const userName = ref('Ali')
const orderId = ref(12345)
const totalAmount = ref(150000)
const companyName = ref('TechShop')
</script>
```

**Natija:**
```
Hurmatli Ali,
Sizning buyurtmangiz #12345 qabul qilindi.
Jami summa: 150000 so'm.
Hurmat bilan, TechShop
```

### Template Qanday Ishlaydi?

```
┌─────────────────────────────────────────────────────────────┐
│                      VUE TEMPLATE                           │
│                                                             │
│   <template>                                                │
│     <h1>{{ message }}</h1>     ←── Vue template             │
│   </template>                                               │
│                                                             │
│                         ↓                                   │
│                                                             │
│                   VUE COMPILER                              │
│                                                             │
│                         ↓                                   │
│                                                             │
│              RENDER FUNCTION                                │
│   function render() {                                       │
│     return h('h1', message.value)                           │
│   }                                                         │
│                                                             │
│                         ↓                                   │
│                                                             │
│                   VIRTUAL DOM                               │
│                                                             │
│                         ↓                                   │
│                                                             │
│                    REAL DOM                                 │
│   <h1>Salom Dunyo!</h1>        ←── Browser da ko'rinadi     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📝 2. Text Interpolation

### Mustache Syntax - {{ }}

**Mustache** (mo'ylov) - `{{ }}` belgisi. U reactive qiymatlarni matn sifatida ko'rsatadi.

```vue
<script setup>
import { ref, reactive } from 'vue'

// Turli xil qiymatlar
const message = ref('Salom Dunyo!')
const count = ref(42)
const price = ref(99.99)
const isActive = ref(true)
const user = reactive({
  name: 'Ali',
  age: 25
})
const items = ref(['olma', 'banan', 'uzum'])
</script>

<template>
  <div>
    <!-- String -->
    <p>Xabar: {{ message }}</p>
    
    <!-- Number -->
    <p>Son: {{ count }}</p>
    <p>Narx: {{ price }}</p>
    
    <!-- Boolean -->
    <p>Faol: {{ isActive }}</p>
    
    <!-- Object property -->
    <p>Ism: {{ user.name }}</p>
    <p>Yosh: {{ user.age }}</p>
    
    <!-- Array -->
    <p>Birinchi: {{ items[0] }}</p>
    <p>Uzunlik: {{ items.length }}</p>
  </div>
</template>
```

### JavaScript Expressions

`{{ }}` ichida **JavaScript expression** yozish mumkin:

```vue
<script setup>
import { ref } from 'vue'

const count = ref(10)
const firstName = ref('Ali')
const lastName = ref('Valiyev')
const price = ref(100)
const quantity = ref(3)
const isLoggedIn = ref(true)
const score = ref(85)
</script>

<template>
  <div>
    <!-- Matematik amallar -->
    <p>Ikki barobar: {{ count * 2 }}</p>
    <p>Qo'shish: {{ count + 5 }}</p>
    <p>Jami: {{ price * quantity }}</p>
    
    <!-- String amallar -->
    <p>To'liq ism: {{ firstName + ' ' + lastName }}</p>
    <p>Template literal: {{ `${firstName} ${lastName}` }}</p>
    <p>Katta harf: {{ firstName.toUpperCase() }}</p>
    
    <!-- Ternary operator -->
    <p>Status: {{ isLoggedIn ? 'Kirgan' : 'Kirmagan' }}</p>
    <p>Baho: {{ score >= 60 ? 'O\'tdi' : 'Yiqildi' }}</p>
    
    <!-- Method chaqirish -->
    <p>Teskari: {{ firstName.split('').reverse().join('') }}</p>
    
    <!-- Math funksiyalar -->
    <p>Yaxlitlash: {{ Math.round(price * 1.12) }}</p>
    <p>Maksimum: {{ Math.max(10, 20, 5) }}</p>
  </div>
</template>
```

### ⚠️ Nima MUMKIN EMAS?

```vue
<template>
  <!-- ❌ XATO - Statement (bayonot) ishlamaydi -->
  <p>{{ let x = 5 }}</p>
  <p>{{ if (true) { return 'ha' } }}</p>
  <p>{{ for (let i = 0; i < 5; i++) {} }}</p>
  
  <!-- ❌ XATO - Bir nechta expression -->
  <p>{{ count++; message }}</p>
  
  <!-- ✅ TO'G'RI - Faqat bitta expression -->
  <p>{{ count + 1 }}</p>
  <p>{{ isActive ? 'Ha' : 'Yo\'q' }}</p>
</template>
```

**Qoida:** `{{ }}` ichida faqat **bitta expression** bo'lishi kerak. U **qiymat qaytarishi** kerak.

### v-text va v-html

#### v-text - Matn sifatida

```vue
<script setup>
import { ref } from 'vue'

const message = ref('Salom Dunyo!')
</script>

<template>
  <!-- Ikkalasi bir xil -->
  <p>{{ message }}</p>
  <p v-text="message"></p>
</template>
```

#### v-html - HTML sifatida

```vue
<script setup>
import { ref } from 'vue'

const rawHtml = ref('<strong style="color: red;">Qizil va qalin</strong>')
const userInput = ref('<script>alert("Xaker!")</script>')
</script>

<template>
  <!-- v-html - HTML sifatida render qiladi -->
  <p v-html="rawHtml"></p>
  <!-- Natija: Qizil va qalin (qizil rangda, qalin) -->
  
  <!-- ⚠️ XAVFLI! Foydalanuvchi kiritgan ma'lumotda ishlatmang! -->
  <p v-html="userInput"></p>
  <!-- XSS hujumiga olib kelishi mumkin! -->
</template>
```

**⚠️ OGOHLANTIRISH:** `v-html` ni faqat **ishonchli** ma'lumotlar bilan ishlating! Foydalanuvchi kiritgan ma'lumotda **HECH QACHON** ishlatmang - bu **XSS** (Cross-Site Scripting) hujumiga olib keladi!

---

## 🔗 3. Attribute Binding - v-bind

HTML attribute larini reactive qiymatlar bilan bog'lash uchun `v-bind` ishlatiladi.

### Asosiy Sintaksis

```vue
<script setup>
import { ref } from 'vue'

const imageUrl = ref('https://example.com/image.jpg')
const linkUrl = ref('https://vuejs.org')
const inputId = ref('my-input')
</script>

<template>
  <!-- To'liq sintaksis -->
  <img v-bind:src="imageUrl">
  <a v-bind:href="linkUrl">Vue.js</a>
  <input v-bind:id="inputId">
  
  <!-- Qisqa sintaksis (: bilan) - TAVSIYA ETILADI -->
  <img :src="imageUrl">
  <a :href="linkUrl">Vue.js</a>
  <input :id="inputId">
</template>
```

### Turli Attribute lar

```vue
<script setup>
import { ref } from 'vue'

// Rasmlar
const imageSrc = ref('/images/logo.png')
const imageAlt = ref('Kompaniya logosi')

// Havolalar
const websiteUrl = ref('https://example.com')
const isExternal = ref(true)

// Form elementlari
const inputType = ref('password')
const inputPlaceholder = ref('Parolingizni kiriting')
const isDisabled = ref(false)
const isRequired = ref(true)

// Stillar
const buttonClass = ref('btn-primary')
const customStyle = ref('color: red; font-size: 20px')
</script>

<template>
  <!-- Rasm -->
  <img 
    :src="imageSrc" 
    :alt="imageAlt"
    :width="200"
  >
  
  <!-- Havola -->
  <a 
    :href="websiteUrl"
    :target="isExternal ? '_blank' : '_self'"
  >
    Saytga o'tish
  </a>
  
  <!-- Input -->
  <input 
    :type="inputType"
    :placeholder="inputPlaceholder"
    :disabled="isDisabled"
    :required="isRequired"
  >
  
  <!-- Button -->
  <button 
    :class="buttonClass"
    :style="customStyle"
  >
    Tugma
  </button>
</template>
```


### Boolean Attributes

Ba'zi attribute lar **boolean** - ular mavjud yoki mavjud emas:

```vue
<script setup>
import { ref } from 'vue'

const isDisabled = ref(true)
const isChecked = ref(false)
const isReadonly = ref(true)
const isHidden = ref(false)
</script>

<template>
  <!-- disabled attribute -->
  <!-- isDisabled = true -> <button disabled> -->
  <!-- isDisabled = false -> <button> (attribute yo'q) -->
  <button :disabled="isDisabled">Tugma</button>
  
  <!-- checked attribute -->
  <input type="checkbox" :checked="isChecked">
  
  <!-- readonly attribute -->
  <input :readonly="isReadonly" value="O'zgartirib bo'lmaydi">
  
  <!-- hidden attribute -->
  <div :hidden="isHidden">Bu yashirin bo'lishi mumkin</div>
</template>
```

### Class Binding

Class binding - eng ko'p ishlatiladigan binding turlaridan biri.

#### Object Syntax

```vue
<script setup>
import { ref } from 'vue'

const isActive = ref(true)
const hasError = ref(false)
const isLoading = ref(true)
</script>

<template>
  <!-- Object syntax -->
  <div :class="{ active: isActive, error: hasError }">
    <!-- isActive = true -> class="active" -->
    <!-- hasError = true -> class="active error" -->
  </div>
  
  <!-- Statik class bilan birga -->
  <div class="base-class" :class="{ active: isActive }">
    <!-- class="base-class active" -->
  </div>
  
  <!-- Ko'p shartlar -->
  <button :class="{
    'btn': true,
    'btn-primary': !hasError,
    'btn-danger': hasError,
    'btn-loading': isLoading,
    'btn-disabled': isLoading
  }">
    {{ isLoading ? 'Yuklanmoqda...' : 'Yuborish' }}
  </button>
</template>

<style>
.active { color: green; }
.error { color: red; }
.btn { padding: 10px 20px; }
.btn-primary { background: blue; }
.btn-danger { background: red; }
.btn-loading { opacity: 0.7; }
.btn-disabled { cursor: not-allowed; }
</style>
```

#### Array Syntax

```vue
<script setup>
import { ref, computed } from 'vue'

const baseClass = ref('card')
const sizeClass = ref('card-large')
const isHighlighted = ref(true)

// Computed bilan
const cardClasses = computed(() => {
  return [
    'card',
    sizeClass.value,
    { 'card-highlighted': isHighlighted.value }
  ]
})
</script>

<template>
  <!-- Array syntax -->
  <div :class="[baseClass, sizeClass]">
    <!-- class="card card-large" -->
  </div>
  
  <!-- Array ichida object -->
  <div :class="[baseClass, { highlighted: isHighlighted }]">
    <!-- class="card highlighted" -->
  </div>
  
  <!-- Computed bilan -->
  <div :class="cardClasses">
    Card content
  </div>
</template>
```

### Style Binding

Inline style larni binding qilish.

#### Object Syntax

```vue
<script setup>
import { ref, reactive, computed } from 'vue'

const textColor = ref('red')
const fontSize = ref(20)
const bgColor = ref('#f0f0f0')

// Reactive object
const boxStyle = reactive({
  width: '200px',
  height: '100px',
  backgroundColor: '#3498db',
  borderRadius: '10px'
})

// Computed style
const dynamicStyle = computed(() => ({
  color: textColor.value,
  fontSize: fontSize.value + 'px',
  backgroundColor: bgColor.value,
  padding: '20px'
}))
</script>

<template>
  <!-- Object syntax -->
  <p :style="{ color: textColor, fontSize: fontSize + 'px' }">
    Rangli matn
  </p>
  
  <!-- camelCase yoki kebab-case -->
  <div :style="{ backgroundColor: bgColor }">camelCase</div>
  <div :style="{ 'background-color': bgColor }">kebab-case</div>
  
  <!-- Reactive object -->
  <div :style="boxStyle">Box</div>
  
  <!-- Computed -->
  <div :style="dynamicStyle">Dynamic style</div>
</template>
```

#### Array Syntax

```vue
<script setup>
import { ref } from 'vue'

const baseStyle = ref({
  color: 'white',
  padding: '10px'
})

const bgStyle = ref({
  backgroundColor: '#3498db'
})

const borderStyle = ref({
  border: '2px solid #2980b9',
  borderRadius: '5px'
})
</script>

<template>
  <!-- Ko'p style obyektlarini birlashtirish -->
  <div :style="[baseStyle, bgStyle, borderStyle]">
    Birlashtirilgan stillar
  </div>
</template>
```

### Multiple Attributes Binding

Bir vaqtda ko'p attribute larni binding qilish:

```vue
<script setup>
import { ref } from 'vue'

const inputAttrs = ref({
  id: 'my-input',
  type: 'text',
  placeholder: 'Yozing...',
  class: 'form-input',
  disabled: false
})

const linkAttrs = ref({
  href: 'https://vuejs.org',
  target: '_blank',
  rel: 'noopener noreferrer'
})
</script>

<template>
  <!-- v-bind obyekt bilan (attribute siz) -->
  <input v-bind="inputAttrs">
  
  <!-- Qisqa sintaksis yo'q, faqat v-bind -->
  <a v-bind="linkAttrs">Vue.js</a>
  
  <!-- Qo'shimcha attribute lar bilan -->
  <input v-bind="inputAttrs" :value="'Qiymat'" @input="handleInput">
</template>
```

---

## 🔀 4. Conditional Rendering

Shartli ravishda elementlarni ko'rsatish yoki yashirish.

### v-if, v-else-if, v-else

```vue
<script setup>
import { ref } from 'vue'

const score = ref(75)
const isLoggedIn = ref(true)
const userRole = ref('admin') // 'admin', 'user', 'guest'
</script>

<template>
  <!-- Oddiy v-if -->
  <div v-if="isLoggedIn">
    Xush kelibsiz!
  </div>
  
  <!-- v-if / v-else -->
  <div v-if="isLoggedIn">
    Xush kelibsiz!
  </div>
  <div v-else>
    Iltimos, tizimga kiring.
  </div>
  
  <!-- v-if / v-else-if / v-else -->
  <div v-if="score >= 90">
    🏆 A'lo! ({{ score }})
  </div>
  <div v-else-if="score >= 70">
    👍 Yaxshi! ({{ score }})
  </div>
  <div v-else-if="score >= 50">
    😐 Qoniqarli ({{ score }})
  </div>
  <div v-else>
    😢 Yiqildi ({{ score }})
  </div>
  
  <!-- Role asosida -->
  <nav v-if="userRole === 'admin'">
    Admin Panel
  </nav>
  <nav v-else-if="userRole === 'user'">
    User Dashboard
  </nav>
  <nav v-else>
    Guest View
  </nav>
</template>
```

### template bilan v-if

Bir nechta elementni shartli ko'rsatish uchun `<template>` ishlatiladi:

```vue
<script setup>
import { ref } from 'vue'

const showDetails = ref(true)
</script>

<template>
  <div>
    <h1>Mahsulot</h1>
    
    <!-- template - DOM ga render qilinmaydi -->
    <template v-if="showDetails">
      <p>Narx: 100,000 so'm</p>
      <p>Rang: Qora</p>
      <p>Hajmi: XL</p>
      <button>Sotib olish</button>
    </template>
    
    <button @click="showDetails = !showDetails">
      {{ showDetails ? 'Yashirish' : 'Ko\'rsatish' }}
    </button>
  </div>
</template>
```

### v-show

`v-show` - element **doimo** DOM da bo'ladi, faqat `display: none` bilan yashiriladi.

```vue
<script setup>
import { ref } from 'vue'

const isVisible = ref(true)
</script>

<template>
  <!-- v-show - CSS bilan yashiradi -->
  <div v-show="isVisible">
    Bu element doimo DOM da, faqat display: none bo'ladi
  </div>
  
  <button @click="isVisible = !isVisible">
    Toggle
  </button>
</template>
```

---

## 📋 5. List Rendering - v-for

Ro'yxatlarni render qilish uchun `v-for` ishlatiladi.

### Array bilan v-for

```vue
<script setup>
import { ref } from 'vue'

const fruits = ref(['Olma', 'Banan', 'Uzum', 'Anor'])
const numbers = ref([1, 2, 3, 4, 5])
</script>

<template>
  <!-- Oddiy array -->
  <ul>
    <li v-for="fruit in fruits">
      {{ fruit }}
    </li>
  </ul>
  
  <!-- Index bilan -->
  <ul>
    <li v-for="(fruit, index) in fruits">
      {{ index + 1 }}. {{ fruit }}
    </li>
  </ul>
  
  <!-- Raqamlar -->
  <span v-for="n in numbers" :key="n">
    {{ n }}
  </span>
</template>
```

### :key Attribute - MUHIM!

`:key` - Vue ga har bir elementni **aniqlash** uchun kerak. Bu **MAJBURIY**!

```vue
<script setup>
import { ref } from 'vue'

const todos = ref([
  { id: 1, text: 'Vue o\'rganish' },
  { id: 2, text: 'Loyiha qilish' },
  { id: 3, text: 'Deploy qilish' }
])
</script>

<template>
  <!-- ❌ XATO - key yo'q -->
  <li v-for="todo in todos">
    {{ todo.text }}
  </li>
  
  <!-- ✅ TO'G'RI - unique key bilan -->
  <li v-for="todo in todos" :key="todo.id">
    {{ todo.text }}
  </li>
  
  <!-- ⚠️ index ni key sifatida ishlatmang (agar ro'yxat o'zgarsa) -->
  <li v-for="(todo, index) in todos" :key="index">
    <!-- Bu muammolarga olib kelishi mumkin! -->
  </li>
</template>
```

**Nega :key kerak?**

```
:key yo'q bo'lsa:
┌─────────────────────────────────────┐
│ Oldingi:  [A] [B] [C]               │
│ Yangi:    [A] [X] [B] [C]           │
│                                     │
│ Vue: "Hmm, B ni X ga o'zgartiraman, │
│       C ni B ga, yangi C qo'shaman" │
│ = 3 ta DOM operatsiya (sekin!)      │
└─────────────────────────────────────┘

:key bilan:
┌─────────────────────────────────────┐
│ Oldingi:  [A:1] [B:2] [C:3]         │
│ Yangi:    [A:1] [X:4] [B:2] [C:3]   │
│                                     │
│ Vue: "A, B, C o'z joyida, faqat     │
│       X ni qo'shaman"               │
│ = 1 ta DOM operatsiya (tez!)        │
└─────────────────────────────────────┘
```

### Object bilan v-for

```vue
<script setup>
import { reactive } from 'vue'

const user = reactive({
  name: 'Ali',
  age: 25,
  email: 'ali@example.com',
  city: 'Toshkent'
})
</script>

<template>
  <!-- Faqat qiymat -->
  <ul>
    <li v-for="value in user">
      {{ value }}
    </li>
  </ul>
  
  <!-- Qiymat va kalit -->
  <ul>
    <li v-for="(value, key) in user">
      {{ key }}: {{ value }}
    </li>
  </ul>
  
  <!-- Qiymat, kalit va index -->
  <ul>
    <li v-for="(value, key, index) in user">
      {{ index }}. {{ key }}: {{ value }}
    </li>
  </ul>
</template>
```

### Murakkab Array (Objects Array)

```vue
<script setup>
import { ref } from 'vue'

const products = ref([
  { id: 1, name: 'Laptop', price: 12000000, inStock: true },
  { id: 2, name: 'Telefon', price: 8000000, inStock: true },
  { id: 3, name: 'Planshet', price: 5000000, inStock: false },
  { id: 4, name: 'Monitor', price: 3000000, inStock: true }
])

function removeProduct(id) {
  products.value = products.value.filter(p => p.id !== id)
}

function toggleStock(id) {
  const product = products.value.find(p => p.id === id)
  if (product) {
    product.inStock = !product.inStock
  }
}
</script>

<template>
  <div class="products">
    <h2>Mahsulotlar</h2>
    
    <div 
      v-for="product in products" 
      :key="product.id"
      class="product-card"
      :class="{ 'out-of-stock': !product.inStock }"
    >
      <h3>{{ product.name }}</h3>
      <p>Narx: {{ product.price.toLocaleString() }} so'm</p>
      <p>
        Status: 
        <span :class="product.inStock ? 'in-stock' : 'no-stock'">
          {{ product.inStock ? '✅ Mavjud' : '❌ Tugagan' }}
        </span>
      </p>
      
      <div class="actions">
        <button @click="toggleStock(product.id)">
          {{ product.inStock ? 'Tugadi' : 'Keldi' }}
        </button>
        <button @click="removeProduct(product.id)" class="delete">
          O'chirish
        </button>
      </div>
    </div>
    
    <p v-if="products.length === 0">
      Mahsulotlar yo'q
    </p>
  </div>
</template>

<style scoped>
.product-card {
  border: 1px solid #ddd;
  padding: 15px;
  margin: 10px 0;
  border-radius: 8px;
}

.out-of-stock {
  opacity: 0.6;
  background: #f5f5f5;
}

.in-stock { color: green; }
.no-stock { color: red; }

.delete {
  background: #e74c3c;
  color: white;
}
</style>
```

### Range bilan v-for

```vue
<template>
  <!-- 1 dan 10 gacha -->
  <span v-for="n in 10" :key="n">{{ n }} </span>
  <!-- 1 2 3 4 5 6 7 8 9 10 -->
  
  <!-- Pagination -->
  <div class="pagination">
    <button 
      v-for="page in totalPages" 
      :key="page"
      :class="{ active: page === currentPage }"
      @click="currentPage = page"
    >
      {{ page }}
    </button>
  </div>
  
  <!-- Yulduzlar (rating) -->
  <span v-for="star in 5" :key="star">
    {{ star <= rating ? '⭐' : '☆' }}
  </span>
</template>

<script setup>
import { ref } from 'vue'

const totalPages = ref(5)
const currentPage = ref(1)
const rating = ref(3)
</script>
```

### template bilan v-for

```vue
<script setup>
import { ref } from 'vue'

const items = ref([
  { id: 1, title: 'Birinchi', description: 'Birinchi tavsif' },
  { id: 2, title: 'Ikkinchi', description: 'Ikkinchi tavsif' }
])
</script>

<template>
  <dl>
    <!-- template - wrapper element qo'shmasdan -->
    <template v-for="item in items" :key="item.id">
      <dt>{{ item.title }}</dt>
      <dd>{{ item.description }}</dd>
    </template>
  </dl>
  
  <!-- Natija:
  <dl>
    <dt>Birinchi</dt>
    <dd>Birinchi tavsif</dd>
    <dt>Ikkinchi</dt>
    <dd>Ikkinchi tavsif</dd>
  </dl>
  -->
</template>
```


---

## ⚖️ 6. v-if vs v-show

### Farqlari

| Xususiyat | v-if | v-show |
|-----------|------|--------|
| DOM da | Yo'q (false bo'lsa) | Doimo bor |
| Yashirish usuli | Element o'chiriladi | `display: none` |
| Initial cost | Past | Yuqori |
| Toggle cost | Yuqori | Past |
| v-else bilan | Ha | Yo'q |
| template bilan | Ha | Yo'q |

### Qachon Qaysi?

```vue
<script setup>
import { ref } from 'vue'

const showModal = ref(false)      // Tez-tez o'zgaradi
const isAdmin = ref(true)         // Kamdan-kam o'zgaradi
const showTooltip = ref(false)    // Juda tez o'zgaradi
</script>

<template>
  <!-- v-show - TEZ-TEZ o'zgaradigan elementlar uchun -->
  <!-- Modal, tooltip, dropdown - tez toggle -->
  <div v-show="showModal" class="modal">
    Modal content
  </div>
  
  <div v-show="showTooltip" class="tooltip">
    Tooltip text
  </div>
  
  <!-- v-if - KAMDAN-KAM o'zgaradigan elementlar uchun -->
  <!-- Admin panel, login holati - kamdan-kam o'zgaradi -->
  <nav v-if="isAdmin">
    Admin navigation
  </nav>
  
  <!-- v-if - MURAKKAB elementlar uchun -->
  <!-- Agar element murakkab bo'lsa, v-if yaxshiroq -->
  <HeavyComponent v-if="showHeavy" />
</template>
```

### Amaliy Misol

```vue
<script setup>
import { ref } from 'vue'

// Tabs - tez-tez o'zgaradi
const activeTab = ref('home')

// User role - kamdan-kam o'zgaradi
const userRole = ref('admin')

// Dropdown - juda tez o'zgaradi
const isDropdownOpen = ref(false)
</script>

<template>
  <div>
    <!-- TABS - v-show (tez toggle) -->
    <div class="tabs">
      <button @click="activeTab = 'home'">Home</button>
      <button @click="activeTab = 'profile'">Profile</button>
      <button @click="activeTab = 'settings'">Settings</button>
    </div>
    
    <div v-show="activeTab === 'home'" class="tab-content">
      Home content
    </div>
    <div v-show="activeTab === 'profile'" class="tab-content">
      Profile content
    </div>
    <div v-show="activeTab === 'settings'" class="tab-content">
      Settings content
    </div>
    
    <!-- ROLE - v-if (kamdan-kam o'zgaradi) -->
    <aside v-if="userRole === 'admin'" class="admin-panel">
      Admin Panel
    </aside>
    
    <!-- DROPDOWN - v-show (juda tez toggle) -->
    <div class="dropdown">
      <button @click="isDropdownOpen = !isDropdownOpen">
        Menu ▼
      </button>
      <ul v-show="isDropdownOpen" class="dropdown-menu">
        <li>Option 1</li>
        <li>Option 2</li>
        <li>Option 3</li>
      </ul>
    </div>
  </div>
</template>
```

---

## ⚠️ 7. v-for bilan v-if

### ❌ XATO - v-if va v-for birga

```vue
<template>
  <!-- ❌ XATO - v-if va v-for bir elementda -->
  <!-- v-if har bir iteratsiyada baholanadi - sekin! -->
  <li v-for="item in items" v-if="item.isActive" :key="item.id">
    {{ item.name }}
  </li>
</template>
```

### ✅ TO'G'RI - computed bilan filter

```vue
<script setup>
import { ref, computed } from 'vue'

const items = ref([
  { id: 1, name: 'Item 1', isActive: true },
  { id: 2, name: 'Item 2', isActive: false },
  { id: 3, name: 'Item 3', isActive: true }
])

// Computed bilan filter - TAVSIYA ETILADI
const activeItems = computed(() => {
  return items.value.filter(item => item.isActive)
})
</script>

<template>
  <!-- ✅ TO'G'RI - computed bilan -->
  <li v-for="item in activeItems" :key="item.id">
    {{ item.name }}
  </li>
</template>
```

### ✅ TO'G'RI - template bilan

```vue
<script setup>
import { ref } from 'vue'

const items = ref([
  { id: 1, name: 'Item 1', isActive: true },
  { id: 2, name: 'Item 2', isActive: false },
  { id: 3, name: 'Item 3', isActive: true }
])

const showList = ref(true)
</script>

<template>
  <!-- ✅ TO'G'RI - butun ro'yxatni yashirish -->
  <ul v-if="showList">
    <li v-for="item in items" :key="item.id">
      {{ item.name }}
    </li>
  </ul>
  
  <!-- ✅ TO'G'RI - template bilan -->
  <template v-for="item in items" :key="item.id">
    <li v-if="item.isActive">
      {{ item.name }}
    </li>
  </template>
</template>
```

---

## ❌ 8. Xatolar va Yechimlar

### Xato 1: :key unutilgan

```vue
<!-- ❌ XATO -->
<li v-for="item in items">{{ item.name }}</li>

<!-- ✅ TO'G'RI -->
<li v-for="item in items" :key="item.id">{{ item.name }}</li>
```

### Xato 2: index ni key sifatida ishlatish

```vue
<script setup>
import { ref } from 'vue'

const items = ref(['A', 'B', 'C'])

function addToStart() {
  items.value.unshift('X')
  // index key bo'lsa, Vue elementlarni noto'g'ri yangilaydi!
}
</script>

<template>
  <!-- ❌ XATO - index key -->
  <li v-for="(item, index) in items" :key="index">
    <input :value="item">
  </li>
  
  <!-- ✅ TO'G'RI - unique key -->
  <li v-for="item in items" :key="item">
    <input :value="item">
  </li>
</template>
```

### Xato 3: v-if va v-for birga

```vue
<!-- ❌ XATO -->
<li v-for="user in users" v-if="user.isActive" :key="user.id">

<!-- ✅ TO'G'RI - computed -->
<li v-for="user in activeUsers" :key="user.id">
```

### Xato 4: v-html xavfsizlik

```vue
<script setup>
import { ref } from 'vue'

// Foydalanuvchi kiritgan ma'lumot
const userInput = ref('<img src="x" onerror="alert(\'Hacked!\')">')
</script>

<template>
  <!-- ❌ XAVFLI - XSS hujumi! -->
  <div v-html="userInput"></div>
  
  <!-- ✅ XAVFSIZ - matn sifatida -->
  <div>{{ userInput }}</div>
</template>
```

### Xato 5: Reactive array metodlari

```vue
<script setup>
import { ref } from 'vue'

const items = ref([1, 2, 3])

// ❌ XATO - bu usullar reactivity ni trigger qilmaydi
items.value[0] = 10  // Index bilan o'zgartirish
items.value.length = 0  // Length o'zgartirish

// ✅ TO'G'RI - reactive metodlar
items.value.splice(0, 1, 10)  // Index bilan o'zgartirish
items.value.splice(0)  // Tozalash
items.value = []  // Butun array almashtirish
items.value.push(4)  // Qo'shish
items.value.pop()  // O'chirish
</script>
```

---

## 📝 9. Amaliy Mashqlar

### Mashq 1: User Card (Oson)

**Vazifa:** User card yarating:
- Rasm, ism, email ko'rsatish
- Online/Offline status
- Shartli badge (admin, user)

<details>
<summary>📖 Yechimni ko'rish</summary>

```vue
<script setup>
import { ref } from 'vue'

const user = ref({
  name: 'Ali Valiyev',
  email: 'ali@example.com',
  avatar: 'https://i.pravatar.cc/150?img=1',
  isOnline: true,
  role: 'admin' // 'admin', 'user', 'guest'
})

function toggleOnline() {
  user.value.isOnline = !user.value.isOnline
}

function changeRole(role) {
  user.value.role = role
}
</script>

<template>
  <div class="user-card">
    <!-- Avatar -->
    <div class="avatar-container">
      <img :src="user.avatar" :alt="user.name" class="avatar">
      <span 
        class="status-dot"
        :class="user.isOnline ? 'online' : 'offline'"
      ></span>
    </div>
    
    <!-- Info -->
    <div class="info">
      <h2>{{ user.name }}</h2>
      <p>{{ user.email }}</p>
      
      <!-- Status -->
      <p :class="user.isOnline ? 'text-green' : 'text-gray'">
        {{ user.isOnline ? '🟢 Online' : '⚫ Offline' }}
      </p>
      
      <!-- Role badge -->
      <span 
        class="badge"
        :class="{
          'badge-admin': user.role === 'admin',
          'badge-user': user.role === 'user',
          'badge-guest': user.role === 'guest'
        }"
      >
        {{ user.role.toUpperCase() }}
      </span>
    </div>
    
    <!-- Actions -->
    <div class="actions">
      <button @click="toggleOnline">
        {{ user.isOnline ? 'Go Offline' : 'Go Online' }}
      </button>
      
      <select :value="user.role" @change="changeRole($event.target.value)">
        <option value="admin">Admin</option>
        <option value="user">User</option>
        <option value="guest">Guest</option>
      </select>
    </div>
  </div>
</template>

<style scoped>
.user-card {
  max-width: 300px;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 10px;
  text-align: center;
}

.avatar-container {
  position: relative;
  display: inline-block;
}

.avatar {
  width: 100px;
  height: 100px;
  border-radius: 50%;
}

.status-dot {
  position: absolute;
  bottom: 5px;
  right: 5px;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  border: 3px solid white;
}

.online { background: #27ae60; }
.offline { background: #95a5a6; }

.text-green { color: #27ae60; }
.text-gray { color: #95a5a6; }

.badge {
  display: inline-block;
  padding: 5px 10px;
  border-radius: 15px;
  font-size: 12px;
  font-weight: bold;
}

.badge-admin { background: #e74c3c; color: white; }
.badge-user { background: #3498db; color: white; }
.badge-guest { background: #95a5a6; color: white; }

.actions {
  margin-top: 15px;
  display: flex;
  gap: 10px;
  justify-content: center;
}
</style>
```

</details>

### Mashq 2: Product List (O'rta)

**Vazifa:** Mahsulotlar ro'yxati:
- Mahsulotlar ro'yxati (v-for)
- Kategoriya bo'yicha filter
- Narx bo'yicha saralash
- Qidiruv

<details>
<summary>📖 Yechimni ko'rish</summary>

```vue
<script setup>
import { ref, computed } from 'vue'

const products = ref([
  { id: 1, name: 'Laptop', price: 12000000, category: 'electronics' },
  { id: 2, name: 'Telefon', price: 8000000, category: 'electronics' },
  { id: 3, name: 'Stol', price: 2000000, category: 'furniture' },
  { id: 4, name: 'Kreslo', price: 1500000, category: 'furniture' },
  { id: 5, name: 'Kitob', price: 50000, category: 'books' },
  { id: 6, name: 'Qalam', price: 5000, category: 'stationery' }
])

const searchQuery = ref('')
const selectedCategory = ref('all')
const sortOrder = ref('asc') // 'asc', 'desc'

// Kategoriyalar
const categories = computed(() => {
  const cats = new Set(products.value.map(p => p.category))
  return ['all', ...cats]
})

// Filtrlangan va saralangan mahsulotlar
const filteredProducts = computed(() => {
  let result = [...products.value]
  
  // Qidiruv
  if (searchQuery.value) {
    const query = searchQuery.value.toLowerCase()
    result = result.filter(p => 
      p.name.toLowerCase().includes(query)
    )
  }
  
  // Kategoriya filter
  if (selectedCategory.value !== 'all') {
    result = result.filter(p => p.category === selectedCategory.value)
  }
  
  // Saralash
  result.sort((a, b) => {
    return sortOrder.value === 'asc' 
      ? a.price - b.price 
      : b.price - a.price
  })
  
  return result
})

function toggleSort() {
  sortOrder.value = sortOrder.value === 'asc' ? 'desc' : 'asc'
}
</script>

<template>
  <div class="product-list">
    <h2>🛍️ Mahsulotlar</h2>
    
    <!-- Filters -->
    <div class="filters">
      <input 
        v-model="searchQuery"
        type="search"
        placeholder="Qidirish..."
      >
      
      <select v-model="selectedCategory">
        <option v-for="cat in categories" :key="cat" :value="cat">
          {{ cat === 'all' ? 'Barcha kategoriyalar' : cat }}
        </option>
      </select>
      
      <button @click="toggleSort">
        Narx: {{ sortOrder === 'asc' ? '↑ Arzon' : '↓ Qimmat' }}
      </button>
    </div>
    
    <!-- Results count -->
    <p class="count">{{ filteredProducts.length }} ta mahsulot</p>
    
    <!-- Products -->
    <div class="products">
      <div 
        v-for="product in filteredProducts" 
        :key="product.id"
        class="product-card"
      >
        <h3>{{ product.name }}</h3>
        <p class="price">{{ product.price.toLocaleString() }} so'm</p>
        <span class="category">{{ product.category }}</span>
      </div>
    </div>
    
    <!-- Empty state -->
    <div v-if="filteredProducts.length === 0" class="empty">
      😕 Mahsulot topilmadi
    </div>
  </div>
</template>

<style scoped>
.product-list {
  max-width: 800px;
  padding: 20px;
}

.filters {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.filters input,
.filters select {
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
}

.filters input {
  flex: 1;
  min-width: 200px;
}

.count {
  color: #666;
  margin-bottom: 15px;
}

.products {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 15px;
}

.product-card {
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 8px;
}

.price {
  font-size: 18px;
  font-weight: bold;
  color: #27ae60;
}

.category {
  display: inline-block;
  padding: 3px 8px;
  background: #f0f0f0;
  border-radius: 10px;
  font-size: 12px;
}

.empty {
  text-align: center;
  padding: 40px;
  color: #666;
}
</style>
```

</details>

---

## 📊 10. Xulosa

### Asosiy Tushunchalar

| Directive | Vazifasi | Misol |
|-----------|----------|-------|
| `{{ }}` | Text interpolation | `{{ message }}` |
| `v-bind` / `:` | Attribute binding | `:src="imageUrl"` |
| `v-if` | Shartli render | `v-if="isVisible"` |
| `v-else` | Else branch | `v-else` |
| `v-else-if` | Else if branch | `v-else-if="condition"` |
| `v-show` | CSS bilan yashirish | `v-show="isVisible"` |
| `v-for` | List rendering | `v-for="item in items"` |
| `v-html` | Raw HTML | `v-html="htmlContent"` |
| `v-text` | Text content | `v-text="message"` |

### Muhim Qoidalar

1. **:key** - v-for da MAJBURIY
2. **v-if vs v-show** - tez toggle = v-show, kamdan-kam = v-if
3. **v-if + v-for** - birga ishlatmang, computed ishlating
4. **v-html** - faqat ishonchli ma'lumotlar bilan



## 📚 Qo'shimcha Resurslar

- [Vue.js Official - Template Syntax](https://vuejs.org/guide/essentials/template-syntax.html)
- [Vue.js Official - Conditional Rendering](https://vuejs.org/guide/essentials/conditional.html)
- [Vue.js Official - List Rendering](https://vuejs.org/guide/essentials/list.html)
