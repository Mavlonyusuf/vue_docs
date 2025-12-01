# 📘 17-Kun: Loyiha - Weather Dashboard

> **Maqsad:** Composables ni real loyihada qo'llash - Weather Dashboard
> **Vaqt:** 4-5 soat
> **Darajasi:** O'rta

---

## 📋 Loyiha Haqida

Bu loyihada **Weather Dashboard** yaratamiz:

### Xususiyatlar:
- ✅ Joriy ob-havo
- ✅ 5 kunlik prognoz
- ✅ Shahar qidirish (debounced)
- ✅ Geolocation
- ✅ Saqlangan shaharlar (localStorage)
- ✅ Responsive dizayn

### Ishlatiladigan Composables:
- `useFetch()` - API calls
- `useLocalStorage()` - Saved cities
- `useDebounce()` - Search input
- `useGeolocation()` - User location

---

## 🌐 API Setup

```javascript
// api/weather.js
const API_KEY = 'YOUR_API_KEY' // OpenWeatherMap
const BASE_URL = 'https://api.openweathermap.org/data/2.5'

export async function getCurrentWeather(city) {
  const response = await fetch(
    `${BASE_URL}/weather?q=${city}&appid=${API_KEY}&units=metric&lang=uz`
  )
  if (!response.ok) throw new Error('Shahar topilmadi')
  return response.json()
}

export async function getForecast(city) {
  const response = await fetch(
    `${BASE_URL}/forecast?q=${city}&appid=${API_KEY}&units=metric&lang=uz`
  )
  if (!response.ok) throw new Error('Prognoz topilmadi')
  return response.json()
}

export async function getWeatherByCoords(lat, lon) {
  const response = await fetch(
    `${BASE_URL}/weather?lat=${lat}&lon=${lon}&appid=${API_KEY}&units=metric&lang=uz`
  )
  return response.json()
}
```

---

## 📍 useGeolocation Composable

```javascript
// composables/useGeolocation.js
import { ref, onMounted } from 'vue'

export function useGeolocation(options = {}) {
  const coords = ref({ latitude: null, longitude: null })
  const error = ref(null)
  const isLoading = ref(true)
  const isSupported = ref('geolocation' in navigator)
  
  function getLocation() {
    if (!isSupported.value) {
      error.value = 'Geolocation qo\'llab-quvvatlanmaydi'
      isLoading.value = false
      return
    }
    
    isLoading.value = true
    
    navigator.geolocation.getCurrentPosition(
      (position) => {
        coords.value = {
          latitude: position.coords.latitude,
          longitude: position.coords.longitude
        }
        isLoading.value = false
      },
      (err) => {
        error.value = err.message
        isLoading.value = false
      },
      options
    )
  }
  
  onMounted(() => {
    getLocation()
  })
  
  return {
    coords,
    error,
    isLoading,
    isSupported,
    refresh: getLocation
  }
}
```

---

## 🌤️ useWeather Composable

```javascript
// composables/useWeather.js
import { ref, computed } from 'vue'
import { getCurrentWeather, getForecast, getWeatherByCoords } from '@/api/weather'

export function useWeather() {
  const currentWeather = ref(null)
  const forecast = ref(null)
  const isLoading = ref(false)
  const error = ref(null)
  
  const weatherIcon = computed(() => {
    if (!currentWeather.value) return '🌤️'
    const code = currentWeather.value.weather[0].icon
    const icons = {
      '01d': '☀️', '01n': '🌙',
      '02d': '⛅', '02n': '☁️',
      '03d': '☁️', '03n': '☁️',
      '04d': '☁️', '04n': '☁️',
      '09d': '🌧️', '09n': '🌧️',
      '10d': '🌦️', '10n': '🌧️',
      '11d': '⛈️', '11n': '⛈️',
      '13d': '❄️', '13n': '❄️',
      '50d': '🌫️', '50n': '🌫️'
    }
    return icons[code] || '🌤️'
  })
  
  async function fetchWeather(city) {
    isLoading.value = true
    error.value = null
    
    try {
      const [weather, forecastData] = await Promise.all([
        getCurrentWeather(city),
        getForecast(city)
      ])
      
      currentWeather.value = weather
      forecast.value = forecastData
    } catch (e) {
      error.value = e.message
    } finally {
      isLoading.value = false
    }
  }
  
  async function fetchByCoords(lat, lon) {
    isLoading.value = true
    error.value = null
    
    try {
      currentWeather.value = await getWeatherByCoords(lat, lon)
    } catch (e) {
      error.value = e.message
    } finally {
      isLoading.value = false
    }
  }
  
  return {
    currentWeather,
    forecast,
    isLoading,
    error,
    weatherIcon,
    fetchWeather,
    fetchByCoords
  }
}
```

---

## 🎨 Main App

```vue
<script setup>
import { ref, watch, onMounted } from 'vue'
import { useWeather } from './composables/useWeather'
import { useGeolocation } from './composables/useGeolocation'
import { useLocalStorage } from './composables/useLocalStorage'
import { useDebounce } from './composables/useDebounce'

import WeatherCard from './components/WeatherCard.vue'
import ForecastList from './components/ForecastList.vue'
import CitySearch from './components/CitySearch.vue'
import SavedCities from './components/SavedCities.vue'

// Composables
const { currentWeather, forecast, isLoading, error, weatherIcon, fetchWeather, fetchByCoords } = useWeather()
const { coords, isLoading: geoLoading } = useGeolocation()
const { data: savedCities } = useLocalStorage('weather-cities', [])

// Search
const searchQuery = ref('')
const debouncedSearch = useDebounce(searchQuery, 500)

// Current city
const currentCity = ref('')

// Watch debounced search
watch(debouncedSearch, (query) => {
  if (query.trim()) {
    fetchWeather(query)
    currentCity.value = query
  }
})

// Watch geolocation
watch(coords, (newCoords) => {
  if (newCoords.latitude && newCoords.longitude) {
    fetchByCoords(newCoords.latitude, newCoords.longitude)
  }
})

// Select city
function selectCity(city) {
  searchQuery.value = city
  currentCity.value = city
  fetchWeather(city)
}

// Save city
function saveCity() {
  if (currentCity.value && !savedCities.value.includes(currentCity.value)) {
    savedCities.value.push(currentCity.value)
  }
}

// Remove saved city
function removeCity(city) {
  savedCities.value = savedCities.value.filter(c => c !== city)
}

// Initial load
onMounted(() => {
  if (savedCities.value.length > 0) {
    selectCity(savedCities.value[0])
  }
})
</script>

<template>
  <div class="weather-app">
    <header class="header">
      <h1>🌤️ Weather Dashboard</h1>
      <CitySearch v-model="searchQuery" />
    </header>
    
    <main class="main">
      <div v-if="isLoading || geoLoading" class="loading">
        ⏳ Yuklanmoqda...
      </div>
      
      <div v-else-if="error" class="error">
        ❌ {{ error }}
      </div>
      
      <template v-else-if="currentWeather">
        <WeatherCard 
          :weather="currentWeather"
          :icon="weatherIcon"
          @save="saveCity"
        />
        
        <ForecastList 
          v-if="forecast"
          :forecast="forecast"
        />
      </template>
      
      <div v-else class="empty">
        🔍 Shahar qidiring yoki joylashuvingizga ruxsat bering
      </div>
    </main>
    
    <aside class="sidebar">
      <SavedCities
        :cities="savedCities"
        @select="selectCity"
        @remove="removeCity"
      />
    </aside>
  </div>
</template>

<style>
.weather-app {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 20px;
}

.header {
  text-align: center;
  color: white;
  margin-bottom: 30px;
}

.main {
  max-width: 800px;
  margin: 0 auto;
}

.loading, .error, .empty {
  text-align: center;
  padding: 40px;
  background: white;
  border-radius: 16px;
  color: #666;
}

.error {
  color: #e74c3c;
}

.sidebar {
  position: fixed;
  right: 20px;
  top: 100px;
  width: 200px;
}

@media (max-width: 768px) {
  .sidebar {
    position: static;
    width: 100%;
    margin-top: 20px;
  }
}
</style>
```

---

## 🃏 WeatherCard Component

```vue
<script setup>
defineProps({
  weather: Object,
  icon: String
})

defineEmits(['save'])
</script>

<template>
  <div class="weather-card">
    <div class="weather-card__header">
      <h2>{{ weather.name }}, {{ weather.sys.country }}</h2>
      <button @click="$emit('save')">⭐ Saqlash</button>
    </div>
    
    <div class="weather-card__main">
      <span class="weather-card__icon">{{ icon }}</span>
      <span class="weather-card__temp">{{ Math.round(weather.main.temp) }}°C</span>
    </div>
    
    <p class="weather-card__desc">{{ weather.weather[0].description }}</p>
    
    <div class="weather-card__details">
      <div class="detail">
        <span>💧</span>
        <span>{{ weather.main.humidity }}%</span>
        <span>Namlik</span>
      </div>
      <div class="detail">
        <span>💨</span>
        <span>{{ weather.wind.speed }} m/s</span>
        <span>Shamol</span>
      </div>
      <div class="detail">
        <span>🌡️</span>
        <span>{{ Math.round(weather.main.feels_like) }}°C</span>
        <span>His qilinadi</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
.weather-card {
  background: white;
  border-radius: 16px;
  padding: 24px;
  text-align: center;
  margin-bottom: 20px;
}

.weather-card__header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.weather-card__header button {
  background: #f0f0f0;
  border: none;
  padding: 8px 16px;
  border-radius: 20px;
  cursor: pointer;
}

.weather-card__main {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  margin-bottom: 10px;
}

.weather-card__icon {
  font-size: 80px;
}

.weather-card__temp {
  font-size: 64px;
  font-weight: bold;
}

.weather-card__desc {
  text-transform: capitalize;
  color: #666;
  margin-bottom: 20px;
}

.weather-card__details {
  display: flex;
  justify-content: space-around;
  padding-top: 20px;
  border-top: 1px solid #eee;
}

.detail {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
}

.detail span:first-child {
  font-size: 24px;
}

.detail span:last-child {
  font-size: 12px;
  color: #999;
}
</style>
```

---

## 📝 O'rganilgan Tushunchalar

1. **Multiple composables** - Bir loyihada ko'p composable
2. **Composable composition** - Composable larni birlashtirish
3. **Real API integration** - OpenWeatherMap
4. **Geolocation API** - Browser API
5. **Debounced search** - Performance
6. **LocalStorage persistence** - Saved cities

---

## 🔗 Keyingi Bosqich

[18-Kun: Advanced Reactivity →](../03-bosqich/18-advanced-reactivity.md)
