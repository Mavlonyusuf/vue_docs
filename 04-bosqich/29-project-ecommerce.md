# 📘 29-Kun: Loyiha - E-commerce Store

> **Maqsad:** To'liq E-commerce ilovasi - Pinia bilan state management
> **Vaqt:** 5-6 soat
> **Darajasi:** Yuqori

---

## 📋 Loyiha Haqida

Bu loyihada **E-commerce Store** yaratamiz:

### Stores:
- `useProductStore()` - Mahsulotlar
- `useCartStore()` - Savat
- `useUserStore()` - Foydalanuvchi
- `useCheckoutStore()` - Checkout

### Xususiyatlar:
- Product catalog
- Shopping cart
- User authentication
- Checkout flow
- Order history

---

## 🛒 Cart Store

```javascript
// stores/cart.js
import { defineStore } from 'pinia'
import { ref, computed, watch } from 'vue'

export const useCartStore = defineStore('cart', () => {
  // State
  const items = ref([])
  const couponCode = ref(null)
  const couponDiscount = ref(0)
  
  // LocalStorage dan yuklash
  const savedCart = localStorage.getItem('cart')
  if (savedCart) {
    items.value = JSON.parse(savedCart)
  }
  
  // LocalStorage ga saqlash
  watch(items, (newItems) => {
    localStorage.setItem('cart', JSON.stringify(newItems))
  }, { deep: true })
  
  // Getters
  const itemCount = computed(() => 
    items.value.reduce((sum, item) => sum + item.quantity, 0)
  )
  
  const subtotal = computed(() =>
    items.value.reduce((sum, item) => sum + item.price * item.quantity, 0)
  )
  
  const discount = computed(() => 
    subtotal.value * (couponDiscount.value / 100)
  )
  
  const total = computed(() => subtotal.value - discount.value)
  
  const isEmpty = computed(() => items.value.length === 0)
  
  // Actions
  function addItem(product, quantity = 1) {
    const existing = items.value.find(item => item.id === product.id)
    
    if (existing) {
      existing.quantity += quantity
    } else {
      items.value.push({
        id: product.id,
        name: product.name,
        price: product.price,
        image: product.image,
        quantity
      })
    }
  }
  
  function removeItem(productId) {
    const index = items.value.findIndex(item => item.id === productId)
    if (index !== -1) {
      items.value.splice(index, 1)
    }
  }
  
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
  
  function clearCart() {
    items.value = []
    couponCode.value = null
    couponDiscount.value = 0
  }
  
  async function applyCoupon(code) {
    // API call
    const response = await fetch(`/api/coupons/${code}`)
    if (!response.ok) throw new Error('Kupon topilmadi')
    
    const coupon = await response.json()
    couponCode.value = code
    couponDiscount.value = coupon.discount
  }
  
  function removeCoupon() {
    couponCode.value = null
    couponDiscount.value = 0
  }
  
  return {
    // State
    items,
    couponCode,
    couponDiscount,
    // Getters
    itemCount,
    subtotal,
    discount,
    total,
    isEmpty,
    // Actions
    addItem,
    removeItem,
    updateQuantity,
    clearCart,
    applyCoupon,
    removeCoupon
  }
})
```

---

## 📦 Product Store

```javascript
// stores/product.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useProductStore = defineStore('product', () => {
  const products = ref([])
  const categories = ref([])
  const isLoading = ref(false)
  const error = ref(null)
  
  // Filters
  const filters = ref({
    category: null,
    minPrice: null,
    maxPrice: null,
    search: '',
    sortBy: 'name',
    sortOrder: 'asc'
  })
  
  // Filtered products
  const filteredProducts = computed(() => {
    let result = [...products.value]
    
    // Category filter
    if (filters.value.category) {
      result = result.filter(p => p.category === filters.value.category)
    }
    
    // Price filter
    if (filters.value.minPrice) {
      result = result.filter(p => p.price >= filters.value.minPrice)
    }
    if (filters.value.maxPrice) {
      result = result.filter(p => p.price <= filters.value.maxPrice)
    }
    
    // Search
    if (filters.value.search) {
      const query = filters.value.search.toLowerCase()
      result = result.filter(p => 
        p.name.toLowerCase().includes(query) ||
        p.description.toLowerCase().includes(query)
      )
    }
    
    // Sort
    result.sort((a, b) => {
      const order = filters.value.sortOrder === 'asc' ? 1 : -1
      if (filters.value.sortBy === 'price') {
        return (a.price - b.price) * order
      }
      return a.name.localeCompare(b.name) * order
    })
    
    return result
  })
  
  // Actions
  async function fetchProducts() {
    isLoading.value = true
    error.value = null
    
    try {
      const response = await fetch('/api/products')
      products.value = await response.json()
    } catch (e) {
      error.value = e.message
    } finally {
      isLoading.value = false
    }
  }
  
  async function fetchCategories() {
    const response = await fetch('/api/categories')
    categories.value = await response.json()
  }
  
  function setFilter(key, value) {
    filters.value[key] = value
  }
  
  function resetFilters() {
    filters.value = {
      category: null,
      minPrice: null,
      maxPrice: null,
      search: '',
      sortBy: 'name',
      sortOrder: 'asc'
    }
  }
  
  function getProductById(id) {
    return products.value.find(p => p.id === id)
  }
  
  return {
    products,
    categories,
    isLoading,
    error,
    filters,
    filteredProducts,
    fetchProducts,
    fetchCategories,
    setFilter,
    resetFilters,
    getProductById
  }
})
```

---

## 💳 Checkout Store

```javascript
// stores/checkout.js
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import { useCartStore } from './cart'
import { useUserStore } from './user'

export const useCheckoutStore = defineStore('checkout', () => {
  const cartStore = useCartStore()
  const userStore = useUserStore()
  
  // State
  const step = ref(1) // 1: Shipping, 2: Payment, 3: Review
  const shippingAddress = ref({
    fullName: '',
    phone: '',
    address: '',
    city: '',
    zipCode: ''
  })
  const paymentMethod = ref('card') // 'card', 'cash'
  const isProcessing = ref(false)
  const order = ref(null)
  
  // Getters
  const canProceed = computed(() => {
    if (step.value === 1) {
      return shippingAddress.value.fullName &&
             shippingAddress.value.phone &&
             shippingAddress.value.address &&
             shippingAddress.value.city
    }
    if (step.value === 2) {
      return !!paymentMethod.value
    }
    return true
  })
  
  const orderSummary = computed(() => ({
    items: cartStore.items,
    subtotal: cartStore.subtotal,
    discount: cartStore.discount,
    shipping: 15000, // Fixed shipping
    total: cartStore.total + 15000
  }))
  
  // Actions
  function nextStep() {
    if (canProceed.value && step.value < 3) {
      step.value++
    }
  }
  
  function prevStep() {
    if (step.value > 1) {
      step.value--
    }
  }
  
  function setShippingAddress(address) {
    shippingAddress.value = { ...address }
  }
  
  function setPaymentMethod(method) {
    paymentMethod.value = method
  }
  
  async function placeOrder() {
    if (!userStore.isAuthenticated) {
      throw new Error('Please login first')
    }
    
    isProcessing.value = true
    
    try {
      const response = await fetch('/api/orders', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': `Bearer ${userStore.token}`
        },
        body: JSON.stringify({
          items: cartStore.items,
          shippingAddress: shippingAddress.value,
          paymentMethod: paymentMethod.value,
          total: orderSummary.value.total
        })
      })
      
      if (!response.ok) throw new Error('Order failed')
      
      order.value = await response.json()
      cartStore.clearCart()
      
      return order.value
    } finally {
      isProcessing.value = false
    }
  }
  
  function reset() {
    step.value = 1
    shippingAddress.value = {
      fullName: '',
      phone: '',
      address: '',
      city: '',
      zipCode: ''
    }
    paymentMethod.value = 'card'
    order.value = null
  }
  
  return {
    step,
    shippingAddress,
    paymentMethod,
    isProcessing,
    order,
    canProceed,
    orderSummary,
    nextStep,
    prevStep,
    setShippingAddress,
    setPaymentMethod,
    placeOrder,
    reset
  }
})
```

---

## 🛍️ Cart Component

```vue
<!-- components/Cart.vue -->
<script setup>
import { useCartStore } from '@/stores/cart'
import { storeToRefs } from 'pinia'

const cartStore = useCartStore()
const { items, itemCount, subtotal, discount, total, isEmpty, couponCode } = storeToRefs(cartStore)

const couponInput = ref('')

async function applyCoupon() {
  try {
    await cartStore.applyCoupon(couponInput.value)
    couponInput.value = ''
  } catch (e) {
    alert(e.message)
  }
}
</script>

<template>
  <div class="cart">
    <h2>🛒 Savat ({{ itemCount }})</h2>
    
    <div v-if="isEmpty" class="cart-empty">
      Savat bo'sh
    </div>
    
    <template v-else>
      <div class="cart-items">
        <div v-for="item in items" :key="item.id" class="cart-item">
          <img :src="item.image" :alt="item.name">
          <div class="item-info">
            <h3>{{ item.name }}</h3>
            <p>{{ item.price.toLocaleString() }} so'm</p>
          </div>
          <div class="item-quantity">
            <button @click="cartStore.updateQuantity(item.id, item.quantity - 1)">-</button>
            <span>{{ item.quantity }}</span>
            <button @click="cartStore.updateQuantity(item.id, item.quantity + 1)">+</button>
          </div>
          <button @click="cartStore.removeItem(item.id)" class="remove">🗑️</button>
        </div>
      </div>
      
      <div class="cart-coupon">
        <input v-model="couponInput" placeholder="Kupon kodi">
        <button @click="applyCoupon">Qo'llash</button>
        <button v-if="couponCode" @click="cartStore.removeCoupon">❌</button>
      </div>
      
      <div class="cart-summary">
        <div class="summary-row">
          <span>Subtotal:</span>
          <span>{{ subtotal.toLocaleString() }} so'm</span>
        </div>
        <div v-if="discount > 0" class="summary-row discount">
          <span>Chegirma:</span>
          <span>-{{ discount.toLocaleString() }} so'm</span>
        </div>
        <div class="summary-row total">
          <span>Jami:</span>
          <span>{{ total.toLocaleString() }} so'm</span>
        </div>
      </div>
      
      <RouterLink to="/checkout" class="checkout-btn">
        Buyurtma berish
      </RouterLink>
    </template>
  </div>
</template>
```

---

## 📝 O'rganilgan Tushunchalar

1. **Multiple stores** - Cart, Product, Checkout, User
2. **Store composition** - Store larni birlashtirish
3. **Computed getters** - Murakkab hisoblashlar
4. **Persistence** - LocalStorage
5. **Async actions** - API calls

---

## 🔗 Keyingi Bosqich

[30-Kun: API Integration →](../05-bosqich/30-api-integration.md)
