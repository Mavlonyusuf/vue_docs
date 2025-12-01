# 📘 8-Kun: Loyiha - Product Filter/Search

> **Maqsad:** Mahsulotlarni qidirish, filtrlash va saralash ilovasi
> **Vaqt:** 3-4 soat
> **Darajasi:** O'rta

---

## 📋 Loyiha Haqida

Bu loyihada **Product Filter** ilovasi yaratamiz:

### Xususiyatlar:
- ✅ Mahsulotlar ro'yxati (v-for)
- ✅ Ism bo'yicha qidirish
- ✅ Kategoriya bo'yicha filter
- ✅ Narx oralig'i bo'yicha filter
- ✅ Turli mezonlar bo'yicha saralash
- ✅ Grid/List ko'rinish
- ✅ Pagination

---

## 🚀 To'liq Kod

```vue
<script setup>
import { ref, computed } from 'vue'

// ==================== DATA ====================
const products = ref([
  { id: 1, name: 'MacBook Pro 16"', price: 25000000, category: 'laptops', rating: 4.8, image: '💻', inStock: true },
  { id: 2, name: 'iPhone 15 Pro', price: 15000000, category: 'phones', rating: 4.9, image: '📱', inStock: true },
  { id: 3, name: 'iPad Air', price: 8000000, category: 'tablets', rating: 4.7, image: '📲', inStock: true },
  { id: 4, name: 'AirPods Pro', price: 3500000, category: 'accessories', rating: 4.6, image: '🎧', inStock: false },
  { id: 5, name: 'Apple Watch', price: 6000000, category: 'accessories', rating: 4.5, image: '⌚', inStock: true },
  { id: 6, name: 'Samsung Galaxy S24', price: 12000000, category: 'phones', rating: 4.7, image: '📱', inStock: true },
  { id: 7, name: 'Dell XPS 15', price: 18000000, category: 'laptops', rating: 4.6, image: '💻', inStock: true },
  { id: 8, name: 'Sony WH-1000XM5', price: 4500000, category: 'accessories', rating: 4.8, image: '🎧', inStock: true },
  { id: 9, name: 'Samsung Tab S9', price: 9000000, category: 'tablets', rating: 4.5, image: '📲', inStock: false },
  { id: 10, name: 'Google Pixel 8', price: 10000000, category: 'phones', rating: 4.6, image: '📱', inStock: true },
  { id: 11, name: 'Lenovo ThinkPad', price: 15000000, category: 'laptops', rating: 4.4, image: '💻', inStock: true },
  { id: 12, name: 'JBL Flip 6', price: 1500000, category: 'accessories', rating: 4.3, image: '🔊', inStock: true }
])

// ==================== STATE ====================
const searchQuery = ref('')
const selectedCategory = ref('all')
const priceRange = ref({ min: 0, max: 30000000 })
const sortBy = ref('name')
const sortOrder = ref('asc')
const viewMode = ref('grid') // 'grid' or 'list'
const showInStockOnly = ref(false)
const currentPage = ref(1)
const itemsPerPage = ref(6)

// ==================== COMPUTED ====================
// Kategoriyalar
const categories = computed(() => {
  const cats = [...new Set(products.value.map(p => p.category))]
  return ['all', ...cats]
})

// Narx chegaralari
const priceStats = computed(() => {
  const prices = products.value.map(p => p.price)
  return {
    min: Math.min(...prices),
    max: Math.max(...prices)
  }
})

// Filtrlangan mahsulotlar
const filteredProducts = computed(() => {
  let result = [...products.value]
  
  // Qidiruv
  if (searchQuery.value.trim()) {
    const query = searchQuery.value.toLowerCase()
    result = result.filter(p => 
      p.name.toLowerCase().includes(query)
    )
  }
  
  // Kategoriya
  if (selectedCategory.value !== 'all') {
    result = result.filter(p => p.category === selectedCategory.value)
  }
  
  // Narx oralig'i
  result = result.filter(p => 
    p.price >= priceRange.value.min && p.price <= priceRange.value.max
  )
  
  // Faqat mavjud
  if (showInStockOnly.value) {
    result = result.filter(p => p.inStock)
  }
  
  // Saralash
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
    
    return sortOrder.value === 'desc' ? -comparison : comparison
  })
  
  return result
})

// Pagination
const totalPages = computed(() => 
  Math.ceil(filteredProducts.value.length / itemsPerPage.value)
)

const paginatedProducts = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage.value
  const end = start + itemsPerPage.value
  return filteredProducts.value.slice(start, end)
})

// ==================== METHODS ====================
function formatPrice(price) {
  return new Intl.NumberFormat('uz-UZ').format(price) + ' so\'m'
}

function resetFilters() {
  searchQuery.value = ''
  selectedCategory.value = 'all'
  priceRange.value = { min: 0, max: 30000000 }
  sortBy.value = 'name'
  sortOrder.value = 'asc'
  showInStockOnly.value = false
  currentPage.value = 1
}

function goToPage(page) {
  if (page >= 1 && page <= totalPages.value) {
    currentPage.value = page
  }
}

// Filter o'zgarganda birinchi sahifaga qaytish
function onFilterChange() {
  currentPage.value = 1
}
</script>

<template>
  <div class="product-filter-app">
    <header>
      <h1>🛍️ Product Filter</h1>
      <p>{{ filteredProducts.length }} ta mahsulot topildi</p>
    </header>
    
    <div class="main-content">
      <!-- Sidebar - Filters -->
      <aside class="sidebar">
        <div class="filter-section">
          <h3>🔍 Qidirish</h3>
          <input
            v-model="searchQuery"
            @input="onFilterChange"
            type="search"
            placeholder="Mahsulot nomi..."
            class="search-input"
          >
        </div>
        
        <div class="filter-section">
          <h3>📁 Kategoriya</h3>
          <div class="category-list">
            <label 
              v-for="cat in categories" 
              :key="cat"
              class="category-item"
            >
              <input
                type="radio"
                v-model="selectedCategory"
                :value="cat"
                @change="onFilterChange"
              >
              {{ cat === 'all' ? 'Hammasi' : cat }}
            </label>
          </div>
        </div>
        
        <div class="filter-section">
          <h3>💰 Narx oralig'i</h3>
          <div class="price-inputs">
            <input
              v-model.number="priceRange.min"
              @input="onFilterChange"
              type="number"
              placeholder="Min"
            >
            <span>—</span>
            <input
              v-model.number="priceRange.max"
              @input="onFilterChange"
              type="number"
              placeholder="Max"
            >
          </div>
          <input
            type="range"
            v-model.number="priceRange.max"
            @input="onFilterChange"
            :min="priceStats.min"
            :max="priceStats.max"
            class="price-slider"
          >
        </div>
        
        <div class="filter-section">
          <label class="checkbox-filter">
            <input
              type="checkbox"
              v-model="showInStockOnly"
              @change="onFilterChange"
            >
            Faqat mavjud mahsulotlar
          </label>
        </div>
        
        <button @click="resetFilters" class="reset-btn">
          🔄 Filterlarni tozalash
        </button>
      </aside>
      
      <!-- Main - Products -->
      <main class="products-section">
        <!-- Toolbar -->
        <div class="toolbar">
          <div class="sort-controls">
            <select v-model="sortBy" @change="onFilterChange">
              <option value="name">Nomi bo'yicha</option>
              <option value="price">Narxi bo'yicha</option>
              <option value="rating">Reytingi bo'yicha</option>
            </select>
            
            <button 
              @click="sortOrder = sortOrder === 'asc' ? 'desc' : 'asc'"
              class="sort-order-btn"
            >
              {{ sortOrder === 'asc' ? '↑ O\'sish' : '↓ Kamayish' }}
            </button>
          </div>
          
          <div class="view-controls">
            <button 
              @click="viewMode = 'grid'"
              :class="{ active: viewMode === 'grid' }"
            >
              ▦ Grid
            </button>
            <button 
              @click="viewMode = 'list'"
              :class="{ active: viewMode === 'list' }"
            >
              ☰ List
            </button>
          </div>
        </div>
        
        <!-- Products Grid/List -->
        <div :class="['products', viewMode]">
          <div 
            v-for="product in paginatedProducts" 
            :key="product.id"
            :class="['product-card', { 'out-of-stock': !product.inStock }]"
          >
            <div class="product-image">{{ product.image }}</div>
            <div class="product-info">
              <h3>{{ product.name }}</h3>
              <p class="category">{{ product.category }}</p>
              <p class="price">{{ formatPrice(product.price) }}</p>
              <div class="rating">
                ⭐ {{ product.rating }}
              </div>
              <span :class="['stock-badge', product.inStock ? 'in-stock' : 'no-stock']">
                {{ product.inStock ? '✓ Mavjud' : '✗ Tugagan' }}
              </span>
            </div>
          </div>
        </div>
        
        <!-- Empty State -->
        <div v-if="filteredProducts.length === 0" class="empty-state">
          <p>😕 Hech narsa topilmadi</p>
          <button @click="resetFilters">Filterlarni tozalash</button>
        </div>
        
        <!-- Pagination -->
        <div v-if="totalPages > 1" class="pagination">
          <button 
            @click="goToPage(currentPage - 1)"
            :disabled="currentPage === 1"
          >
            ← Oldingi
          </button>
          
          <button
            v-for="page in totalPages"
            :key="page"
            @click="goToPage(page)"
            :class="{ active: page === currentPage }"
          >
            {{ page }}
          </button>
          
          <button 
            @click="goToPage(currentPage + 1)"
            :disabled="currentPage === totalPages"
          >
            Keyingi →
          </button>
        </div>
      </main>
    </div>
  </div>
</template>

<style>
.product-filter-app {
  min-height: 100vh;
  background: #f5f5f5;
}

header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 30px;
  text-align: center;
}

.main-content {
  display: grid;
  grid-template-columns: 280px 1fr;
  gap: 20px;
  padding: 20px;
  max-width: 1400px;
  margin: 0 auto;
}

/* Sidebar */
.sidebar {
  background: white;
  padding: 20px;
  border-radius: 10px;
  height: fit-content;
  position: sticky;
  top: 20px;
}

.filter-section {
  margin-bottom: 25px;
}

.filter-section h3 {
  margin-bottom: 10px;
  font-size: 14px;
  color: #666;
}

.search-input {
  width: 100%;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 8px;
}

.category-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.category-item {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}

.price-inputs {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 10px;
}

.price-inputs input {
  width: 100%;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 5px;
}

.price-slider {
  width: 100%;
}

.reset-btn {
  width: 100%;
  padding: 12px;
  background: #e74c3c;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}

/* Products */
.toolbar {
  display: flex;
  justify-content: space-between;
  margin-bottom: 20px;
  flex-wrap: wrap;
  gap: 10px;
}

.sort-controls, .view-controls {
  display: flex;
  gap: 10px;
}

.products.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 20px;
}

.products.list {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.products.list .product-card {
  flex-direction: row;
}

.product-card {
  background: white;
  border-radius: 10px;
  padding: 20px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
  transition: transform 0.2s;
}

.product-card:hover {
  transform: translateY(-5px);
}

.product-card.out-of-stock {
  opacity: 0.6;
}

.product-image {
  font-size: 60px;
  text-align: center;
  margin-bottom: 15px;
}

.product-info h3 {
  margin-bottom: 5px;
}

.category {
  color: #666;
  font-size: 12px;
  text-transform: uppercase;
}

.price {
  font-size: 18px;
  font-weight: bold;
  color: #27ae60;
  margin: 10px 0;
}

.stock-badge {
  display: inline-block;
  padding: 3px 8px;
  border-radius: 10px;
  font-size: 12px;
}

.in-stock { background: #d4edda; color: #155724; }
.no-stock { background: #f8d7da; color: #721c24; }

/* Pagination */
.pagination {
  display: flex;
  justify-content: center;
  gap: 5px;
  margin-top: 30px;
}

.pagination button {
  padding: 10px 15px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 5px;
  cursor: pointer;
}

.pagination button.active {
  background: #667eea;
  color: white;
  border-color: #667eea;
}

.pagination button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.empty-state {
  text-align: center;
  padding: 50px;
}

@media (max-width: 768px) {
  .main-content {
    grid-template-columns: 1fr;
  }
  
  .sidebar {
    position: static;
  }
}
</style>
```

---

## 📝 O'rganilgan Tushunchalar

1. **Murakkab computed** - ko'p bosqichli filtrlash
2. **Pagination** - sahifalash
3. **Multiple filters** - bir nechta filter birga
4. **Dynamic class binding** - grid/list view
5. **Range input** - narx slider

---

## 🔗 Keyingi Bosqich

[09-Kun: Component Architecture →](../02-bosqich/09-component-basics.md)

---

## 🎉 1-Bosqich Yakunlandi!

Tabriklaymiz! Siz Vue.js ning asosiy tushunchalarini o'rgandingiz:
- ✅ Reactivity (ref, reactive)
- ✅ Computed va Watch
- ✅ Template Syntax
- ✅ Event Handling
- ✅ Form Bindings
- ✅ 4 ta amaliy loyiha

Keyingi bosqichda **Components** va **Composables** ni o'rganamiz!
