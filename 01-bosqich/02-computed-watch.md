# 📘 2-Kun: Computed Properties va Watchers

> **Maqsad:** Computed va Watch ni noldan to'liq tushunish - qachon qaysi birini ishlatish kerakligini bilish
> **Vaqt:** 2-3 soat
> **Darajasi:** Boshlang'ich-O'rta

---

## 📋 Mundarija

1. [Computed Nima va Nega Kerak?](#-1-computed-nima-va-nega-kerak)
2. [computed() Batafsil](#-2-computed-batafsil)
3. [Writable Computed](#-3-writable-computed)
4. [watch() Batafsil](#-4-watch-batafsil)
5. [watchEffect() Batafsil](#-5-watcheffect-batafsil)
6. [watch vs watchEffect vs computed](#-6-watch-vs-watcheffect-vs-computed)
7. [Advanced Patterns](#-7-advanced-patterns)
8. [Xatolar va Yechimlar](#-8-xatolar-va-yechimlar)
9. [Amaliy Mashqlar](#-9-amaliy-mashqlar)
10. [Xulosa](#-10-xulosa)

---

## 🎯 1. Computed Nima va Nega Kerak?

### Hayotiy Misol

Tasavvur qiling, siz **do'kon kassiri** siz. Mijoz 3 ta olma (har biri 5000 so'm) va 2 ta banan (har biri 3000 so'm) oldi.

**Savol:** Jami narx qancha?

```
Olma:  3 × 5000 = 15000 so'm
Banan: 2 × 3000 = 6000 so'm
─────────────────────────────
Jami:           21000 so'm
```

Endi mijoz yana 1 ta olma qo'shdi. **Jami narxni qayta hisoblash kerak!**

```
Olma:  4 × 5000 = 20000 so'm  ← O'zgardi
Banan: 2 × 3000 = 6000 so'm
─────────────────────────────
Jami:           26000 so'm   ← Avtomatik yangilandi
```

**Computed** - bu shunday "avtomatik hisoblagich". Tarkib o'zgarganda, natija avtomatik qayta hisoblanadi!

### Muammo: Computed siz

```vue
<script setup>
import { ref } from 'vue'

const appleCount = ref(3)
const applePrice = ref(5000)
const bananaCount = ref(2)
const bananaPrice = ref(3000)
</script>

<template>
  <div>
    <p>Olma: {{ appleCount }} × {{ applePrice }} = {{ appleCount * applePrice }}</p>
    <p>Banan: {{ bananaCount }} × {{ bananaPrice }} = {{ bananaCount * bananaPrice }}</p>
    
    <!-- Har safar template renderda hisoblash takrorlanadi! -->
    <p>Jami: {{ appleCount * applePrice + bananaCount * bananaPrice }}</p>
    <p>Jami: {{ appleCount * applePrice + bananaCount * bananaPrice }}</p>
    <p>Jami: {{ appleCount * applePrice + bananaCount * bananaPrice }}</p>
    <!-- 3 marta bir xil hisoblash - isrof! -->
  </div>
</template>
```

**Muammolar:**
1. ❌ Kod takrorlanadi
2. ❌ Har safar qayta hisoblanadi (sekin)
3. ❌ Xato qilish oson
4. ❌ O'qish qiyin

### Yechim: Computed bilan

```vue
<script setup>
import { ref, computed } from 'vue'

const appleCount = ref(3)
const applePrice = ref(5000)
const bananaCount = ref(2)
const bananaPrice = ref(3000)

// Computed - faqat kerak bo'lganda hisoblanadi
const appleTotal = computed(() => appleCount.value * applePrice.value)
const bananaTotal = computed(() => bananaCount.value * bananaPrice.value)
const grandTotal = computed(() => appleTotal.value + bananaTotal.value)
</script>

<template>
  <div>
    <p>Olma: {{ appleCount }} × {{ applePrice }} = {{ appleTotal }}</p>
    <p>Banan: {{ bananaCount }} × {{ bananaPrice }} = {{ bananaTotal }}</p>
    
    <!-- Cache dan olinadi - tez! -->
    <p>Jami: {{ grandTotal }}</p>
    <p>Jami: {{ grandTotal }}</p>
    <p>Jami: {{ grandTotal }}</p>
    <!-- 1 marta hisoblanadi, 3 marta cache dan olinadi -->
  </div>
</template>
```

**Afzalliklar:**
1. ✅ Kod toza va o'qilishi oson
2. ✅ Cache - faqat kerak bo'lganda hisoblanadi
3. ✅ Xato qilish qiyin
4. ✅ Qayta ishlatish oson

---

## 📦 2. computed() Batafsil

### Asosiy Sintaksis

```javascript
import { ref, computed } from 'vue'

const count = ref(0)

// computed yaratish
const doubleCount = computed(() => {
  return count.value * 2
})

// Qisqa yozish (bir qatorli)
const tripleCount = computed(() => count.value * 3)
```

### computed() Qanday Ishlaydi?

```javascript
import { ref, computed } from 'vue'

const count = ref(0)

const doubled = computed(() => {
  console.log('Hisoblanmoqda...')  // Qachon chaqiriladi?
  return count.value * 2
})

// 1. Birinchi marta o'qilganda
console.log(doubled.value)  // "Hisoblanmoqda..." + 0

// 2. Yana o'qilganda - CACHE dan!
console.log(doubled.value)  // 0 (console.log CHAQIRILMAYDI!)
console.log(doubled.value)  // 0 (console.log CHAQIRILMAYDI!)

// 3. count o'zgarganda
count.value = 5

// 4. Endi o'qilganda - QAYTA hisoblanadi
console.log(doubled.value)  // "Hisoblanmoqda..." + 10
```

**Muhim:** Computed faqat **dependency o'zgarganda** qayta hisoblanadi!


### computed() bilan Turli Misollar

#### Misol 1: String bilan ishlash

```vue
<script setup>
import { ref, computed } from 'vue'

const firstName = ref('Ali')
const lastName = ref('Valiyev')

// To'liq ism
const fullName = computed(() => {
  return `${firstName.value} ${lastName.value}`
})

// Katta harfda
const upperName = computed(() => {
  return fullName.value.toUpperCase()
})

// Initials (bosh harflar)
const initials = computed(() => {
  return `${firstName.value[0]}.${lastName.value[0]}.`
})

// Ism uzunligi
const nameLength = computed(() => {
  return fullName.value.length
})
</script>

<template>
  <div>
    <input v-model="firstName" placeholder="Ism">
    <input v-model="lastName" placeholder="Familiya">
    
    <p>To'liq ism: {{ fullName }}</p>
    <p>Katta harf: {{ upperName }}</p>
    <p>Initials: {{ initials }}</p>
    <p>Uzunlik: {{ nameLength }} ta belgi</p>
  </div>
</template>
```

#### Misol 2: Raqamlar bilan ishlash

```vue
<script setup>
import { ref, computed } from 'vue'

const price = ref(100000)      // Narx
const quantity = ref(3)        // Miqdor
const discountPercent = ref(10) // Chegirma foizi
const taxPercent = ref(12)     // Soliq foizi

// Subtotal (chegirmasiz)
const subtotal = computed(() => {
  return price.value * quantity.value
})

// Chegirma summasi
const discountAmount = computed(() => {
  return subtotal.value * (discountPercent.value / 100)
})

// Chegirmadan keyingi narx
const afterDiscount = computed(() => {
  return subtotal.value - discountAmount.value
})

// Soliq summasi
const taxAmount = computed(() => {
  return afterDiscount.value * (taxPercent.value / 100)
})

// Yakuniy narx
const total = computed(() => {
  return afterDiscount.value + taxAmount.value
})

// Formatlangan narx (so'm bilan)
const formattedTotal = computed(() => {
  return new Intl.NumberFormat('uz-UZ').format(total.value) + ' so\'m'
})
</script>

<template>
  <div class="calculator">
    <h2>💰 Narx Kalkulyatori</h2>
    
    <div class="inputs">
      <label>
        Narx:
        <input v-model.number="price" type="number">
      </label>
      
      <label>
        Miqdor:
        <input v-model.number="quantity" type="number" min="1">
      </label>
      
      <label>
        Chegirma (%):
        <input v-model.number="discountPercent" type="number" min="0" max="100">
      </label>
      
      <label>
        Soliq (%):
        <input v-model.number="taxPercent" type="number" min="0">
      </label>
    </div>
    
    <div class="results">
      <p>Subtotal: {{ subtotal.toLocaleString() }} so'm</p>
      <p>Chegirma: -{{ discountAmount.toLocaleString() }} so'm</p>
      <p>Soliq: +{{ taxAmount.toLocaleString() }} so'm</p>
      <hr>
      <p class="total">Jami: {{ formattedTotal }}</p>
    </div>
  </div>
</template>
```

#### Misol 3: Array bilan ishlash

```vue
<script setup>
import { ref, computed } from 'vue'

const todos = ref([
  { id: 1, text: 'Vue o\'rganish', done: true },
  { id: 2, text: 'Loyiha qilish', done: false },
  { id: 3, text: 'Deploy qilish', done: false },
  { id: 4, text: 'Test yozish', done: true }
])

const filter = ref('all') // 'all', 'active', 'completed'

// Filtrlangan ro'yxat
const filteredTodos = computed(() => {
  switch (filter.value) {
    case 'active':
      return todos.value.filter(todo => !todo.done)
    case 'completed':
      return todos.value.filter(todo => todo.done)
    default:
      return todos.value
  }
})

// Statistika
const stats = computed(() => {
  const total = todos.value.length
  const completed = todos.value.filter(t => t.done).length
  const active = total - completed
  const percentage = total > 0 ? Math.round((completed / total) * 100) : 0
  
  return { total, completed, active, percentage }
})

// Hammasi bajarilganmi?
const allDone = computed(() => {
  return todos.value.length > 0 && todos.value.every(t => t.done)
})

// Hech biri bajarilmaganmi?
const noneDone = computed(() => {
  return todos.value.every(t => !t.done)
})
</script>

<template>
  <div>
    <h2>📝 Todo List</h2>
    
    <!-- Statistika -->
    <div class="stats">
      <span>Jami: {{ stats.total }}</span>
      <span>Bajarilgan: {{ stats.completed }}</span>
      <span>Faol: {{ stats.active }}</span>
      <span>Progress: {{ stats.percentage }}%</span>
    </div>
    
    <!-- Progress bar -->
    <div class="progress-bar">
      <div 
        class="progress" 
        :style="{ width: stats.percentage + '%' }"
      ></div>
    </div>
    
    <!-- Filter -->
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
    
    <!-- Xabarlar -->
    <p v-if="allDone" class="message success">🎉 Hammasi bajarildi!</p>
    <p v-else-if="noneDone" class="message warning">⚠️ Hali hech narsa bajarilmagan</p>
    
    <!-- Ro'yxat -->
    <ul>
      <li v-for="todo in filteredTodos" :key="todo.id">
        <input type="checkbox" v-model="todo.done">
        <span :class="{ done: todo.done }">{{ todo.text }}</span>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.done {
  text-decoration: line-through;
  color: #999;
}

.progress-bar {
  height: 10px;
  background: #eee;
  border-radius: 5px;
  overflow: hidden;
}

.progress {
  height: 100%;
  background: #27ae60;
  transition: width 0.3s;
}

.filters button.active {
  background: #3498db;
  color: white;
}
</style>
```

#### Misol 4: Sorting (Saralash)

```vue
<script setup>
import { ref, computed } from 'vue'

const products = ref([
  { id: 1, name: 'Laptop', price: 12000000, rating: 4.5 },
  { id: 2, name: 'Telefon', price: 8000000, rating: 4.8 },
  { id: 3, name: 'Planshet', price: 5000000, rating: 4.2 },
  { id: 4, name: 'Monitor', price: 3000000, rating: 4.0 }
])

const sortBy = ref('name')      // 'name', 'price', 'rating'
const sortOrder = ref('asc')    // 'asc', 'desc'
const searchQuery = ref('')

// Qidiruv + Saralash
const sortedProducts = computed(() => {
  // 1. Avval filter
  let result = products.value.filter(product => 
    product.name.toLowerCase().includes(searchQuery.value.toLowerCase())
  )
  
  // 2. Keyin saralash
  result.sort((a, b) => {
    let comparison = 0
    
    switch (sortBy.value) {
      case 'name':
        comparison = a.name.localeCompare(b.name)
        break
      case 'price':
        comparison = a.price - b.price
        break
      case 'rating':
        comparison = a.rating - b.rating
        break
    }
    
    // Teskari tartib
    return sortOrder.value === 'desc' ? -comparison : comparison
  })
  
  return result
})

// Saralash yo'nalishini almashtirish
function toggleSortOrder() {
  sortOrder.value = sortOrder.value === 'asc' ? 'desc' : 'asc'
}
</script>

<template>
  <div>
    <h2>🛍️ Mahsulotlar</h2>
    
    <!-- Qidiruv -->
    <input 
      v-model="searchQuery" 
      placeholder="Qidirish..."
      type="search"
    >
    
    <!-- Saralash -->
    <div class="sort-controls">
      <select v-model="sortBy">
        <option value="name">Nomi bo'yicha</option>
        <option value="price">Narxi bo'yicha</option>
        <option value="rating">Reytingi bo'yicha</option>
      </select>
      
      <button @click="toggleSortOrder">
        {{ sortOrder === 'asc' ? '↑ O\'sish' : '↓ Kamayish' }}
      </button>
    </div>
    
    <!-- Natijalar -->
    <p>{{ sortedProducts.length }} ta mahsulot topildi</p>
    
    <div class="products">
      <div v-for="product in sortedProducts" :key="product.id" class="product">
        <h3>{{ product.name }}</h3>
        <p>Narx: {{ product.price.toLocaleString() }} so'm</p>
        <p>Reyting: ⭐ {{ product.rating }}</p>
      </div>
    </div>
  </div>
</template>
```


---

## ✏️ 3. Writable Computed

Odatda computed faqat **o'qish** uchun. Lekin ba'zan **yozish** ham kerak bo'ladi.

### Muammo

```vue
<script setup>
import { ref, computed } from 'vue'

const firstName = ref('Ali')
const lastName = ref('Valiyev')

const fullName = computed(() => {
  return `${firstName.value} ${lastName.value}`
})

// ❌ XATO - computed ga yozib bo'lmaydi!
fullName.value = 'Vali Karimov'  // Error!
</script>
```

### Yechim: Getter va Setter

```vue
<script setup>
import { ref, computed } from 'vue'

const firstName = ref('Ali')
const lastName = ref('Valiyev')

// Writable computed
const fullName = computed({
  // Getter - o'qishda chaqiriladi
  get() {
    return `${firstName.value} ${lastName.value}`
  },
  
  // Setter - yozishda chaqiriladi
  set(newValue) {
    // "Vali Karimov" -> ["Vali", "Karimov"]
    const parts = newValue.split(' ')
    firstName.value = parts[0] || ''
    lastName.value = parts[1] || ''
  }
})

// Endi yozish mumkin!
function updateName() {
  fullName.value = 'Vali Karimov'
  // firstName = 'Vali'
  // lastName = 'Karimov'
}
</script>

<template>
  <div>
    <h2>Writable Computed</h2>
    
    <!-- To'g'ridan-to'g'ri fullName ni tahrirlash -->
    <input v-model="fullName" placeholder="To'liq ism">
    
    <p>Ism: {{ firstName }}</p>
    <p>Familiya: {{ lastName }}</p>
    
    <button @click="updateName">Vali Karimov ga o'zgartir</button>
  </div>
</template>
```

### Amaliy Misol: Select All Checkbox

```vue
<script setup>
import { ref, computed } from 'vue'

const items = ref([
  { id: 1, name: 'Olma', selected: false },
  { id: 2, name: 'Banan', selected: true },
  { id: 3, name: 'Uzum', selected: false },
  { id: 4, name: 'Anor', selected: true }
])

// Hammasi tanlanganmi?
const allSelected = computed({
  get() {
    // Hammasi selected bo'lsa true
    return items.value.length > 0 && 
           items.value.every(item => item.selected)
  },
  set(value) {
    // Hammasini tanlash yoki bekor qilish
    items.value.forEach(item => {
      item.selected = value
    })
  }
})

// Ba'zilari tanlangan (indeterminate holat)
const someSelected = computed(() => {
  const selectedCount = items.value.filter(i => i.selected).length
  return selectedCount > 0 && selectedCount < items.value.length
})

// Tanlangan elementlar soni
const selectedCount = computed(() => {
  return items.value.filter(i => i.selected).length
})
</script>

<template>
  <div>
    <h2>🛒 Tanlash</h2>
    
    <!-- Select All -->
    <label class="select-all">
      <input 
        type="checkbox"
        v-model="allSelected"
        :indeterminate="someSelected"
      >
      <strong>Hammasini tanlash</strong>
      <span>({{ selectedCount }}/{{ items.length }})</span>
    </label>
    
    <hr>
    
    <!-- Items -->
    <div v-for="item in items" :key="item.id" class="item">
      <label>
        <input type="checkbox" v-model="item.selected">
        {{ item.name }}
      </label>
    </div>
    
    <!-- Tanlangan elementlar -->
    <div v-if="selectedCount > 0" class="selected-info">
      <p>Tanlangan: {{ items.filter(i => i.selected).map(i => i.name).join(', ') }}</p>
    </div>
  </div>
</template>

<style scoped>
.select-all {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px;
  background: #f0f0f0;
  border-radius: 5px;
}

.item {
  padding: 8px;
  border-bottom: 1px solid #eee;
}

.selected-info {
  margin-top: 20px;
  padding: 10px;
  background: #e8f5e9;
  border-radius: 5px;
}
</style>
```

### Amaliy Misol: Valyuta Konvertori

```vue
<script setup>
import { ref, computed } from 'vue'

// Kurs (1 USD = 12500 UZS)
const exchangeRate = ref(12500)

// UZS qiymati (asosiy)
const uzs = ref(1000000)

// USD - writable computed
const usd = computed({
  get() {
    return (uzs.value / exchangeRate.value).toFixed(2)
  },
  set(newValue) {
    uzs.value = parseFloat(newValue) * exchangeRate.value
  }
})

// EUR - writable computed (1 EUR = 1.08 USD)
const eurRate = 1.08
const eur = computed({
  get() {
    return (parseFloat(usd.value) / eurRate).toFixed(2)
  },
  set(newValue) {
    usd.value = (parseFloat(newValue) * eurRate).toFixed(2)
  }
})
</script>

<template>
  <div class="converter">
    <h2>💱 Valyuta Konvertori</h2>
    
    <p>Kurs: 1 USD = {{ exchangeRate.toLocaleString() }} UZS</p>
    
    <div class="currency">
      <label>
        🇺🇿 UZS:
        <input v-model.number="uzs" type="number">
      </label>
    </div>
    
    <div class="currency">
      <label>
        🇺🇸 USD:
        <input v-model="usd" type="number" step="0.01">
      </label>
    </div>
    
    <div class="currency">
      <label>
        🇪🇺 EUR:
        <input v-model="eur" type="number" step="0.01">
      </label>
    </div>
    
    <p class="note">
      Istalgan maydonni o'zgartiring - boshqalari avtomatik yangilanadi!
    </p>
  </div>
</template>
```

---

## 👁️ 4. watch() Batafsil

`watch()` - reactive qiymat o'zgarganda **side effect** (yon ta'sir) bajarish uchun.

### Computed vs Watch - Farqi Nima?

| Computed | Watch |
|----------|-------|
| Qiymat **hisoblash** uchun | **Side effect** bajarish uchun |
| Return qiladi | Return qilmaydi |
| Cache bor | Cache yo'q |
| Sinxron | Asinxron bo'lishi mumkin |

**Side effect** nima?
- Console ga yozish
- API ga so'rov yuborish
- LocalStorage ga saqlash
- DOM ni o'zgartirish
- Timer o'rnatish

### Asosiy Sintaksis

```javascript
import { ref, watch } from 'vue'

const count = ref(0)

// watch(nimani, callback)
watch(count, (newValue, oldValue) => {
  console.log(`count o'zgardi: ${oldValue} -> ${newValue}`)
})
```

### watch() ning Turli Usullari

#### 1. Bitta ref ni kuzatish

```vue
<script setup>
import { ref, watch } from 'vue'

const count = ref(0)

watch(count, (newValue, oldValue) => {
  console.log(`Eski: ${oldValue}, Yangi: ${newValue}`)
})
</script>
```

#### 2. Getter funksiya bilan kuzatish

```vue
<script setup>
import { ref, watch } from 'vue'

const user = ref({ name: 'Ali', age: 25 })

// Faqat name ni kuzatish
watch(
  () => user.value.name,  // Getter funksiya
  (newName, oldName) => {
    console.log(`Ism o'zgardi: ${oldName} -> ${newName}`)
  }
)
</script>
```

#### 3. Ko'p qiymatlarni kuzatish

```vue
<script setup>
import { ref, watch } from 'vue'

const firstName = ref('Ali')
const lastName = ref('Valiyev')

// Array bilan ko'p qiymatlarni kuzatish
watch(
  [firstName, lastName],
  ([newFirst, newLast], [oldFirst, oldLast]) => {
    console.log(`Ism: ${oldFirst} -> ${newFirst}`)
    console.log(`Familiya: ${oldLast} -> ${newLast}`)
  }
)
</script>
```

#### 4. reactive obyektni kuzatish

```vue
<script setup>
import { reactive, watch } from 'vue'

const state = reactive({
  count: 0,
  name: 'Ali'
})

// reactive obyektni to'liq kuzatish
// AVTOMATIK deep: true bo'ladi!
watch(state, (newState) => {
  console.log('State o'zgardi:', newState)
})

// Faqat bitta property ni kuzatish
watch(
  () => state.count,
  (newCount) => {
    console.log('Count:', newCount)
  }
)
</script>
```


### watch() Options (Sozlamalar)

#### immediate: true - Darhol ishga tushirish

```vue
<script setup>
import { ref, watch } from 'vue'

const userId = ref(1)
const userData = ref(null)

// Odatda watch faqat O'ZGARGANDA ishlaydi
// immediate: true - DARHOL ham ishlaydi
watch(
  userId,
  async (newId) => {
    console.log('User yuklanmoqda:', newId)
    const response = await fetch(`/api/users/${newId}`)
    userData.value = await response.json()
  },
  { immediate: true }  // ← Darhol ishlaydi!
)

// immediate: true bo'lmasa:
// 1. Component mount bo'ladi
// 2. userId = 1 (lekin watch ISHLAMAYDI)
// 3. userId = 2 bo'lganda watch ISHLAYDI

// immediate: true bo'lsa:
// 1. Component mount bo'ladi
// 2. userId = 1 - watch DARHOL ISHLAYDI
// 3. userId = 2 bo'lganda watch YANA ISHLAYDI
</script>
```

#### deep: true - Chuqur kuzatish

```vue
<script setup>
import { ref, watch } from 'vue'

const user = ref({
  name: 'Ali',
  address: {
    city: 'Toshkent',
    street: 'Amir Temur'
  }
})

// ❌ Bu ishlamaydi - faqat user.value o'zgarsa ishlaydi
watch(user, (newUser) => {
  console.log('User o\'zgardi')  // address.city o'zgarganda ISHLAMAYDI!
})

// ✅ deep: true - ichki o'zgarishlarni ham kuzatadi
watch(
  user,
  (newUser) => {
    console.log('User o\'zgardi:', newUser)  // address.city o'zgarganda ISHLAYDI!
  },
  { deep: true }
)

// Yoki getter bilan aniq property ni kuzatish
watch(
  () => user.value.address.city,
  (newCity) => {
    console.log('Shahar o\'zgardi:', newCity)
  }
)
</script>
```

#### once: true - Faqat bir marta (Vue 3.4+)

```vue
<script setup>
import { ref, watch } from 'vue'

const isReady = ref(false)

// Faqat birinchi marta true bo'lganda ishlaydi
watch(
  isReady,
  (ready) => {
    if (ready) {
      console.log('Tayyor! Bu faqat 1 marta chiqadi')
      // Initialization logic...
    }
  },
  { once: true }  // ← Faqat 1 marta
)
</script>
```

#### flush - Qachon ishlashi

```vue
<script setup>
import { ref, watch, nextTick } from 'vue'

const count = ref(0)

// 'pre' (default) - Component update dan OLDIN
watch(
  count,
  () => {
    console.log('pre: DOM hali yangilanmagan')
  },
  { flush: 'pre' }
)

// 'post' - DOM update dan KEYIN
watch(
  count,
  () => {
    console.log('post: DOM yangilangan')
    // DOM elementlariga kirish mumkin
    const el = document.querySelector('#count')
    console.log('DOM qiymati:', el?.textContent)
  },
  { flush: 'post' }
)

// 'sync' - Sinxron (darhol, ehtiyot bo'ling!)
watch(
  count,
  () => {
    console.log('sync: Darhol')
  },
  { flush: 'sync' }
)
</script>
```

### Amaliy Misollar

#### Misol 1: LocalStorage bilan sinxronlash

```vue
<script setup>
import { ref, watch, onMounted } from 'vue'

// LocalStorage dan o'qish
const savedTheme = localStorage.getItem('theme')
const theme = ref(savedTheme || 'light')

// O'zgarishlarni LocalStorage ga saqlash
watch(theme, (newTheme) => {
  localStorage.setItem('theme', newTheme)
  
  // Body ga class qo'shish
  document.body.className = newTheme
  
  console.log(`Tema saqlandi: ${newTheme}`)
})

function toggleTheme() {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
}
</script>

<template>
  <div :class="theme">
    <h2>🎨 Tema: {{ theme }}</h2>
    <button @click="toggleTheme">
      {{ theme === 'light' ? '🌙 Dark' : '☀️ Light' }}
    </button>
  </div>
</template>
```

#### Misol 2: Debounced Search (Kechiktirilgan qidiruv)

```vue
<script setup>
import { ref, watch } from 'vue'

const searchQuery = ref('')
const searchResults = ref([])
const isLoading = ref(false)
const error = ref(null)

// Debounce uchun timeout
let debounceTimeout = null

watch(searchQuery, (newQuery) => {
  // Oldingi timeout ni bekor qilish
  if (debounceTimeout) {
    clearTimeout(debounceTimeout)
  }
  
  // Bo'sh query
  if (!newQuery.trim()) {
    searchResults.value = []
    return
  }
  
  // 500ms kutish (foydalanuvchi yozishni to'xtatguncha)
  debounceTimeout = setTimeout(async () => {
    isLoading.value = true
    error.value = null
    
    try {
      console.log('Qidirilmoqda:', newQuery)
      
      // API call
      const response = await fetch(
        `https://api.example.com/search?q=${encodeURIComponent(newQuery)}`
      )
      
      if (!response.ok) {
        throw new Error('Qidiruv xatosi')
      }
      
      searchResults.value = await response.json()
    } catch (e) {
      error.value = e.message
      searchResults.value = []
    } finally {
      isLoading.value = false
    }
  }, 500)  // 500ms debounce
})
</script>

<template>
  <div class="search">
    <h2>🔍 Qidiruv</h2>
    
    <input 
      v-model="searchQuery"
      placeholder="Qidirish..."
      type="search"
    >
    
    <!-- Loading -->
    <div v-if="isLoading" class="loading">
      ⏳ Qidirilmoqda...
    </div>
    
    <!-- Error -->
    <div v-else-if="error" class="error">
      ❌ {{ error }}
    </div>
    
    <!-- Results -->
    <div v-else-if="searchResults.length > 0" class="results">
      <p>{{ searchResults.length }} ta natija topildi</p>
      <ul>
        <li v-for="result in searchResults" :key="result.id">
          {{ result.title }}
        </li>
      </ul>
    </div>
    
    <!-- Empty -->
    <div v-else-if="searchQuery" class="empty">
      Hech narsa topilmadi
    </div>
  </div>
</template>
```

#### Misol 3: Form Validation

```vue
<script setup>
import { ref, reactive, watch } from 'vue'

const form = reactive({
  email: '',
  password: '',
  confirmPassword: ''
})

const errors = reactive({
  email: '',
  password: '',
  confirmPassword: ''
})

const isValid = ref(false)

// Email validation
watch(
  () => form.email,
  (email) => {
    if (!email) {
      errors.email = 'Email kiritilishi shart'
    } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
      errors.email = 'Email formati noto\'g\'ri'
    } else {
      errors.email = ''
    }
  }
)

// Password validation
watch(
  () => form.password,
  (password) => {
    if (!password) {
      errors.password = 'Parol kiritilishi shart'
    } else if (password.length < 8) {
      errors.password = 'Parol kamida 8 ta belgidan iborat bo\'lishi kerak'
    } else if (!/[A-Z]/.test(password)) {
      errors.password = 'Parolda kamida 1 ta katta harf bo\'lishi kerak'
    } else if (!/[0-9]/.test(password)) {
      errors.password = 'Parolda kamida 1 ta raqam bo\'lishi kerak'
    } else {
      errors.password = ''
    }
    
    // Confirm password ni ham tekshirish
    if (form.confirmPassword && form.confirmPassword !== password) {
      errors.confirmPassword = 'Parollar mos kelmaydi'
    }
  }
)

// Confirm password validation
watch(
  () => form.confirmPassword,
  (confirmPassword) => {
    if (!confirmPassword) {
      errors.confirmPassword = 'Parolni tasdiqlang'
    } else if (confirmPassword !== form.password) {
      errors.confirmPassword = 'Parollar mos kelmaydi'
    } else {
      errors.confirmPassword = ''
    }
  }
)

// Umumiy validatsiya holati
watch(
  [() => errors.email, () => errors.password, () => errors.confirmPassword],
  ([emailErr, passErr, confirmErr]) => {
    isValid.value = !emailErr && !passErr && !confirmErr &&
                    form.email && form.password && form.confirmPassword
  }
)

function submit() {
  if (isValid.value) {
    console.log('Form yuborildi:', form)
    alert('Muvaffaqiyatli!')
  }
}
</script>

<template>
  <form @submit.prevent="submit" class="form">
    <h2>📝 Ro'yxatdan o'tish</h2>
    
    <div class="field">
      <label>Email:</label>
      <input 
        v-model="form.email" 
        type="email"
        :class="{ error: errors.email }"
      >
      <span v-if="errors.email" class="error-text">{{ errors.email }}</span>
    </div>
    
    <div class="field">
      <label>Parol:</label>
      <input 
        v-model="form.password" 
        type="password"
        :class="{ error: errors.password }"
      >
      <span v-if="errors.password" class="error-text">{{ errors.password }}</span>
    </div>
    
    <div class="field">
      <label>Parolni tasdiqlang:</label>
      <input 
        v-model="form.confirmPassword" 
        type="password"
        :class="{ error: errors.confirmPassword }"
      >
      <span v-if="errors.confirmPassword" class="error-text">
        {{ errors.confirmPassword }}
      </span>
    </div>
    
    <button type="submit" :disabled="!isValid">
      {{ isValid ? '✅ Ro\'yxatdan o\'tish' : '⏳ Formani to\'ldiring' }}
    </button>
  </form>
</template>

<style scoped>
.field {
  margin-bottom: 15px;
}

.field input.error {
  border-color: red;
}

.error-text {
  color: red;
  font-size: 12px;
}

button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
</style>
```


### watch Cleanup (Tozalash)

Ba'zan watch ichida **tozalash** kerak bo'ladi. Masalan:
- Oldingi API so'rovni bekor qilish
- Timer ni tozalash
- Event listener ni olib tashlash

```vue
<script setup>
import { ref, watch } from 'vue'

const userId = ref(1)
const userData = ref(null)

watch(userId, async (newId, oldId, onCleanup) => {
  // AbortController - API so'rovni bekor qilish uchun
  const controller = new AbortController()
  
  // Cleanup funksiya - KEYINGI watch ishlaganda chaqiriladi
  onCleanup(() => {
    console.log('Oldingi so\'rov bekor qilindi')
    controller.abort()
  })
  
  try {
    console.log(`User ${newId} yuklanmoqda...`)
    
    const response = await fetch(`/api/users/${newId}`, {
      signal: controller.signal  // Bekor qilish signali
    })
    
    userData.value = await response.json()
    console.log('User yuklandi:', userData.value)
    
  } catch (error) {
    if (error.name === 'AbortError') {
      console.log('So\'rov bekor qilindi (yangi so\'rov boshlandi)')
    } else {
      console.error('Xato:', error)
    }
  }
})

// Misol:
// 1. userId = 1 -> API so'rov boshlandi
// 2. userId = 2 (tez o'zgardi) -> Oldingi so'rov BEKOR, yangi so'rov boshlandi
// 3. Faqat userId = 2 ning natijasi keladi
</script>
```

### watch ni To'xtatish

```vue
<script setup>
import { ref, watch } from 'vue'

const count = ref(0)

// watch() funksiya qaytaradi - bu "stop" funksiya
const stopWatch = watch(count, (newValue) => {
  console.log('count:', newValue)
  
  // Shartli to'xtatish
  if (newValue >= 10) {
    console.log('10 ga yetdi, watch to\'xtatildi')
    stopWatch()  // Watch ni to'xtatish
  }
})

// Qo'lda to'xtatish
function stopWatching() {
  stopWatch()
  console.log('Watch qo\'lda to\'xtatildi')
}
</script>

<template>
  <div>
    <p>Count: {{ count }}</p>
    <button @click="count++">+1</button>
    <button @click="stopWatching">Watch ni to'xtat</button>
  </div>
</template>
```

---

## ⚡ 5. watchEffect() Batafsil

`watchEffect()` - `watch()` ning soddalashtirilgan versiyasi. U ishlatilgan barcha reactive qiymatlarni **avtomatik** kuzatadi.

### watch vs watchEffect

```vue
<script setup>
import { ref, watch, watchEffect } from 'vue'

const count = ref(0)
const name = ref('Ali')

// watch - ANIQ belgilash kerak
watch(count, (newCount) => {
  console.log('watch: count =', newCount)
})

// watchEffect - AVTOMATIK aniqlaydi
watchEffect(() => {
  // count va name ishlatilgan - ikkalasi ham kuzatiladi
  console.log('watchEffect: count =', count.value, ', name =', name.value)
})
</script>
```

### watchEffect Xususiyatlari

| Xususiyat | watch() | watchEffect() |
|-----------|---------|---------------|
| Dependency | Aniq belgilash | Avtomatik |
| Darhol ishlash | Yo'q (default) | Ha |
| oldValue | Bor | Yo'q |
| Lazy | Ha | Yo'q |

### Asosiy Sintaksis

```vue
<script setup>
import { ref, watchEffect } from 'vue'

const count = ref(0)
const multiplier = ref(2)

// Avtomatik count va multiplier ni kuzatadi
watchEffect(() => {
  const result = count.value * multiplier.value
  console.log(`${count.value} × ${multiplier.value} = ${result}`)
})

// Darhol ishlaydi: "0 × 2 = 0"
// count o'zgarganda: "1 × 2 = 2"
// multiplier o'zgarganda: "1 × 3 = 3"
</script>
```

### watchEffect bilan API Call

```vue
<script setup>
import { ref, watchEffect } from 'vue'

const userId = ref(1)
const postId = ref(1)
const data = ref(null)
const isLoading = ref(false)
const error = ref(null)

// userId YOKI postId o'zgarganda ishlaydi
watchEffect(async (onCleanup) => {
  const controller = new AbortController()
  onCleanup(() => controller.abort())
  
  isLoading.value = true
  error.value = null
  
  try {
    // userId va postId ishlatilgan - ikkalasi ham kuzatiladi
    const url = `/api/users/${userId.value}/posts/${postId.value}`
    
    const response = await fetch(url, {
      signal: controller.signal
    })
    
    data.value = await response.json()
  } catch (e) {
    if (e.name !== 'AbortError') {
      error.value = e.message
    }
  } finally {
    isLoading.value = false
  }
})
</script>

<template>
  <div>
    <div class="controls">
      <label>
        User ID:
        <input v-model.number="userId" type="number" min="1">
      </label>
      <label>
        Post ID:
        <input v-model.number="postId" type="number" min="1">
      </label>
    </div>
    
    <div v-if="isLoading">Yuklanmoqda...</div>
    <div v-else-if="error">Xato: {{ error }}</div>
    <div v-else-if="data">
      <pre>{{ JSON.stringify(data, null, 2) }}</pre>
    </div>
  </div>
</template>
```

### watchEffect bilan Document Title

```vue
<script setup>
import { ref, watchEffect } from 'vue'

const pageTitle = ref('Bosh sahifa')
const notificationCount = ref(0)

// Document title ni avtomatik yangilash
watchEffect(() => {
  if (notificationCount.value > 0) {
    document.title = `(${notificationCount.value}) ${pageTitle.value}`
  } else {
    document.title = pageTitle.value
  }
})

function addNotification() {
  notificationCount.value++
}

function clearNotifications() {
  notificationCount.value = 0
}

function changePage(title) {
  pageTitle.value = title
}
</script>

<template>
  <div>
    <h2>📄 Document Title Demo</h2>
    
    <p>Joriy title: {{ pageTitle }}</p>
    <p>Bildirishnomalar: {{ notificationCount }}</p>
    
    <div class="buttons">
      <button @click="addNotification">🔔 Bildirishnoma qo'sh</button>
      <button @click="clearNotifications">🗑️ Tozala</button>
    </div>
    
    <div class="pages">
      <button @click="changePage('Bosh sahifa')">🏠 Bosh sahifa</button>
      <button @click="changePage('Profil')">👤 Profil</button>
      <button @click="changePage('Sozlamalar')">⚙️ Sozlamalar</button>
    </div>
    
    <p class="note">
      Browser tab dagi title ga qarang!
    </p>
  </div>
</template>
```

### watchPostEffect va watchSyncEffect

Vue 3 da qisqa yozish uchun maxsus funksiyalar bor:

```vue
<script setup>
import { ref, watchEffect, watchPostEffect, watchSyncEffect } from 'vue'

const count = ref(0)

// Oddiy watchEffect (flush: 'pre' - default)
watchEffect(() => {
  console.log('pre:', count.value)
})

// watchPostEffect = watchEffect(..., { flush: 'post' })
// DOM yangilangandan KEYIN ishlaydi
watchPostEffect(() => {
  console.log('post:', count.value)
  // DOM elementlariga xavfsiz kirish mumkin
  const el = document.querySelector('#count')
  console.log('DOM:', el?.textContent)
})

// watchSyncEffect = watchEffect(..., { flush: 'sync' })
// Sinxron ishlaydi (ehtiyot bo'ling - performance!)
watchSyncEffect(() => {
  console.log('sync:', count.value)
})
</script>
```

---

## ⚖️ 6. watch vs watchEffect vs computed

### Qachon Qaysi Birini Ishlatish?

```
┌─────────────────────────────────────────────────────────────┐
│                    QIYMAT HISOBLASH KERAKMI?                │
│                                                             │
│                           ↓                                 │
│                    ┌─────────────┐                          │
│                    │     HA      │ ──→ computed()           │
│                    └─────────────┘                          │
│                           │                                 │
│                          YO'Q                               │
│                           ↓                                 │
│              ┌───────────────────────┐                      │
│              │ SIDE EFFECT KERAKMI?  │                      │
│              └───────────────────────┘                      │
│                           │                                 │
│                          HA                                 │
│                           ↓                                 │
│         ┌─────────────────────────────────┐                 │
│         │ QAYSI QIYMATLAR KUZATILSIN?     │                 │
│         └─────────────────────────────────┘                 │
│                    ↓              ↓                         │
│              ┌─────────┐    ┌──────────┐                    │
│              │  ANIQ   │    │ AVTOMATIK│                    │
│              └─────────┘    └──────────┘                    │
│                   │              │                          │
│                   ↓              ↓                          │
│              watch()      watchEffect()                     │
└─────────────────────────────────────────────────────────────┘
```

### Amaliy Misollar

```vue
<script setup>
import { ref, computed, watch, watchEffect } from 'vue'

const price = ref(100)
const quantity = ref(2)
const discount = ref(10)

// ✅ computed - QIYMAT HISOBLASH
const total = computed(() => {
  const subtotal = price.value * quantity.value
  return subtotal - (subtotal * discount.value / 100)
})

// ✅ watch - ANIQ dependency, oldValue kerak
watch(total, (newTotal, oldTotal) => {
  console.log(`Jami o'zgardi: ${oldTotal} -> ${newTotal}`)
  
  // Analytics ga yuborish
  analytics.track('price_changed', {
    from: oldTotal,
    to: newTotal
  })
})

// ✅ watchEffect - KO'P dependency, avtomatik
watchEffect(() => {
  // price, quantity, discount - hammasi kuzatiladi
  console.log(`Narx: ${price.value}, Miqdor: ${quantity.value}, Chegirma: ${discount.value}%`)
})

// ❌ XATO - computed da side effect
const badComputed = computed(() => {
  console.log('Bu yomon!')  // Side effect - computed da bo'lmasligi kerak!
  localStorage.setItem('price', price.value)  // Bu ham side effect!
  return price.value * 2
})
</script>
```

### Xulosa Jadval

| Vaziyat | Tanlash | Sabab |
|---------|---------|-------|
| Qiymat hisoblash | `computed` | Cache, toza kod |
| API call | `watch` / `watchEffect` | Async side effect |
| LocalStorage | `watch` | Side effect |
| Form validation | `watch` | Aniq control |
| Document title | `watchEffect` | Oddiy side effect |
| Analytics | `watch` | oldValue kerak |
| Console.log (debug) | `watchEffect` | Tez yozish |

---

## 🚀 7. Advanced Patterns

### Pattern 1: Composable bilan watch

```javascript
// composables/useDebounce.js
import { ref, watch } from 'vue'

export function useDebounce(source, delay = 300) {
  const debounced = ref(source.value)
  let timeout = null
  
  watch(source, (newValue) => {
    if (timeout) clearTimeout(timeout)
    
    timeout = setTimeout(() => {
      debounced.value = newValue
    }, delay)
  })
  
  return debounced
}

// Ishlatish
import { ref } from 'vue'
import { useDebounce } from './composables/useDebounce'

const searchQuery = ref('')
const debouncedQuery = useDebounce(searchQuery, 500)

// searchQuery tez o'zgaradi
// debouncedQuery 500ms dan keyin o'zgaradi
```

### Pattern 2: Conditional Watch

```vue
<script setup>
import { ref, watch } from 'vue'

const isEnabled = ref(true)
const count = ref(0)

// Shartli watch
watch(
  count,
  (newCount) => {
    if (!isEnabled.value) return  // Disabled bo'lsa, hech narsa qilma
    
    console.log('Count:', newCount)
  }
)

// Yoki watch ni to'xtatish/boshlash
let stopWatch = null

function enableWatch() {
  if (stopWatch) return  // Allaqachon ishlayapti
  
  stopWatch = watch(count, (newCount) => {
    console.log('Count:', newCount)
  })
}

function disableWatch() {
  if (stopWatch) {
    stopWatch()
    stopWatch = null
  }
}
</script>
```

### Pattern 3: Watch bilan History

```vue
<script setup>
import { ref, watch } from 'vue'

const value = ref('')
const history = ref([])
const historyIndex = ref(-1)

// O'zgarishlarni history ga saqlash
watch(value, (newValue, oldValue) => {
  // Undo/Redo dan kelgan o'zgarish bo'lmasa
  if (historyIndex.value === history.value.length - 1 || historyIndex.value === -1) {
    history.value.push(newValue)
    historyIndex.value = history.value.length - 1
  }
})

function undo() {
  if (historyIndex.value > 0) {
    historyIndex.value--
    value.value = history.value[historyIndex.value]
  }
}

function redo() {
  if (historyIndex.value < history.value.length - 1) {
    historyIndex.value++
    value.value = history.value[historyIndex.value]
  }
}

const canUndo = computed(() => historyIndex.value > 0)
const canRedo = computed(() => historyIndex.value < history.value.length - 1)
</script>

<template>
  <div>
    <input v-model="value" placeholder="Yozing...">
    
    <div class="controls">
      <button @click="undo" :disabled="!canUndo">↩️ Undo</button>
      <button @click="redo" :disabled="!canRedo">↪️ Redo</button>
    </div>
    
    <p>History: {{ history.join(' → ') }}</p>
    <p>Index: {{ historyIndex }}</p>
  </div>
</template>
```


---

## ❌ 8. Xatolar va Yechimlar

### Xato 1: Computed da Side Effect

```javascript
// ❌ XATO - computed da side effect bo'lmasligi kerak!
const badComputed = computed(() => {
  console.log('Hisoblanmoqda...')  // Side effect!
  localStorage.setItem('value', value.value)  // Side effect!
  fetch('/api/log')  // Side effect!
  return value.value * 2
})

// ✅ TO'G'RI - watch ishlatish
const goodComputed = computed(() => value.value * 2)

watch(goodComputed, (newValue) => {
  console.log('Hisoblanmoqda...')
  localStorage.setItem('value', newValue)
})
```

### Xato 2: Computed da Async

```javascript
// ❌ XATO - computed async bo'lmaydi!
const badComputed = computed(async () => {
  const response = await fetch('/api/data')
  return response.json()
})

// ✅ TO'G'RI - watch yoki watchEffect ishlatish
const data = ref(null)

watchEffect(async () => {
  const response = await fetch('/api/data')
  data.value = await response.json()
})
```

### Xato 3: watch da Cheksiz Loop

```javascript
// ❌ XATO - cheksiz loop!
const count = ref(0)

watch(count, (newCount) => {
  count.value = newCount + 1  // Bu yana watch ni trigger qiladi!
  // count o'zgaradi -> watch ishlaydi -> count o'zgaradi -> ...
})

// ✅ TO'G'RI - shartli o'zgartirish
watch(count, (newCount) => {
  if (newCount < 10) {
    count.value = newCount + 1
  }
})

// ✅ TO'G'RI - boshqa ref ni o'zgartirish
const doubleCount = ref(0)

watch(count, (newCount) => {
  doubleCount.value = newCount * 2  // Bu OK - boshqa ref
})
```

### Xato 4: watchEffect da Dependency Yo'qolishi

```javascript
// ❌ XATO - shartli dependency
const showDetails = ref(false)
const userId = ref(1)

watchEffect(() => {
  if (showDetails.value) {
    // userId faqat showDetails true bo'lganda o'qiladi
    // Agar showDetails false bo'lsa, userId kuzatilMAYDI!
    console.log('User:', userId.value)
  }
})

// ✅ TO'G'RI - barcha dependency larni oldin o'qish
watchEffect(() => {
  const show = showDetails.value
  const id = userId.value  // Doimo o'qiladi
  
  if (show) {
    console.log('User:', id)
  }
})
```

### Xato 5: Memory Leak - Watch ni to'xtatmaslik

```javascript
// ❌ XATO - component unmount bo'lganda watch davom etadi
import { ref, watch, onMounted } from 'vue'

onMounted(() => {
  const externalData = ref(null)
  
  // Bu watch component unmount bo'lganda ham ishlayveradi!
  watch(externalData, () => {
    console.log('Data changed')
  })
})

// ✅ TO'G'RI - setup ichida watch yaratish (avtomatik cleanup)
const externalData = ref(null)

// setup ichida yaratilgan watch avtomatik to'xtatiladi
watch(externalData, () => {
  console.log('Data changed')
})

// ✅ TO'G'RI - qo'lda to'xtatish
import { onUnmounted } from 'vue'

const stopWatch = watch(externalData, () => {
  console.log('Data changed')
})

onUnmounted(() => {
  stopWatch()
})
```

---

## 📝 9. Amaliy Mashqlar

### Mashq 1: Narx Kalkulyatori (Oson)

**Vazifa:** Mahsulot narxi kalkulyatori yarating:
- Narx va miqdor kiritish
- Chegirma foizi kiritish
- Subtotal, chegirma summasi va jami narxni computed bilan hisoblash

<details>
<summary>📖 Yechimni ko'rish</summary>

```vue
<script setup>
import { ref, computed } from 'vue'

const price = ref(50000)
const quantity = ref(1)
const discountPercent = ref(0)

const subtotal = computed(() => price.value * quantity.value)

const discountAmount = computed(() => 
  subtotal.value * (discountPercent.value / 100)
)

const total = computed(() => subtotal.value - discountAmount.value)

const formattedTotal = computed(() => 
  new Intl.NumberFormat('uz-UZ').format(total.value) + ' so\'m'
)
</script>

<template>
  <div class="calculator">
    <h2>💰 Narx Kalkulyatori</h2>
    
    <div class="field">
      <label>Narx (so'm):</label>
      <input v-model.number="price" type="number" min="0">
    </div>
    
    <div class="field">
      <label>Miqdor:</label>
      <input v-model.number="quantity" type="number" min="1">
    </div>
    
    <div class="field">
      <label>Chegirma (%):</label>
      <input v-model.number="discountPercent" type="number" min="0" max="100">
    </div>
    
    <hr>
    
    <div class="results">
      <p>Subtotal: {{ subtotal.toLocaleString() }} so'm</p>
      <p>Chegirma: -{{ discountAmount.toLocaleString() }} so'm</p>
      <p class="total">Jami: {{ formattedTotal }}</p>
    </div>
  </div>
</template>

<style scoped>
.calculator {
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
}

.field input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
}

.total {
  font-size: 24px;
  font-weight: bold;
  color: #27ae60;
}
</style>
```

</details>

### Mashq 2: Auto-Save Form (O'rta)

**Vazifa:** Avtomatik saqlanadigan forma yarating:
- Ism, email, bio maydonlari
- Har bir o'zgarishda LocalStorage ga saqlash (watch bilan)
- Sahifa yangilanganda ma'lumotlar saqlanib qolsin
- "Oxirgi saqlangan" vaqtini ko'rsatish

<details>
<summary>📖 Yechimni ko'rish</summary>

```vue
<script setup>
import { reactive, ref, watch, onMounted } from 'vue'

const form = reactive({
  name: '',
  email: '',
  bio: ''
})

const lastSaved = ref(null)
const isSaving = ref(false)

// LocalStorage dan yuklash
onMounted(() => {
  const saved = localStorage.getItem('user-form')
  if (saved) {
    const data = JSON.parse(saved)
    form.name = data.name || ''
    form.email = data.email || ''
    form.bio = data.bio || ''
    lastSaved.value = data.savedAt
  }
})

// O'zgarishlarni kuzatish va saqlash
watch(
  form,
  (newForm) => {
    isSaving.value = true
    
    // Debounce - 500ms kutish
    setTimeout(() => {
      const data = {
        ...newForm,
        savedAt: new Date().toLocaleString('uz-UZ')
      }
      
      localStorage.setItem('user-form', JSON.stringify(data))
      lastSaved.value = data.savedAt
      isSaving.value = false
      
      console.log('Saqlandi:', data)
    }, 500)
  },
  { deep: true }
)

function clearForm() {
  form.name = ''
  form.email = ''
  form.bio = ''
  localStorage.removeItem('user-form')
  lastSaved.value = null
}
</script>

<template>
  <div class="auto-save-form">
    <h2>📝 Auto-Save Form</h2>
    
    <div class="status">
      <span v-if="isSaving">💾 Saqlanmoqda...</span>
      <span v-else-if="lastSaved">✅ Oxirgi saqlangan: {{ lastSaved }}</span>
      <span v-else>📝 Hali saqlanmagan</span>
    </div>
    
    <div class="field">
      <label>Ism:</label>
      <input v-model="form.name" type="text" placeholder="Ismingiz">
    </div>
    
    <div class="field">
      <label>Email:</label>
      <input v-model="form.email" type="email" placeholder="email@example.com">
    </div>
    
    <div class="field">
      <label>Bio:</label>
      <textarea v-model="form.bio" placeholder="O'zingiz haqingizda..." rows="4"></textarea>
    </div>
    
    <button @click="clearForm" class="clear-btn">🗑️ Tozalash</button>
    
    <p class="note">
      Ma'lumotlar avtomatik saqlanadi. Sahifani yangilang va tekshiring!
    </p>
  </div>
</template>

<style scoped>
.auto-save-form {
  max-width: 500px;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 10px;
}

.status {
  padding: 10px;
  background: #f0f0f0;
  border-radius: 5px;
  margin-bottom: 20px;
  text-align: center;
}

.field {
  margin-bottom: 15px;
}

.field label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

.field input,
.field textarea {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
}

.clear-btn {
  width: 100%;
  padding: 10px;
  background: #e74c3c;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

.note {
  margin-top: 15px;
  color: #666;
  font-size: 14px;
  text-align: center;
}
</style>
```

</details>

### Mashq 3: Real-time Search (Qiyin)

**Vazifa:** Real-time qidiruv yarating:
- Qidiruv maydoni
- Debounced search (300ms)
- Loading holati
- Natijalarni ko'rsatish
- Qidiruv tarixini saqlash

<details>
<summary>📖 Yechimni ko'rish</summary>

```vue
<script setup>
import { ref, watch, computed } from 'vue'

const searchQuery = ref('')
const searchResults = ref([])
const isLoading = ref(false)
const error = ref(null)
const searchHistory = ref([])

// Mock data
const allItems = [
  { id: 1, name: 'Vue.js', category: 'Framework' },
  { id: 2, name: 'React', category: 'Library' },
  { id: 3, name: 'Angular', category: 'Framework' },
  { id: 4, name: 'Svelte', category: 'Compiler' },
  { id: 5, name: 'Next.js', category: 'Framework' },
  { id: 6, name: 'Nuxt.js', category: 'Framework' },
  { id: 7, name: 'TypeScript', category: 'Language' },
  { id: 8, name: 'JavaScript', category: 'Language' }
]

// Debounce timeout
let debounceTimeout = null

// Debounced search
watch(searchQuery, (query) => {
  // Oldingi timeout ni bekor qilish
  if (debounceTimeout) {
    clearTimeout(debounceTimeout)
  }
  
  // Bo'sh query
  if (!query.trim()) {
    searchResults.value = []
    isLoading.value = false
    return
  }
  
  isLoading.value = true
  
  // 300ms debounce
  debounceTimeout = setTimeout(() => {
    performSearch(query)
  }, 300)
})

async function performSearch(query) {
  try {
    // Simulate API delay
    await new Promise(resolve => setTimeout(resolve, 500))
    
    // Filter items
    const results = allItems.filter(item =>
      item.name.toLowerCase().includes(query.toLowerCase()) ||
      item.category.toLowerCase().includes(query.toLowerCase())
    )
    
    searchResults.value = results
    
    // Tarixga qo'shish (dublikat bo'lmasa)
    if (!searchHistory.value.includes(query)) {
      searchHistory.value.unshift(query)
      // Faqat oxirgi 5 ta
      if (searchHistory.value.length > 5) {
        searchHistory.value.pop()
      }
    }
    
    error.value = null
  } catch (e) {
    error.value = e.message
    searchResults.value = []
  } finally {
    isLoading.value = false
  }
}

function searchFromHistory(query) {
  searchQuery.value = query
}

function clearHistory() {
  searchHistory.value = []
}

// Natijalar soni
const resultCount = computed(() => searchResults.value.length)
</script>

<template>
  <div class="search-app">
    <h2>🔍 Real-time Search</h2>
    
    <!-- Search input -->
    <div class="search-box">
      <input 
        v-model="searchQuery"
        type="search"
        placeholder="Qidirish... (Vue, React, Framework...)"
      >
      <span v-if="isLoading" class="loading">⏳</span>
    </div>
    
    <!-- Search history -->
    <div v-if="searchHistory.length > 0" class="history">
      <div class="history-header">
        <span>📜 Tarix:</span>
        <button @click="clearHistory">Tozalash</button>
      </div>
      <div class="history-items">
        <button 
          v-for="item in searchHistory" 
          :key="item"
          @click="searchFromHistory(item)"
        >
          {{ item }}
        </button>
      </div>
    </div>
    
    <!-- Error -->
    <div v-if="error" class="error">
      ❌ {{ error }}
    </div>
    
    <!-- Results -->
    <div v-else-if="searchResults.length > 0" class="results">
      <p class="count">{{ resultCount }} ta natija topildi</p>
      
      <div v-for="item in searchResults" :key="item.id" class="result-item">
        <strong>{{ item.name }}</strong>
        <span class="category">{{ item.category }}</span>
      </div>
    </div>
    
    <!-- No results -->
    <div v-else-if="searchQuery && !isLoading" class="no-results">
      😕 Hech narsa topilmadi
    </div>
    
    <!-- Initial state -->
    <div v-else-if="!searchQuery" class="initial">
      👆 Qidirish uchun yozing
    </div>
  </div>
</template>

<style scoped>
.search-app {
  max-width: 500px;
  padding: 20px;
}

.search-box {
  position: relative;
  margin-bottom: 20px;
}

.search-box input {
  width: 100%;
  padding: 15px;
  padding-right: 40px;
  font-size: 16px;
  border: 2px solid #ddd;
  border-radius: 10px;
}

.search-box input:focus {
  border-color: #3498db;
  outline: none;
}

.search-box .loading {
  position: absolute;
  right: 15px;
  top: 50%;
  transform: translateY(-50%);
}

.history {
  margin-bottom: 20px;
  padding: 10px;
  background: #f9f9f9;
  border-radius: 5px;
}

.history-header {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
}

.history-header button {
  background: none;
  border: none;
  color: #e74c3c;
  cursor: pointer;
}

.history-items {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
}

.history-items button {
  padding: 5px 10px;
  background: #fff;
  border: 1px solid #ddd;
  border-radius: 15px;
  cursor: pointer;
}

.history-items button:hover {
  background: #3498db;
  color: white;
}

.results {
  margin-top: 20px;
}

.count {
  color: #666;
  margin-bottom: 10px;
}

.result-item {
  display: flex;
  justify-content: space-between;
  padding: 15px;
  border: 1px solid #eee;
  border-radius: 5px;
  margin-bottom: 10px;
}

.category {
  background: #e8f5e9;
  padding: 2px 8px;
  border-radius: 10px;
  font-size: 12px;
}

.no-results,
.initial,
.error {
  text-align: center;
  padding: 40px;
  color: #666;
}

.error {
  color: #e74c3c;
}
</style>
```

</details>

---

## 📊 10. Xulosa

### Asosiy Tushunchalar

1. **computed()** - qiymat hisoblash, cache bilan
2. **watch()** - aniq dependency, side effect uchun
3. **watchEffect()** - avtomatik dependency, oddiy side effect uchun
4. **Writable computed** - getter/setter bilan ikki tomonlama

### Qachon Qaysi?

| Vaziyat | Tanlash |
|---------|---------|
| Qiymat hisoblash | `computed` |
| API call | `watch` / `watchEffect` |
| LocalStorage | `watch` |
| Form validation | `watch` |
| Document title | `watchEffect` |
| oldValue kerak | `watch` |
| Ko'p dependency | `watchEffect` |

### Eslab Qoling

```javascript
// computed - QIYMAT qaytaradi
const doubled = computed(() => count.value * 2)

// watch - SIDE EFFECT bajaradi
watch(count, (newVal) => {
  console.log(newVal)  // Side effect
})

// watchEffect - AVTOMATIK kuzatadi
watchEffect(() => {
  console.log(count.value)  // count avtomatik kuzatiladi
})
```

---

## 🔗 Keyingi Mavzu

[03-Kun: Template Syntax va Rendering →](./03-template-syntax.md)

---

## 📚 Qo'shimcha Resurslar

- [Vue.js Official - Computed Properties](https://vuejs.org/guide/essentials/computed.html)
- [Vue.js Official - Watchers](https://vuejs.org/guide/essentials/watchers.html)
- [Vue.js Official - Reactivity in Depth](https://vuejs.org/guide/extras/reactivity-in-depth.html)
