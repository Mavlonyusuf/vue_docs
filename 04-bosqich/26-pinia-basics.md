# 📘 26-Kun: Pinia - State Management Asoslari

## 🎯 Bugungi Maqsad

Bugun Pinia ni o'rganamiz - Vue 3 uchun rasmiy state management kutubxonasi. Bu mavzu juda muhim, chunki katta ilovalarda ma'lumotlarni boshqarish murakkablashadi.

---

## 🤔 State Management Nima? Oddiy Tilda

### Muammo: Props Drilling

Tasavvur qiling, sizda 5 qavatli bino bor. 1-qavatda "kalit" bor, 5-qavatga olib chiqish kerak:

```
Oddiy usul (Props Drilling):
┌─────────────────────────────────────┐
│ 1-qavat: Kalit bor                  │
│    ↓ props orqali uzatish           │
│ 2-qavat: Kalitni oldi, keyingiga    │
│    ↓ props orqali uzatish           │
│ 3-qavat: Kalitni oldi, keyingiga    │
│    ↓ props orqali uzatish           │
│ 4-qavat: Kalitni oldi, keyingiga    │
│    ↓ props orqali uzatish           │
│ 5-qavat: Nihoyat kalit keldi! 😫    │
└─────────────────────────────────────┘

Muammo: Har bir qavat kalitni bilishi kerak,
hatto ishlatmasa ham!
```

### Yechim: Markaziy Ombor (Store)

```
Pinia bilan:
┌─────────────────────────────────────┐
│         🏪 STORE (Ombor)            │
│         Kalit shu yerda             │
│              ↑ ↓                    │
│    ┌─────────┴─────────┐            │
│    ↓                   ↓            │
│ 1-qavat            5-qavat          │
│ (kerak emas)       (to'g'ridan-     │
│                     to'g'ri oladi)  │
└─────────────────────────────────────┘

Yechim: Har qanday component to'g'ridan-to'g'ri
store dan ma'lumot oladi!
```

### Real Hayotdan Misol

**Savdo do'koni:**
- 🏪 **Store** = Ombor (barcha mahsulotlar shu yerda)
- 📦 **State** = Ombordagi mahsulotlar
- 🔍 **Getters** = Mahsulotlarni saralash/filtrlash
- 🛒 **Actions** = Mahsulot qo'shish/o'chirish

---

## 🛠️ Pinia O'rnatish

### 1-Qadam: O'rnatish

```bash
npm install pinia
```

### 2-Qadam: Ilovaga Ulash

```javascript
// src/main.js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'
import router from './router'

const app = createApp(App)

// Pinia yaratish va ulash
const pinia = createPinia()
app.use(pinia)

app.use(router)
app.mount('#app')
```

---

## 🏪 Birinchi Store Yaratish

Pinia da store yaratishning 2 usuli bor:
1. **Options Store** - Vue 2 Options API ga o'xshash
2. **Setup Store** - Vue 3 Composition API ga o'xshash (tavsiya etiladi)

### Setup Store (Tavsiya Etiladi)


```javascript
// src/stores/counter.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

// defineStore(id, setupFunction)
// id - store ning noyob nomi (DevTools da ko'rinadi)
export const useCounterStore = defineStore('counter', () => {
  // ═══════════════════════════════════════════
  // 📦 STATE - Ma'lumotlar (ref yoki reactive)
  // ═══════════════════════════════════════════
  const count = ref(0)
  const name = ref('Counter')
  
  // ═══════════════════════════════════════════
  // 🔍 GETTERS - Hisoblangan qiymatlar (computed)
  // ═══════════════════════════════════════════
  const doubleCount = computed(() => count.value * 2)
  const tripleCount = computed(() => count.value * 3)
  
  // Boshqa getter ga bog'liq getter
  const totalCount = computed(() => doubleCount.value + tripleCount.value)
  
  // ═══════════════════════════════════════════
  // 🎬 ACTIONS - Funksiyalar (state ni o'zgartiradi)
  // ═══════════════════════════════════════════
  function increment() {
    count.value++
  }
  
  function decrement() {
    count.value--
  }
  
  function incrementBy(amount) {
    count.value += amount
  }
  
  function reset() {
    count.value = 0
  }
  
  // Async action
  async function incrementAsync() {
    // 1 soniya kutish
    await new Promise(resolve => setTimeout(resolve, 1000))
    count.value++
  }
  
  // ═══════════════════════════════════════════
  // 📤 RETURN - Tashqariga chiqariladigan narsalar
  // ═══════════════════════════════════════════
  return {
    // State
    count,
    name,
    
    // Getters
    doubleCount,
    tripleCount,
    totalCount,
    
    // Actions
    increment,
    decrement,
    incrementBy,
    reset,
    incrementAsync
  }
})
```

### Options Store (Alternativ)

```javascript
// src/stores/counter-options.js
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', {
  // State - funksiya qaytaradi
  state: () => ({
    count: 0,
    name: 'Counter'
  }),
  
  // Getters - computed properties
  getters: {
    doubleCount: (state) => state.count * 2,
    
    // Boshqa getter ishlatish
    tripleCount() {
      return this.count * 3
    }
  },
  
  // Actions - methods
  actions: {
    increment() {
      this.count++
    },
    
    async incrementAsync() {
      await new Promise(resolve => setTimeout(resolve, 1000))
      this.count++
    }
  }
})
```

---

## 🔌 Store dan Foydalanish

### Asosiy Ishlatish

```vue
<!-- src/components/Counter.vue -->
<script setup>
import { useCounterStore } from '@/stores/counter'

// Store ni chaqirish
const counterStore = useCounterStore()

// Endi counterStore orqali hamma narsaga kirish mumkin:
// - counterStore.count (state)
// - counterStore.doubleCount (getter)
// - counterStore.increment() (action)
</script>

<template>
  <div class="counter">
    <h2>{{ counterStore.name }}</h2>
    
    <!-- State -->
    <p class="count">{{ counterStore.count }}</p>
    
    <!-- Getters -->
    <div class="getters">
      <span>x2: {{ counterStore.doubleCount }}</span>
      <span>x3: {{ counterStore.tripleCount }}</span>
    </div>
    
    <!-- Actions -->
    <div class="actions">
      <button @click="counterStore.decrement">➖</button>
      <button @click="counterStore.increment">➕</button>
      <button @click="counterStore.reset">🔄</button>
      <button @click="counterStore.incrementBy(10)">+10</button>
    </div>
  </div>
</template>

<style scoped>
.counter {
  text-align: center;
  padding: 2rem;
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}

.count {
  font-size: 4rem;
  font-weight: bold;
  color: #42b883;
  margin: 1rem 0;
}

.getters {
  display: flex;
  justify-content: center;
  gap: 2rem;
  margin-bottom: 1rem;
  color: #666;
}

.actions {
  display: flex;
  justify-content: center;
  gap: 0.5rem;
}

.actions button {
  padding: 0.75rem 1.5rem;
  font-size: 1.2rem;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  background: #f0f0f0;
  transition: all 0.2s;
}

.actions button:hover {
  background: #42b883;
  color: white;
}
</style>
```

### storeToRefs - Reactivity Saqlash

**Muammo:**
```javascript
// ❌ YOMON - Reactivity yo'qoladi!
const { count, doubleCount } = counterStore

// count o'zgarganda, template yangilanmaydi!
```

**Yechim:**
```vue
<script setup>
import { storeToRefs } from 'pinia'
import { useCounterStore } from '@/stores/counter'

const counterStore = useCounterStore()

// ✅ YAXSHI - storeToRefs bilan reactivity saqlanadi
const { count, doubleCount, name } = storeToRefs(counterStore)

// Actions uchun storeToRefs KERAK EMAS
// Ular oddiy funksiyalar
const { increment, decrement, reset } = counterStore
</script>

<template>
  <div>
    <!-- Endi to'g'ridan-to'g'ri ishlatish mumkin -->
    <p>{{ count }}</p>
    <p>{{ doubleCount }}</p>
    
    <button @click="increment">+</button>
    <button @click="decrement">-</button>
  </div>
</template>
```


---

## 🛒 Amaliy Misol: Shopping Cart Store

Haqiqiy loyihaga o'xshash savat (cart) store yaratamiz:

```javascript
// src/stores/cart.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useCartStore = defineStore('cart', () => {
  // ═══════════════════════════════════════════
  // 📦 STATE
  // ═══════════════════════════════════════════
  const items = ref([])
  const isLoading = ref(false)
  const error = ref(null)
  
  // ═══════════════════════════════════════════
  // 🔍 GETTERS
  // ═══════════════════════════════════════════
  
  // Savatdagi mahsulotlar soni
  const itemCount = computed(() => {
    return items.value.reduce((total, item) => total + item.quantity, 0)
  })
  
  // Jami narx
  const totalPrice = computed(() => {
    return items.value.reduce((total, item) => {
      return total + (item.price * item.quantity)
    }, 0)
  })
  
  // Formatlangan narx
  const formattedTotal = computed(() => {
    return new Intl.NumberFormat('uz-UZ', {
      style: 'currency',
      currency: 'UZS'
    }).format(totalPrice.value)
  })
  
  // Savat bo'shmi?
  const isEmpty = computed(() => items.value.length === 0)
  
  // Mahsulot savatda bormi?
  const isInCart = computed(() => {
    return (productId) => items.value.some(item => item.id === productId)
  })
  
  // Mahsulot miqdorini olish
  const getItemQuantity = computed(() => {
    return (productId) => {
      const item = items.value.find(item => item.id === productId)
      return item ? item.quantity : 0
    }
  })
  
  // ═══════════════════════════════════════════
  // 🎬 ACTIONS
  // ═══════════════════════════════════════════
  
  // Mahsulot qo'shish
  function addItem(product) {
    const existingItem = items.value.find(item => item.id === product.id)
    
    if (existingItem) {
      // Mavjud bo'lsa, miqdorni oshir
      existingItem.quantity++
    } else {
      // Yangi mahsulot qo'sh
      items.value.push({
        id: product.id,
        name: product.name,
        price: product.price,
        image: product.image,
        quantity: 1
      })
    }
  }
  
  // Mahsulot o'chirish
  function removeItem(productId) {
    const index = items.value.findIndex(item => item.id === productId)
    if (index > -1) {
      items.value.splice(index, 1)
    }
  }
  
  // Miqdorni o'zgartirish
  function updateQuantity(productId, quantity) {
    const item = items.value.find(item => item.id === productId)
    
    if (item) {
      if (quantity <= 0) {
        removeItem(productId)
      } else {
        item.quantity = quantity
      }
    }
  }
  
  // Miqdorni oshirish
  function incrementQuantity(productId) {
    const item = items.value.find(item => item.id === productId)
    if (item) {
      item.quantity++
    }
  }
  
  // Miqdorni kamaytirish
  function decrementQuantity(productId) {
    const item = items.value.find(item => item.id === productId)
    if (item) {
      if (item.quantity > 1) {
        item.quantity--
      } else {
        removeItem(productId)
      }
    }
  }
  
  // Savatni tozalash
  function clearCart() {
    items.value = []
  }
  
  // Buyurtma berish (async)
  async function checkout() {
    if (isEmpty.value) {
      throw new Error('Savat bo\'sh!')
    }
    
    isLoading.value = true
    error.value = null
    
    try {
      // API ga so'rov (simulatsiya)
      await new Promise(resolve => setTimeout(resolve, 2000))
      
      // Muvaffaqiyatli
      const orderId = Math.random().toString(36).substr(2, 9)
      
      // Savatni tozalash
      clearCart()
      
      return {
        success: true,
        orderId,
        message: 'Buyurtma muvaffaqiyatli qabul qilindi!'
      }
    } catch (e) {
      error.value = e.message
      throw e
    } finally {
      isLoading.value = false
    }
  }
  
  // ═══════════════════════════════════════════
  // 📤 RETURN
  // ═══════════════════════════════════════════
  return {
    // State
    items,
    isLoading,
    error,
    
    // Getters
    itemCount,
    totalPrice,
    formattedTotal,
    isEmpty,
    isInCart,
    getItemQuantity,
    
    // Actions
    addItem,
    removeItem,
    updateQuantity,
    incrementQuantity,
    decrementQuantity,
    clearCart,
    checkout
  }
})
```

### Cart Component

```vue
<!-- src/components/ShoppingCart.vue -->
<script setup>
import { storeToRefs } from 'pinia'
import { useCartStore } from '@/stores/cart'

const cartStore = useCartStore()
const { 
  items, 
  itemCount, 
  formattedTotal, 
  isEmpty, 
  isLoading 
} = storeToRefs(cartStore)

const { 
  incrementQuantity, 
  decrementQuantity, 
  removeItem, 
  clearCart,
  checkout 
} = cartStore

async function handleCheckout() {
  try {
    const result = await checkout()
    alert(`✅ ${result.message}\nBuyurtma ID: ${result.orderId}`)
  } catch (error) {
    alert(`❌ Xatolik: ${error.message}`)
  }
}
</script>

<template>
  <div class="shopping-cart">
    <div class="cart-header">
      <h2>🛒 Savat</h2>
      <span class="badge" v-if="itemCount > 0">{{ itemCount }}</span>
    </div>
    
    <!-- Bo'sh savat -->
    <div v-if="isEmpty" class="empty-cart">
      <p>😔 Savat bo'sh</p>
      <RouterLink to="/products" class="shop-link">
        🛍️ Xarid qilish
      </RouterLink>
    </div>
    
    <!-- Mahsulotlar ro'yxati -->
    <div v-else class="cart-items">
      <div 
        v-for="item in items" 
        :key="item.id" 
        class="cart-item"
      >
        <img :src="item.image" :alt="item.name" class="item-image" />
        
        <div class="item-info">
          <h3>{{ item.name }}</h3>
          <p class="item-price">{{ item.price.toLocaleString() }} so'm</p>
        </div>
        
        <div class="quantity-controls">
          <button @click="decrementQuantity(item.id)">➖</button>
          <span>{{ item.quantity }}</span>
          <button @click="incrementQuantity(item.id)">➕</button>
        </div>
        
        <p class="item-total">
          {{ (item.price * item.quantity).toLocaleString() }} so'm
        </p>
        
        <button @click="removeItem(item.id)" class="remove-btn">
          🗑️
        </button>
      </div>
      
      <!-- Jami -->
      <div class="cart-footer">
        <div class="total">
          <span>Jami:</span>
          <strong>{{ formattedTotal }}</strong>
        </div>
        
        <div class="cart-actions">
          <button @click="clearCart" class="clear-btn">
            🗑️ Tozalash
          </button>
          
          <button 
            @click="handleCheckout" 
            class="checkout-btn"
            :disabled="isLoading"
          >
            {{ isLoading ? '⏳ Kutilmoqda...' : '💳 Buyurtma berish' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.shopping-cart {
  background: white;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  overflow: hidden;
}

.cart-header {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 1rem 1.5rem;
  background: #f5f5f5;
  border-bottom: 1px solid #eee;
}

.badge {
  background: #42b883;
  color: white;
  padding: 0.25rem 0.5rem;
  border-radius: 20px;
  font-size: 0.8rem;
}

.empty-cart {
  padding: 3rem;
  text-align: center;
}

.shop-link {
  display: inline-block;
  margin-top: 1rem;
  padding: 0.75rem 1.5rem;
  background: #42b883;
  color: white;
  text-decoration: none;
  border-radius: 8px;
}

.cart-items {
  padding: 1rem;
}

.cart-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  border-bottom: 1px solid #eee;
}

.item-image {
  width: 60px;
  height: 60px;
  object-fit: cover;
  border-radius: 8px;
}

.item-info {
  flex: 1;
}

.item-info h3 {
  margin: 0;
  font-size: 1rem;
}

.item-price {
  color: #666;
  font-size: 0.9rem;
}

.quantity-controls {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.quantity-controls button {
  width: 30px;
  height: 30px;
  border: none;
  border-radius: 50%;
  background: #f0f0f0;
  cursor: pointer;
}

.item-total {
  font-weight: bold;
  min-width: 100px;
  text-align: right;
}

.remove-btn {
  background: none;
  border: none;
  cursor: pointer;
  font-size: 1.2rem;
  opacity: 0.5;
}

.remove-btn:hover {
  opacity: 1;
}

.cart-footer {
  padding: 1rem;
  background: #f9f9f9;
}

.total {
  display: flex;
  justify-content: space-between;
  font-size: 1.2rem;
  margin-bottom: 1rem;
}

.cart-actions {
  display: flex;
  gap: 1rem;
}

.clear-btn {
  padding: 0.75rem 1rem;
  background: #f0f0f0;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}

.checkout-btn {
  flex: 1;
  padding: 0.75rem;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
}

.checkout-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}
</style>
```


### Product Card (Cart bilan integratsiya)

```vue
<!-- src/components/ProductCard.vue -->
<script setup>
import { computed } from 'vue'
import { useCartStore } from '@/stores/cart'

const props = defineProps({
  product: {
    type: Object,
    required: true
  }
})

const cartStore = useCartStore()

// Bu mahsulot savatda bormi?
const inCart = computed(() => cartStore.isInCart(props.product.id))

// Savatdagi miqdori
const quantity = computed(() => cartStore.getItemQuantity(props.product.id))

function handleAddToCart() {
  cartStore.addItem(props.product)
}
</script>

<template>
  <div class="product-card">
    <img :src="product.image" :alt="product.name" />
    
    <div class="product-info">
      <h3>{{ product.name }}</h3>
      <p class="price">{{ product.price.toLocaleString() }} so'm</p>
    </div>
    
    <div class="product-actions">
      <button 
        v-if="!inCart"
        @click="handleAddToCart"
        class="add-btn"
      >
        🛒 Savatga qo'shish
      </button>
      
      <div v-else class="in-cart">
        <button @click="cartStore.decrementQuantity(product.id)">➖</button>
        <span>{{ quantity }}</span>
        <button @click="cartStore.incrementQuantity(product.id)">➕</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.product-card {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  transition: transform 0.2s;
}

.product-card:hover {
  transform: translateY(-4px);
}

.product-card img {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.product-info {
  padding: 1rem;
}

.product-info h3 {
  margin: 0 0 0.5rem;
}

.price {
  font-size: 1.2rem;
  font-weight: bold;
  color: #42b883;
}

.product-actions {
  padding: 0 1rem 1rem;
}

.add-btn {
  width: 100%;
  padding: 0.75rem;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
}

.in-cart {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  padding: 0.5rem;
  background: #e8f5e9;
  border-radius: 8px;
}

.in-cart button {
  width: 36px;
  height: 36px;
  border: none;
  border-radius: 50%;
  background: #42b883;
  color: white;
  cursor: pointer;
  font-size: 1rem;
}

.in-cart span {
  font-size: 1.2rem;
  font-weight: bold;
  min-width: 30px;
  text-align: center;
}
</style>
```

---

## 👤 User Store Misoli

```javascript
// src/stores/user.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useUserStore = defineStore('user', () => {
  // State
  const user = ref(null)
  const token = ref(localStorage.getItem('token'))
  const isLoading = ref(false)
  const error = ref(null)
  
  // Getters
  const isAuthenticated = computed(() => !!token.value && !!user.value)
  const fullName = computed(() => {
    if (!user.value) return ''
    return `${user.value.firstName} ${user.value.lastName}`
  })
  const initials = computed(() => {
    if (!user.value) return ''
    return `${user.value.firstName[0]}${user.value.lastName[0]}`
  })
  const isAdmin = computed(() => user.value?.role === 'admin')
  
  // Actions
  async function login(credentials) {
    isLoading.value = true
    error.value = null
    
    try {
      // API call
      const response = await fetch('/api/auth/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(credentials)
      })
      
      if (!response.ok) {
        const data = await response.json()
        throw new Error(data.message || 'Login xatosi')
      }
      
      const data = await response.json()
      
      token.value = data.token
      user.value = data.user
      localStorage.setItem('token', data.token)
      
      return data
    } catch (e) {
      error.value = e.message
      throw e
    } finally {
      isLoading.value = false
    }
  }
  
  async function register(userData) {
    isLoading.value = true
    error.value = null
    
    try {
      const response = await fetch('/api/auth/register', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(userData)
      })
      
      if (!response.ok) {
        const data = await response.json()
        throw new Error(data.message || 'Ro\'yxatdan o\'tish xatosi')
      }
      
      const data = await response.json()
      
      token.value = data.token
      user.value = data.user
      localStorage.setItem('token', data.token)
      
      return data
    } catch (e) {
      error.value = e.message
      throw e
    } finally {
      isLoading.value = false
    }
  }
  
  async function fetchUser() {
    if (!token.value) return null
    
    isLoading.value = true
    
    try {
      const response = await fetch('/api/auth/me', {
        headers: {
          'Authorization': `Bearer ${token.value}`
        }
      })
      
      if (!response.ok) {
        throw new Error('Token yaroqsiz')
      }
      
      user.value = await response.json()
      return user.value
    } catch (e) {
      // Token yaroqsiz - logout
      logout()
      throw e
    } finally {
      isLoading.value = false
    }
  }
  
  async function updateProfile(updates) {
    isLoading.value = true
    error.value = null
    
    try {
      const response = await fetch('/api/auth/profile', {
        method: 'PUT',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${token.value}`
        },
        body: JSON.stringify(updates)
      })
      
      if (!response.ok) {
        throw new Error('Profil yangilanmadi')
      }
      
      user.value = await response.json()
      return user.value
    } catch (e) {
      error.value = e.message
      throw e
    } finally {
      isLoading.value = false
    }
  }
  
  function logout() {
    user.value = null
    token.value = null
    localStorage.removeItem('token')
  }
  
  return {
    // State
    user,
    token,
    isLoading,
    error,
    
    // Getters
    isAuthenticated,
    fullName,
    initials,
    isAdmin,
    
    // Actions
    login,
    register,
    fetchUser,
    updateProfile,
    logout
  }
})
```

---

## 🔄 State ni To'g'ridan-To'g'ri O'zgartirish

### $patch - Bir Nechta O'zgarish

```javascript
const userStore = useUserStore()

// Bir nechta qiymatni bir vaqtda o'zgartirish
userStore.$patch({
  firstName: 'Ali',
  lastName: 'Valiyev',
  age: 25
})

// Yoki funksiya bilan (murakkab o'zgarishlar uchun)
userStore.$patch((state) => {
  state.items.push({ id: 1, name: 'Yangi mahsulot' })
  state.total += 100
})
```

### $reset - Boshlang'ich Holatga Qaytarish

```javascript
// Faqat Options Store da ishlaydi!
const counterStore = useCounterStore()
counterStore.$reset()

// Setup Store uchun o'zingiz yozishingiz kerak:
function $reset() {
  count.value = 0
  name.value = 'Counter'
}
```

### $subscribe - O'zgarishlarni Kuzatish

```javascript
const cartStore = useCartStore()

// Har qanday o'zgarishda ishga tushadi
cartStore.$subscribe((mutation, state) => {
  console.log('Mutation type:', mutation.type)
  console.log('Store ID:', mutation.storeId)
  console.log('New state:', state)
  
  // LocalStorage ga saqlash
  localStorage.setItem('cart', JSON.stringify(state.items))
})
```

---

## 🎯 Xulosa

| Tushuncha | Tavsif |
|-----------|--------|
| `defineStore` | Store yaratish |
| `ref` | State (reactive ma'lumot) |
| `computed` | Getters (hisoblangan qiymat) |
| `function` | Actions (funksiyalar) |
| `storeToRefs` | Destructuring bilan reactivity saqlash |
| `$patch` | Bir nechta o'zgarish |
| `$subscribe` | O'zgarishlarni kuzatish |

---

## 🔗 Keyingi Mavzu

[27-Kun: Advanced Pinia →](./27-pinia-advanced.md)

Keyingi darsda:
- Store Composition (store larni birlashtirish)
- Plugins (kengaytirish)
- Persistence (LocalStorage)
- Testing
