# 📘 27-Kun: Advanced Pinia - Ilg'or State Management

## 🎯 Bugungi Maqsad

Bugun Pinia ning ilg'or xususiyatlarini o'rganamiz:
- Store Composition (store larni birlashtirish)
- Plugins (kengaytirish)
- Persistence (LocalStorage/SessionStorage)
- DevTools bilan ishlash
- Testing

---

## 🔗 Store Composition - Store larni Birlashtirish

Real loyihalarda store lar bir-biriga bog'liq bo'lishi mumkin. Masalan:
- `CartStore` → `UserStore` ga bog'liq (foydalanuvchi login qilganmi?)
- `OrderStore` → `CartStore` va `UserStore` ga bog'liq

### Store dan Store Ishlatish

```javascript
// src/stores/user.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useUserStore = defineStore('user', () => {
  const user = ref(null)
  const token = ref(localStorage.getItem('token'))
  
  const isAuthenticated = computed(() => !!token.value && !!user.value)
  const userId = computed(() => user.value?.id)
  
  async function login(credentials) {
    // ... login logic
  }
  
  function logout() {
    user.value = null
    token.value = null
    localStorage.removeItem('token')
  }
  
  return { user, token, isAuthenticated, userId, login, logout }
})
```

```javascript
// src/stores/cart.js
import { defineStore } from 'pinia'
import { ref, computed, watch } from 'vue'
import { useUserStore } from './user'  // Boshqa store ni import

export const useCartStore = defineStore('cart', () => {
  // Boshqa store ni ishlatish
  const userStore = useUserStore()
  
  const items = ref([])
  const isLoading = ref(false)
  
  // User ga bog'liq computed
  const canCheckout = computed(() => {
    // Faqat login qilgan foydalanuvchi buyurtma berishi mumkin
    return userStore.isAuthenticated && items.value.length > 0
  })
  
  // User o'zgarganda savatni tozalash
  watch(
    () => userStore.userId,
    (newUserId, oldUserId) => {
      if (oldUserId && !newUserId) {
        // User logout qildi - savatni tozala
        items.value = []
      } else if (newUserId && newUserId !== oldUserId) {
        // Yangi user login qildi - savatni yuklash
        loadCartFromServer()
      }
    }
  )
  
  async function loadCartFromServer() {
    if (!userStore.isAuthenticated) return
    
    isLoading.value = true
    try {
      const response = await fetch('/api/cart', {
        headers: {
          'Authorization': `Bearer ${userStore.token}`
        }
      })
      items.value = await response.json()
    } finally {
      isLoading.value = false
    }
  }
  
  async function checkout() {
    if (!canCheckout.value) {
      throw new Error('Buyurtma berish mumkin emas')
    }
    
    const response = await fetch('/api/orders', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${userStore.token}`
      },
      body: JSON.stringify({
        userId: userStore.userId,
        items: items.value
      })
    })
    
    if (response.ok) {
      items.value = []
      return await response.json()
    }
    
    throw new Error('Buyurtma xatosi')
  }
  
  function addItem(product) {
    // ... add logic
  }
  
  return {
    items,
    isLoading,
    canCheckout,
    loadCartFromServer,
    checkout,
    addItem
  }
})
```


### Order Store (Bir Nechta Store ga Bog'liq)

```javascript
// src/stores/order.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import { useUserStore } from './user'
import { useCartStore } from './cart'

export const useOrderStore = defineStore('order', () => {
  const userStore = useUserStore()
  const cartStore = useCartStore()
  
  const orders = ref([])
  const currentOrder = ref(null)
  const isLoading = ref(false)
  
  // Oxirgi buyurtma
  const lastOrder = computed(() => {
    if (orders.value.length === 0) return null
    return orders.value[orders.value.length - 1]
  })
  
  // Jami buyurtmalar summasi
  const totalSpent = computed(() => {
    return orders.value.reduce((sum, order) => sum + order.total, 0)
  })
  
  // Buyurtmalar soniga qarab status
  const customerStatus = computed(() => {
    const count = orders.value.length
    if (count >= 10) return 'VIP'
    if (count >= 5) return 'Premium'
    if (count >= 1) return 'Regular'
    return 'New'
  })
  
  async function fetchOrders() {
    if (!userStore.isAuthenticated) return
    
    isLoading.value = true
    try {
      const response = await fetch('/api/orders', {
        headers: {
          'Authorization': `Bearer ${userStore.token}`
        }
      })
      orders.value = await response.json()
    } finally {
      isLoading.value = false
    }
  }
  
  async function createOrder() {
    // CartStore dan checkout
    const result = await cartStore.checkout()
    
    // Yangi buyurtmani ro'yxatga qo'shish
    orders.value.push(result.order)
    currentOrder.value = result.order
    
    return result
  }
  
  async function cancelOrder(orderId) {
    const response = await fetch(`/api/orders/${orderId}/cancel`, {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${userStore.token}`
      }
    })
    
    if (response.ok) {
      const index = orders.value.findIndex(o => o.id === orderId)
      if (index > -1) {
        orders.value[index].status = 'cancelled'
      }
    }
  }
  
  return {
    orders,
    currentOrder,
    isLoading,
    lastOrder,
    totalSpent,
    customerStatus,
    fetchOrders,
    createOrder,
    cancelOrder
  }
})
```

---

## 🔌 Pinia Plugins - Kengaytirish

Plugin - bu store ga qo'shimcha funksionallik qo'shish usuli.

### Plugin Tuzilishi

```javascript
// Plugin - bu funksiya
function myPlugin(context) {
  // context ichida:
  // - pinia: Pinia instance
  // - app: Vue app instance
  // - store: Hozirgi store
  // - options: Store options
  
  return {
    // Store ga qo'shiladigan narsalar
  }
}
```

### Logger Plugin

```javascript
// src/plugins/piniaLogger.js
export function piniaLogger({ store }) {
  // Store yaratilganda
  console.log(`🏪 Store yaratildi: ${store.$id}`)
  
  // State o'zgarganda
  store.$subscribe((mutation, state) => {
    console.group(`📝 [${store.$id}] State o'zgardi`)
    console.log('Mutation type:', mutation.type)
    console.log('Mutation events:', mutation.events)
    console.log('New state:', JSON.parse(JSON.stringify(state)))
    console.groupEnd()
  })
  
  // Action chaqirilganda
  store.$onAction(({ name, store, args, after, onError }) => {
    const startTime = Date.now()
    
    console.log(`🎬 [${store.$id}] Action boshlandi: ${name}`)
    console.log('Arguments:', args)
    
    after((result) => {
      const duration = Date.now() - startTime
      console.log(`✅ [${store.$id}] Action tugadi: ${name} (${duration}ms)`)
      console.log('Result:', result)
    })
    
    onError((error) => {
      const duration = Date.now() - startTime
      console.error(`❌ [${store.$id}] Action xatosi: ${name} (${duration}ms)`)
      console.error('Error:', error)
    })
  })
}

// main.js da ishlatish
import { createPinia } from 'pinia'
import { piniaLogger } from './plugins/piniaLogger'

const pinia = createPinia()

// Faqat development da
if (import.meta.env.DEV) {
  pinia.use(piniaLogger)
}
```

### Reset Plugin (Setup Store uchun)

```javascript
// src/plugins/piniaReset.js
import { toRaw } from 'vue'

export function piniaReset({ store }) {
  // Boshlang'ich state ni saqlash
  const initialState = JSON.parse(JSON.stringify(toRaw(store.$state)))
  
  // $reset metodini qo'shish
  store.$reset = function() {
    this.$patch(initialState)
  }
}

// main.js
pinia.use(piniaReset)

// Endi har qanday store da $reset ishlaydi
const counterStore = useCounterStore()
counterStore.$reset()
```

### Debounce Plugin

```javascript
// src/plugins/piniaDebounce.js
export function piniaDebounce({ options, store }) {
  // Store options da debounce belgilangan bo'lsa
  if (options.debounce) {
    return Object.keys(options.debounce).reduce((debounced, action) => {
      const delay = options.debounce[action]
      let timeoutId = null
      
      debounced[action] = function(...args) {
        clearTimeout(timeoutId)
        timeoutId = setTimeout(() => {
          store[action](...args)
        }, delay)
      }
      
      return debounced
    }, {})
  }
}

// Store da ishlatish
export const useSearchStore = defineStore('search', {
  state: () => ({
    query: '',
    results: []
  }),
  
  actions: {
    async search(query) {
      this.query = query
      // API call
      const response = await fetch(`/api/search?q=${query}`)
      this.results = await response.json()
    }
  },
  
  // Debounce sozlamasi
  debounce: {
    search: 300  // 300ms kutish
  }
})
```


---

## 💾 Persistence - Ma'lumotlarni Saqlash

### Oddiy LocalStorage Plugin

```javascript
// src/plugins/piniaPersist.js
export function piniaPersist({ store }) {
  const key = `pinia-${store.$id}`
  
  // 1. Saqlangan ma'lumotni yuklash
  const savedState = localStorage.getItem(key)
  if (savedState) {
    try {
      store.$patch(JSON.parse(savedState))
      console.log(`📂 [${store.$id}] State yuklandi`)
    } catch (e) {
      console.error(`❌ [${store.$id}] State yuklanmadi:`, e)
    }
  }
  
  // 2. O'zgarishlarni saqlash
  store.$subscribe((mutation, state) => {
    try {
      localStorage.setItem(key, JSON.stringify(state))
      console.log(`💾 [${store.$id}] State saqlandi`)
    } catch (e) {
      console.error(`❌ [${store.$id}] State saqlanmadi:`, e)
    }
  })
}
```

### pinia-plugin-persistedstate (Tavsiya Etiladi)

Professional loyihalar uchun tayyor plugin ishlatish yaxshiroq:

```bash
npm install pinia-plugin-persistedstate
```

```javascript
// src/main.js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate'
import App from './App.vue'

const app = createApp(App)
const pinia = createPinia()

// Plugin qo'shish
pinia.use(piniaPluginPersistedstate)

app.use(pinia)
app.mount('#app')
```

### Store da Persistence Sozlash

```javascript
// src/stores/settings.js
import { defineStore } from 'pinia'
import { ref } from 'vue'

export const useSettingsStore = defineStore('settings', () => {
  const theme = ref('light')
  const language = ref('uz')
  const fontSize = ref(16)
  const notifications = ref(true)
  
  function setTheme(newTheme) {
    theme.value = newTheme
    document.documentElement.setAttribute('data-theme', newTheme)
  }
  
  function setLanguage(newLang) {
    language.value = newLang
  }
  
  return {
    theme,
    language,
    fontSize,
    notifications,
    setTheme,
    setLanguage
  }
}, {
  // Persistence sozlamalari
  persist: true  // Butun store saqlanadi
})
```

### Ilg'or Persistence Sozlamalari

```javascript
// src/stores/user.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useUserStore = defineStore('user', () => {
  const user = ref(null)
  const token = ref(null)
  const preferences = ref({
    theme: 'light',
    language: 'uz'
  })
  const sessionData = ref({
    lastVisit: null,
    pageViews: 0
  })
  
  // ... actions
  
  return {
    user,
    token,
    preferences,
    sessionData
  }
}, {
  persist: {
    // Saqlash kaliti
    key: 'my-app-user',
    
    // Saqlash joyi (localStorage yoki sessionStorage)
    storage: localStorage,
    
    // Faqat ma'lum qismlarni saqlash
    paths: ['token', 'preferences'],
    // user va sessionData SAQLANMAYDI
    
    // Serializatsiya
    serializer: {
      serialize: JSON.stringify,
      deserialize: JSON.parse
    },
    
    // Yuklashdan oldin
    beforeRestore: (ctx) => {
      console.log(`Restoring ${ctx.store.$id}...`)
    },
    
    // Yuklashdan keyin
    afterRestore: (ctx) => {
      console.log(`Restored ${ctx.store.$id}`)
    }
  }
})
```

### Bir Nechta Storage

```javascript
// src/stores/cart.js
export const useCartStore = defineStore('cart', () => {
  // ...
}, {
  persist: [
    {
      // Savat - localStorage (brauzer yopilsa ham saqlanadi)
      key: 'cart-items',
      storage: localStorage,
      paths: ['items']
    },
    {
      // Checkout ma'lumotlari - sessionStorage (brauzer yopilsa o'chadi)
      key: 'cart-checkout',
      storage: sessionStorage,
      paths: ['checkoutData', 'shippingAddress']
    }
  ]
})
```

---

## 🧪 Testing - Store larni Test Qilish

### Vitest bilan Test Yozish

```bash
npm install -D vitest @vue/test-utils
```

```javascript
// src/stores/__tests__/counter.test.js
import { describe, it, expect, beforeEach } from 'vitest'
import { setActivePinia, createPinia } from 'pinia'
import { useCounterStore } from '../counter'

describe('Counter Store', () => {
  // Har bir testdan oldin yangi Pinia yaratish
  beforeEach(() => {
    setActivePinia(createPinia())
  })
  
  it('boshlang\'ich qiymat 0 bo\'lishi kerak', () => {
    const store = useCounterStore()
    expect(store.count).toBe(0)
  })
  
  it('increment count ni 1 ga oshirishi kerak', () => {
    const store = useCounterStore()
    
    store.increment()
    
    expect(store.count).toBe(1)
  })
  
  it('decrement count ni 1 ga kamaytirishishi kerak', () => {
    const store = useCounterStore()
    store.count = 5
    
    store.decrement()
    
    expect(store.count).toBe(4)
  })
  
  it('doubleCount to\'g\'ri hisoblashi kerak', () => {
    const store = useCounterStore()
    store.count = 5
    
    expect(store.doubleCount).toBe(10)
  })
  
  it('incrementBy berilgan qiymatga oshirishi kerak', () => {
    const store = useCounterStore()
    
    store.incrementBy(10)
    
    expect(store.count).toBe(10)
  })
  
  it('reset count ni 0 ga qaytarishi kerak', () => {
    const store = useCounterStore()
    store.count = 100
    
    store.reset()
    
    expect(store.count).toBe(0)
  })
})
```

### Cart Store Test

```javascript
// src/stores/__tests__/cart.test.js
import { describe, it, expect, beforeEach, vi } from 'vitest'
import { setActivePinia, createPinia } from 'pinia'
import { useCartStore } from '../cart'

describe('Cart Store', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
  })
  
  const mockProduct = {
    id: 1,
    name: 'Test Product',
    price: 100,
    image: '/test.jpg'
  }
  
  describe('addItem', () => {
    it('yangi mahsulot qo\'shishi kerak', () => {
      const store = useCartStore()
      
      store.addItem(mockProduct)
      
      expect(store.items).toHaveLength(1)
      expect(store.items[0].id).toBe(1)
      expect(store.items[0].quantity).toBe(1)
    })
    
    it('mavjud mahsulot miqdorini oshirishi kerak', () => {
      const store = useCartStore()
      
      store.addItem(mockProduct)
      store.addItem(mockProduct)
      
      expect(store.items).toHaveLength(1)
      expect(store.items[0].quantity).toBe(2)
    })
  })
  
  describe('removeItem', () => {
    it('mahsulotni o\'chirishi kerak', () => {
      const store = useCartStore()
      store.addItem(mockProduct)
      
      store.removeItem(1)
      
      expect(store.items).toHaveLength(0)
    })
  })
  
  describe('getters', () => {
    it('itemCount to\'g\'ri hisoblashi kerak', () => {
      const store = useCartStore()
      store.addItem(mockProduct)
      store.addItem({ ...mockProduct, id: 2 })
      store.incrementQuantity(1)
      
      expect(store.itemCount).toBe(3) // 2 + 1
    })
    
    it('totalPrice to\'g\'ri hisoblashi kerak', () => {
      const store = useCartStore()
      store.addItem({ ...mockProduct, price: 100 })
      store.addItem({ ...mockProduct, id: 2, price: 200 })
      
      expect(store.totalPrice).toBe(300)
    })
    
    it('isEmpty bo\'sh savatda true bo\'lishi kerak', () => {
      const store = useCartStore()
      
      expect(store.isEmpty).toBe(true)
    })
    
    it('isEmpty to\'la savatda false bo\'lishi kerak', () => {
      const store = useCartStore()
      store.addItem(mockProduct)
      
      expect(store.isEmpty).toBe(false)
    })
  })
  
  describe('checkout', () => {
    it('bo\'sh savatda xato berishi kerak', async () => {
      const store = useCartStore()
      
      await expect(store.checkout()).rejects.toThrow('Savat bo\'sh!')
    })
  })
})
```

### Component bilan Integration Test

```javascript
// src/components/__tests__/Counter.test.js
import { describe, it, expect, beforeEach } from 'vitest'
import { mount } from '@vue/test-utils'
import { createPinia, setActivePinia } from 'pinia'
import Counter from '../Counter.vue'

describe('Counter Component', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
  })
  
  it('count ni ko\'rsatishi kerak', () => {
    const wrapper = mount(Counter, {
      global: {
        plugins: [createPinia()]
      }
    })
    
    expect(wrapper.text()).toContain('0')
  })
  
  it('+ tugmasi bosilganda count oshishi kerak', async () => {
    const wrapper = mount(Counter, {
      global: {
        plugins: [createPinia()]
      }
    })
    
    await wrapper.find('button.increment').trigger('click')
    
    expect(wrapper.text()).toContain('1')
  })
})
```


---

## 🛠️ DevTools bilan Ishlash

Vue DevTools Pinia ni to'liq qo'llab-quvvatlaydi.

### DevTools Xususiyatlari

1. **Store ko'rish** - Barcha store lar va ularning state lari
2. **State tahrirlash** - State ni to'g'ridan-to'g'ri o'zgartirish
3. **Action tracking** - Qaysi action lar chaqirilganini ko'rish
4. **Time travel** - Oldingi state larga qaytish

### DevTools uchun Store Nomlash

```javascript
// Yaxshi nom - DevTools da oson topiladi
export const useUserStore = defineStore('user', () => { ... })
export const useCartStore = defineStore('cart', () => { ... })
export const useProductStore = defineStore('product', () => { ... })

// Yomon nom - tushunarsiz
export const useStore1 = defineStore('s1', () => { ... })
```

---

## ✅ Best Practices - Eng Yaxshi Amaliyotlar

### 1. Store Tuzilishi

```javascript
// ✅ YAXSHI - Tartibli tuzilish
export const useUserStore = defineStore('user', () => {
  // ═══════════════════════════════════════════
  // 📦 STATE
  // ═══════════════════════════════════════════
  const user = ref(null)
  const token = ref(null)
  const isLoading = ref(false)
  const error = ref(null)
  
  // ═══════════════════════════════════════════
  // 🔍 GETTERS
  // ═══════════════════════════════════════════
  const isAuthenticated = computed(() => !!token.value)
  const fullName = computed(() => 
    user.value ? `${user.value.firstName} ${user.value.lastName}` : ''
  )
  
  // ═══════════════════════════════════════════
  // 🎬 ACTIONS
  // ═══════════════════════════════════════════
  async function login(credentials) { /* ... */ }
  async function logout() { /* ... */ }
  async function fetchUser() { /* ... */ }
  
  // ═══════════════════════════════════════════
  // 📤 RETURN
  // ═══════════════════════════════════════════
  return {
    // State
    user,
    token,
    isLoading,
    error,
    // Getters
    isAuthenticated,
    fullName,
    // Actions
    login,
    logout,
    fetchUser
  }
})
```

### 2. Store Nomlash

```javascript
// ✅ YAXSHI
useUserStore
useCartStore
useProductStore
useOrderStore

// ❌ YOMON
userStore        // "use" prefiksi yo'q
UseCartStore     // PascalCase
PRODUCT_STORE    // SCREAMING_CASE
useStore         // Noaniq
```

### 3. State Mutation

```javascript
// ✅ YAXSHI - Action orqali
function addItem(product) {
  items.value.push(product)
}

// ✅ YAXSHI - $patch bilan
store.$patch((state) => {
  state.items.push(product)
  state.total += product.price
})

// ⚠️ EHTIYOT - To'g'ridan-to'g'ri (kuzatish qiyin)
store.items.push(product)
```

### 4. Async Actions

```javascript
// ✅ YAXSHI - Loading va Error handling
async function fetchProducts() {
  isLoading.value = true
  error.value = null
  
  try {
    const response = await fetch('/api/products')
    
    if (!response.ok) {
      throw new Error('Mahsulotlar yuklanmadi')
    }
    
    products.value = await response.json()
  } catch (e) {
    error.value = e.message
    throw e  // Component da ham handle qilish uchun
  } finally {
    isLoading.value = false
  }
}
```

### 5. Store Hajmi

```javascript
// ❌ YOMON - Juda katta store
export const useAppStore = defineStore('app', () => {
  // User
  const user = ref(null)
  // Cart
  const cartItems = ref([])
  // Products
  const products = ref([])
  // Orders
  const orders = ref([])
  // Settings
  const theme = ref('light')
  // ... 100 ta boshqa narsa
})

// ✅ YAXSHI - Kichik, fokusli store lar
export const useUserStore = defineStore('user', () => { /* ... */ })
export const useCartStore = defineStore('cart', () => { /* ... */ })
export const useProductStore = defineStore('product', () => { /* ... */ })
export const useOrderStore = defineStore('order', () => { /* ... */ })
export const useSettingsStore = defineStore('settings', () => { /* ... */ })
```

### 6. Folder Tuzilishi

```
src/
├── stores/
│   ├── index.js          # Barcha store larni eksport
│   ├── user.js
│   ├── cart.js
│   ├── product.js
│   ├── order.js
│   ├── settings.js
│   └── __tests__/        # Store testlari
│       ├── user.test.js
│       ├── cart.test.js
│       └── ...
├── plugins/
│   ├── piniaLogger.js
│   └── piniaPersist.js
└── ...
```

```javascript
// src/stores/index.js
export { useUserStore } from './user'
export { useCartStore } from './cart'
export { useProductStore } from './product'
export { useOrderStore } from './order'
export { useSettingsStore } from './settings'

// Component da
import { useUserStore, useCartStore } from '@/stores'
```

---

## 🎯 Xulosa

| Tushuncha | Tavsif |
|-----------|--------|
| Store Composition | Store larni bir-biriga bog'lash |
| Plugins | Store ga qo'shimcha funksionallik |
| `$subscribe` | State o'zgarishlarini kuzatish |
| `$onAction` | Action larni kuzatish |
| Persistence | LocalStorage/SessionStorage |
| Testing | Vitest bilan test yozish |

---

## 🔗 Keyingi Mavzu

[28-Kun: Multi-page App Loyihasi →](./28-project-multipage.md)

Keyingi darsda:
- Router + Pinia integratsiyasi
- Auth flow
- Protected routes
- Real loyiha
